# Current support features (ATS integration platform)

This document describes what the **ats-unified-apis** integration stack supports today: integration modes, authentication, HTTP payloads, sync behavior, and **ATS data models** (canonical shapes, database tables, persistors, and representative config patterns).

> **Source of this document:** All specifics here (auth strategies, sync/pagination, persistors, mappers, canonical field lists, and `AtsDataModel` usage) are taken from the **`ats-commons`** module and from **`unified-apis`** in the **ats-unified-apis** repository—not from reading or searching **`ats-common-dtos`** or any external DTO repo. Shared Java types may still be **imported** by `ats-commons` at compile time; behavior and field coverage documented below reflect **what `ats-commons` implements and calls**, period.

---

## 1. Integration modes

| Feature | Support |
|--------|---------|
| **REST API (config-driven)** | Primary: HTTP calls from DB config—method, URL, headers, query, body, JSONata on responses, optional pagination and date-range substitution, dependency chains between steps. Uses `IntegrationType.REST_API`. |
| **Webhook** | Ingest events; vendor-specific transformers normalize payloads. Config validation: webhook integration cannot be mixed with REST on the same data-model integration definition (mutually exclusive with REST/connector per validator rules). |
| **Connector** | Supported as an integration type; same exclusivity rules as above vs REST/webhook. |
| **Write REST API** | Outbound apply and related writes (`IntegrationType.WRITE_REST_API`). Chains, **`ResponseHandler`** entries on **`WriteApiIntegration`** (status + body rules + JSONata), and `failSilently` per step—executed in **`WriteApiDataExecutorImpl`**. This is **not** the same as `REST_API_RESPONSE_HANDLER`. |
| **REST API response handler** | **Separate integration type:** `IntegrationType.REST_API_RESPONSE_HANDLER`. Used for **on-demand read** flows that still run through **`ReadApiDataSyncerImpl.pullDataModel`** (same read engine as REST, different cached integration graph). Example: **`JobInfoService`** calls `pullDataModel` first with **`REST_API`**, then with **`REST_API_RESPONSE_HANDLER`** and `AtsDataModel.GET_JOB_INFO`. Similar patterns exist for job questions, candidate questions, and dynamic OAuth (`JobQuestionsService`, `CandidateService`, `DynamicOauthService`). Merging those results uses **`WriteApiIntegrationUtils.convertResponseHandlerIntegrationResponsesToJsonNode`**—the class name references “write api,” but the **call sites are read services**; do not confuse this with **`WRITE_REST_API`** outbound handlers. |
| **Passthrough** | Forwards HTTP requests with customer auth headers merged in. |

**Summary:** **`WRITE_REST_API`** → outbound writes + **write** response handlers. **`REST_API_RESPONSE_HANDLER`** → optional **second read graph** for shaping on-demand read output; not a substitute for write-apply handling.

---

## 2. Authentication (customer-level)

The execution engine resolves auth via a strategy per `RestAuthType`:

| Auth type | Typical use |
|-----------|-------------|
| **API_KEY** | Configurable header name/value; optional static headers. |
| **BASIC** | HTTP Basic (e.g. some job board APIs). |
| **OAUTH_2** | Token endpoint (often `client_credentials` or configured grants); token request body and **JSONata** to build the header value (e.g. `Bearer` + `access_token`). |
| **NO_AUTH** | Public or auth handled only at integration-step level. |
| **DYNAMIC_OAUTH2** | Non-standard OAuth flows requiring dynamic handling. |
| **SECURED_OAUTH2** | Variant for secured token exchange patterns. |
| **REFRESH_TOKEN_OAUTH2** | Refresh-oriented flows. |
| **BULLHORN_OAUTH2** | Bullhorn-specific OAuth. |

Auth may be applied in **header vs query** per customer auth context. Individual read/write steps can list multiple `authTypes` where applicable.

---

## 3. HTTP, URLs, request bodies, and read responses

### 3.1 Requests (outbound)

| Feature | Support |
|--------|---------|
| **Methods** | Standard verbs (GET, POST, PUT, PATCH, DELETE) as configured. |
| **URL** | Customer **base URL + path**, or **absolute** API URL on the step. |
| **JSON** | Default request body; **JSONata** for response slicing/mapping after the body is JSON. |
| **application/x-www-form-urlencoded** | Flat key/value from JSON payload. |
| **multipart/form-data** | Including file parts via request body converters. |
| **SOAP (text/xml)** | Request body supported via shared web client (`AtsWebClient`). |
| **application/xml** | Request body: JSON wrapper contract `{"BODY": "<xml..."}` is used when sending XML from config. |

### 3.2 Read responses (inbound) — including job ingestion

After each read integration HTTP call, **`ReadApiDataSyncerImpl.pullDataThroughReadApiIntegration`** passes the raw response string through **`ResponseBodyTransformer.transform(response, readApiIntegration.getContentType())`** before JSONata / persistence.

| Feature | Support |
|--------|---------|
| **`APPLICATION_XML` on read** | Response body is converted **XML → JSON** via **`XmlToJsonTransformer`**, then treated like any other JSON for downstream JSONata. |
| **`APPLICATION_JSON` on read** | Valid JSON is passed through; invalid JSON may be wrapped as `{"textRes": "..."}`. |
| **Heuristic XML** | If content type does not force JSON, the transformer may still detect **parseable XML** and convert it to JSON (prefer setting **`APPLICATION_XML`** explicitly when the ATS always returns XML). |
| **Batch `JOB` / `JOB_FILTER` sync** | Uses the **same read path** as other sync models—**XML job feeds are supported** when the integration’s **`contentType`** matches XML (or XML is successfully detected). Downstream mapping remains **JSON-oriented** (JSONata on the transformed JSON). |

There is **no parallel “native XML”** entity pipeline; XML is normalized to JSON for the rest of the stack.

---

## 4. Read sync, pagination, and incremental windows

| Feature | Support |
|--------|---------|
| **Scheduled sync** | Customer integration: sync frequency (hours/minutes), last/next sync time, timezone/offset. |
| **Date range / incremental** | Optional **date range config**: two keys (start/end) populated from last and current sync instant, as **epoch milliseconds** or a **custom date-time format** string—merged into substitution map for query/path/body templates. |
| **Pagination** | **Page + limit** (`PageConfig`), **offset + limit** (`OffsetConfig`), **expression** strategy (no automatic page/limit injection; driven by config/expressions). |
| **Dependency graph** | Child steps consume **dependency fields** extracted from parent responses; substitution map merges batch context, date range, and dependency outputs. |
| **Conditional steps** | **Execution eligibility** rules (boolean JSONata over input/prior data). |
| **Read integration response handlers** | On **`ReadApiIntegration`**: branch on HTTP status and body rules; optional synthetic JSON (e.g. skipped path). Distinct from **`WRITE_REST_API`** `ResponseHandler` on **`WriteApiIntegration`** (see §1). |

**Rapid syncer allow-list:** batch jobs are intended for these data models only: `JOB`, `JOB_FILTER`, `CANDIDATE`, `APPLICATION`, `APPLICATION_STAGE`, `ATTACHMENT` (see `AtsRapidDataSyncerOrchestratorService.possibleAtsDataModels`).

---

## 5. Persistence pipeline (batch read → database)

For the six sync models above, **`ReadApiDataSyncerImpl`** / **`ReadApiDataReconcilerSyncerImpl`** execute configured integrations, transform responses, and call **`EntityPersistorFactory`**:

| `AtsDataModel` | Persistor | Primary JOOQ table |
|----------------|-----------|-------------------|
| `JOB`, `JOB_FILTER` | `JobEntityPersistor` | `job` |
| `CANDIDATE` | `CandidateEntityPersistor` | `candidate` |
| `APPLICATION` | `ApplicationEntityPersistor` | `application` |
| `APPLICATION_STAGE` | `ApplicationStageEntityPersistor` | `application_stage` |
| `ATTACHMENT` | `AttachmentEntityPersistor` | `attachment` |

Persistors map integration output → **unified DTO** (via JSONata on `dataModelTarget`) → **DAO** → **upsert** or **update** with configurable target fields and conflict keys.

Models **not** wired in `EntityPersistorFactory` are **not** batch-persisted through this path (see §7).

---

## 6. ATS data models — canonical fields (unified layer)

Fields below are what **`ats-commons` mappers** read/write when converting **unified** DTOs ↔ **DAO** rows. Integration JSONata should produce objects compatible with these shapes (names align with the unified types used in those mappers).

### 6.0 Timestamps: platform vs integration (`ats-commons` persistors)

**Assigned in code before insert (not coming from the ATS payload as the stable id):**

| What | Where |
|------|--------|
| **JOVEO surrogate keys** | `*.build(customerId, UUID.randomUUID())` sets `jobId`, `candidateId`, `applicationId`, `applicationStageId`, `attachmentId` (and ties `customerId`) on the unified object before `*Mapper.to*Dao`. |
| **FK resolution to JOVEO ids** | `ApplicationEntityPersistor` resolves `jobId` / `candidateId` from `atsJobId` / `atsCandidateId`; `ApplicationStageEntityPersistor` resolves `applicationId` from `atsApplicationId`; `AttachmentEntityPersistor` resolves `candidateId` / `applicationId` from ATS ids (requires matching parent rows to exist). |

**Expected from integration mapping (ATS → unified / target fields), unless your DB/repo layer applies defaults not visible here:**

| Timestamp / date (logical) | Typical source |
|----------------------------|----------------|
| **`createdDate`** (entity) | Map from ATS “created” where available; included in DAO from unified model. |
| **`lastUpdatedDate`** | Map from ATS “updated” where available. |
| **`startDate` / `endDate`** (job) | From ATS when applicable. |
| **`insertedAt`** / **`updatedAt`** (row audit columns) | Populate via unified model if present in **`targetFields`** / JSONata; otherwise depend on repository or DB defaults (not defined in this repo’s Java). |
| **`appliedAt`** (application stage) | From ATS apply / stage time when applicable. |

**Not overwritten on subsequent UPSERT/UPDATE** (removed from updatable field lists—treated as immutable after first write for conflict/merge semantics):

| Model | Columns never updated after insert (in addition to conflict keys) |
|-------|---------------------------------------------------------------------|
| **Job** | `job_id`, `created_date`, `inserted_at` |
| **Candidate** | `candidate_id`, `created_date`, `inserted_at` |
| **Application** | `application_id`, `job_id`, `candidate_id`, `created_date`, `inserted_at` |
| **Application stage** | `application_stage_id`, `application_id`, `created_date`, `inserted_at`, **`applied_at`** |
| **Attachment** | `attachment_id`, `candidate_id`, `application_id`, `created_date`, `inserted_at` |

So: **`inserted_at`** and **`created_date`** are **platform-protected** on update; fresh values must be correct **on first insert** (from mapping or DB default). **`updated_at`** (and other fields still in the updatable set) can change on each sync if included in targets and mapped from ATS.

**Incremental downstream selection** (`ats-data-downstreamer`): jobs, candidates, applications, and application stages are loaded for a batch using **`updated_at` between `fromSyncDateTime` and `toSyncDateTime`**. If **`updated_at`** is null or never moves with changes, rows may **not** be picked up for downstream. Jobs also require **`status != DRAFTED`** in `JobEntityData`’s query.

---

### 6.1 `JOB` / `JOB_FILTER`

**Unified job (representative):** `jobId`, `customerId`, `atsJobId`, `refNumber`, `title`, `description`, `url`, `locations`, `department`, `status`, `positionCategory`, `positionLevel`, `remoteType`, `company`, `recruiters`, `hiringManagers`, `createdDate`, `lastUpdatedDate`, `startDate`, `endDate`, `insertedAt`, `updatedAt`, `customFields`, plus persistence metadata (`isDeleted`, `audit`).

**Required for persist (persistor validation):** non-empty **`atsJobId`** on every unified job.

**Downstream after DB write (this repo):**

| Consumer | Needs (minimum) |
|----------|-------------------|
| **MojoPro** (`MojoProStreamer`) | **`refNumber`**, **`title`**, **`url`** non-empty or row is filtered out before `upsertBulkJobsInternalV1`. Converter also uses `company`, `positionCategory`, `remoteType`, `description`, primary/first `locations` (city/state/country/postal), `url` as `originalUrl`. |
| **CMS** (`CmsStreamer`) | **`refNumber`**, **`title`**, **`description`**, **`url`** non-empty or row dropped. **`status`**: `JobStatus.DELETED` → delete event, else insert. |
| **Job batch window** | Row must have **`updated_at`** in sync range and **`status` ≠ `DRAFTED`** to be selected in `JobEntityData.fetchJobIds`. |

**Code:** `JobMapper`, `JobEntityPersistor`, `JobEntityData`, `JobEntityConverter`, `MojoProStreamer`, `CmsStreamer`.

### 6.2 `CANDIDATE`

**Unified candidate:** `candidateId`, `atsCandidateId`, `customerId`, `canEmail`, `email`, `firstName`, `lastName`, `phoneNumbers`, `address`, `education`, `links`, `workExperience`, `customFields`, timestamps, `isDeleted`, `audit`.

**Required for persist:** non-empty **`atsCandidateId`**.

**Downstream after DB write:**

| Consumer | Needs (minimum) |
|----------|-------------------|
| **CRM candidate stream** (`CrmStreamer`) | Candidates whose **`updated_at`** falls in the downstream sync window; events send full **`UnifiedCandidate`** plus **candidate-level attachments** (`application_id` **null**). Ensure **`candidateId`** is set (persist) and attachments link **`candidateId`** / **`atsCandidateId`** as expected by `AttachmentEntityData.fetchCandidateAttachmentIds`. |

**Code:** `CandidateMapper`, `CandidateEntityPersistor`, `CandidateEntityData`, `CrmStreamer`.

### 6.3 `APPLICATION`

**Unified application:** `applicationId`, `customerId`, `jobId`, `candidateId`, `atsApplicationId`, `atsJobId`, `atsCandidateId`, `status`, `source`, `answers`, `tags`, `customFields`, timestamps, `isDeleted`, `audit`.

**Required for persist:** non-empty **`atsJobId`**, **`atsCandidateId`**, and **`atsApplicationId`**; **`jobId`** / **`candidateId`** are filled after lookup against existing job/candidate rows (those parents must exist for the same customer).

**Downstream after DB write:**

| Consumer | Needs (minimum) |
|----------|-------------------|
| **CRM application stream** | Applications with **`updated_at`** in window; payload joins **`UnifiedCandidate`** by **`atsCandidateId`** and application-scoped attachments. Missing candidate link yields empty candidate in wrapper—ensure **`atsCandidateId`** matches a stored candidate. |

**Code:** `ApplicationMapper`, `ApplicationEntityPersistor`, `ApplicationEntityData`, `CrmStreamer`.

### 6.4 `APPLICATION_STAGE`

**Unified application stage:** `applicationStageId`, `customerId`, `applicationId`, `atsJobId`, `atsCandidateId`, `atsApplicationId`, `stageId`, `stageName`, `appliedAt`, `createdDate`, `lastUpdatedDate`, `insertedAt`, `updatedAt`, `customFields`, `audit`.

**Required for persist:** non-empty **`atsJobId`**, **`atsCandidateId`**, **`atsApplicationId`**, **`stageId`** (message text references “ATS_STAGE_ID”).

**Downstream after DB write:**

| Consumer | Needs (minimum) |
|----------|-------------------|
| **Funnel tracking** (`FunnelTrackingStreamer`) | Stages in **`updated_at`** window. Events use **`atsCandidateId`**, **`atsApplicationId`**, **`atsJobId`** as `refNo`, **`stageName`** as status, **`appliedAt`** / **`createdDate`** as timestamps, plus optional JSONata-driven **`additionalDetails`** from config. **`applicationId`** (JOVEO) resolved from **`atsApplicationId`**. |

**Code:** `ApplicationStageMapper`, `ApplicationStageEntityPersistor`, `ApplicationStageEntityData`, `FunnelTrackingStreamer`.

### 6.5 `ATTACHMENT`

**Unified attachment:** `attachmentId`, `atsAttachmentId`, `candidateId`, `applicationId`, `atsCandidateId`, `atsApplicationId`, `link`, `fileName`, `fileLength`, `contentType`, timestamps, `customFields`, `isDeleted`, `audit`.

**Required for persist:** non-empty **`atsAttachmentId`** and at least one of **`atsCandidateId`** or **`atsApplicationId`** (both may be set).

**Downstream after DB write:**

| Consumer | Needs (minimum) |
|----------|-------------------|
| **CRM** | **Candidate stream:** attachments with **`candidateId`** in batch and **`application_id` null** (see `AttachmentEntityData.buildCandidateAttachmentsCondition`). **Application stream:** attachments grouped by **`applicationId`**. Parent candidate/application rows must exist so FK enrichment succeeds. |

**Code:** `AttachmentMapper`, `AttachmentEntityPersistor`, `AttachmentEntityData`, `AttachmentHandler` (post-persist handling).

---

### 6.6 Other persistence rules (`ats-commons`)

- **`TargetOperation`:** **UPSERT** vs **UPDATE** is configured per `dataModelTarget`; updatable columns are **intersection** of target fields minus non-updatable columns above.
- **Conflict keys:** Driven by **`ConflictFields.*_CONFLICT_FIELDS`** (external to this repo’s sources); used with upsert/update in `*Repo` calls.
- **Write gating:** `dataModelRules` (e.g. boolean JSONata) on integrations still apply before execute.

---

## 7. Extended / on-demand `AtsDataModel` values (usage in this repo)

These appear in **validators** and **services** but **do not** use `EntityPersistorFactory` in this codebase:

| Model | Target table for `AtsDataModelTarget` validation | Primary entry in this repo |
|-------|--------------------------------------------------|------------------------------|
| `JOB_QUESTION` | `job` | `JobQuestionsService` + `REST_API_RESPONSE_HANDLER` |
| `GET_JOB_INFO` | `job` | `JobInfoService` — typically **`REST_API`** then **`REST_API_RESPONSE_HANDLER`** (see §1) |
| `DYNAMIC_OAUTH2` | `job` | `DynamicOauthService` |
| `CANDIDATE_QUESTION` | `candidate` | `CandidateService` |
| `CANDIDATE_ACTIVITY` | `candidate` | `CandidateActivityService` |
| `CANDIDATE_TAG` | `candidate` | `CandidateTagService` |

**Code:** `AtsDataModelIntegrationValidator.fetchTargetTable`.

---

## 8. Example config patterns (JSONata / targets)

Illustrative snippets live in **`ats_data_models_example.json`** and integration tests. Examples:

- **Job read — array extract:** `"jsonataExpression": "$.openings"` with `ARRAY_OF_ENTITIES` and `targetFields` such as `ATS_JOB_ID`, `ATS_JOB_TITLE`, `ATS_JOB_STATUS`, …
- **Job read — dependent IDs:** e.g. `{"activeJobPostIds": [id]}` from a list response for a follow-up GET chain.
- **Webhook application stage:** `targetFields` like `JOVEO_APPLICATION_STAGE_*`, `ATS_APPLICATION_STAGE_*`, `ATS_APPLICATION_APPLIED_DATE`, …
- **Write gating:** `BooleanExpressionRule` JSONata on `inputData.candidate.*` and `inputData.application.atsJobId` (apply flows).
- **OAuth token header:** `tokenJsonataExpression` such as `"Bearer " & access_token` on customer auth config.

---

## 9. Downstream and webhooks

| Component | Role |
|-----------|------|
| **Webhook transformers** (e.g. SmartRecruiters, Pinpoint, CSOD, Brightmove) | Map vendor JSON → internal event shape with `model` = `JOB`, `CANDIDATE`, `APPLICATION`, `APPLICATION_STAGE`. |
| **Kafka consumers** (`WebhookEventProcessor`, etc.) | Consume events; filtering by customer-enabled data models. |
| **Data downstreamers** (`ats-data-downstreamer`) | Product-specific streamers read **already-persisted** rows (usually filtered by **`updated_at`** and customer). **Field requirements** for MojoPro, CMS, Funnel tracking, and CRM are summarized per model in **§6.1–§6.5**. |

**Note:** `unified-apis` **`AppConfig`** maps Kafka topics for **`JOB`**, **`CANDIDATE`**, **`APPLICATION`**, **`APPLICATION_STAGE`** only—attachments ride inside CRM payloads, not as a separate topic in that map.

---

## 10. Operational limits (current behavior)

- **Rate limits / 429:** Core reactive client maps failures generically; do not assume built-in ATS-specific `Retry-After` handling—tune sync frequency, queues, or custom logic where needed.
- **`failSilently`:** Per integration step; suppresses hard failure for that step when enabled.

---

## 11. Related documentation

- **ATS API validation (external checklist):** Evaluate partner APIs against product needs (auth, entities, pagination, webhooks, errors)—orthogonal to this file.
- **Keeping this file accurate:** Re-derive behavior from **`ats-commons`** (persistors, mappers, `ReadApiDataSyncerImpl`, auth/web client) and **`unified-apis`** (orchestrator, `AtsDataModelIntegrationValidator`, services)—not from DTO-only repositories.

---

## 12. Key classes (for engineers navigating the repo)

| Area | Location |
|------|----------|
| Auth strategies | `ats-commons/.../AtsAuthorisationFactory.java` |
| HTTP execution | `ats-commons/.../AtsWebClient.java`, `ReadApiService`, `WriteApiService` |
| Read response XML/JSON normalization | `ats-commons/.../transformation/ResponseBodyTransformer.java`, `ReadApiDataSyncerImpl.pullDataThroughReadApiIntegration` |
| Read sync + persist | `ats-commons/.../ReadApiDataSyncerImpl.java`, `ReadApiDataReconcilerSyncerImpl.java` |
| On-demand read + `REST_API_RESPONSE_HANDLER` | `unified-apis/.../JobInfoService.java`, `JobQuestionsService.java`, `CandidateService.java`, `DynamicOauthService.java` |
| Write + write response handlers | `ats-commons/.../WriteApiDataExecutorImpl.java` |
| Response-handler JSON merge (read path) | `ats-commons/.../WriteApiIntegrationUtils.java` (`convertResponseHandlerIntegrationResponsesToJsonNode`) |
| Persistors | `ats-commons/.../integration/persistor/*EntityPersistor.java`, `EntityPersistorFactory.java` |
| Batch job submission | `unified-apis/.../AtsRapidDataSyncerOrchestratorService.java` |
| Config validation | `unified-apis/.../AtsDataModelIntegrationValidator.java` |
| `REST_API_RESPONSE_HANDLER` cache | `ats-commons/.../CustomerRestApiResponseHandlerIntegrationCache.java` |

---

*Sourced from **ats-commons** and **unified-apis** in this repo; update when those modules change.*




