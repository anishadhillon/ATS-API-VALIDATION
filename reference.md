# Platform reference

**Canonical source:** `docs/CURRENT_SUPPORT_FEATURES.md` **bundled with this skill** (`~/IdeaProjects/cursor-skills/ats-api-validation/docs/`). When the open workspace is **ats-unified-apis** and that repo has `docs/CURRENT_SUPPORT_FEATURES.md`, prefer the repo copy if it is the maintained source.

Before concluding **SUPPORTED / PARTIAL / NOT SUPPORTED** for Joveo integration, the agent must align findings with that document for:

- Integration modes (`REST_API`, `WRITE_REST_API`, `REST_API_RESPONSE_HANDLER`, webhooks, etc.)
- Auth strategies the engine implements (`API_KEY`, `BASIC`, `OAUTH_2`, `NO_AUTH`, `DYNAMIC_OAUTH2`, `SECURED_OAUTH2`, `REFRESH_TOKEN_OAUTH2`, `BULLHORN_OAUTH2`)
- Read path: JSON/XML response handling, pagination types (`PageConfig`, `OffsetConfig`, `ExpressionConfig`), date-range incremental substitution
- Batch data models: `JOB`, `JOB_FILTER`, `CANDIDATE`, `APPLICATION`, `APPLICATION_STAGE`, `ATTACHMENT` — and **`JOB` vs `JOB_FILTER`** (same engine; different config intent — second slot can be filter/config side-effects without persisting jobs)
- Persistor validation (required ATS ids per entity) and **downstream** requirements (MojoPro, CMS, Funnel tracking, CRM) in §6.x

If the workspace is not this repo, ask the user for the latest `CURRENT_SUPPORT_FEATURES.md` or paste relevant sections.
