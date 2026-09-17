# AgentFlow final verification

Verification performed on 2026-09-16; report finalized on 2026-09-17 in
`D:\projects\AgentFlow`. Existing architecture, repository and history were
preserved. This is verification of the implemented scope, not certification of
the full original specification or production security.

## Measured results

| Check | Result |
|---|---|
| Java, real PostgreSQL and Redis | 16 passed, 0 failed, 0 skipped |
| Python, including real Docker sandbox integration | 39 passed, 0 failed, 0 skipped |
| Frontend unit tests | 2 passed |
| Browser integration, installed Microsoft Edge | 8 passed |
| Total automated tests | **65 passed, 0 failed**; previous baseline was 47 |
| Additional HTTP probes | 105 passed, 0 failed; 24 endpoint-method combinations |
| Frontend TypeScript/production build | Passed |
| Packaged Java application | Passed |
| Compose configuration, three application image builds and five-service startup | Passed |

The additional HTTP probes are separate from the 65-test total. Four initial
bootstrap/forced-password-change checks also passed before the final HTTP repeat.
Two initially failing HTTP checks were reproduced and fixed, then passed.
The Python suite emitted a Starlette/AnyIO deprecation warning.

## Feature and verification matrix

| Area | Current state | Evidence and boundary |
|---|---|---|
| Authentication | Implemented; recovery delivery partial | Registration, invalid login, protected access, password change/reset, token replay/revocation and logout passed. Reset delivery remains administrator-assisted. |
| Four roles | Implemented | ADMIN, DEVELOPER, ANALYST and VIEWER login/read paths exercised in a real browser; direct API role and ownership denials passed. |
| Projects | Implemented current scope | Creation/listing, workspace ownership, overlap, missing paths and escape rejection checked. No unimplemented CRUD operations claimed. |
| Workflows and registries | Partially implemented | Existing workflow creation/read and ownership boundaries, agent administration and tools listing passed; arbitrary graph editing remains future work. |
| Agent execution | Implemented bounded scope | Existing real Qwen inspection history verified; current graph/tool behavior covered by integration tests. |
| LangGraph | Implemented | Planning, action, evaluation, bounded retries/replanning, approval and terminal transitions exercised. Scripted providers isolate control behavior. |
| Ollama / Qwen3 | Working narrow acceptance | Previous real run reused; model availability also checked from the Docker engine. No new model generation in this verification. |
| Human approval | Implemented | Exact-action and original-file binding, unauthorized access, rejection, stale requests and retryable capacity rejection checked. Real sandbox test covers approved edit and test execution. |
| Controlled tools | Implemented current scope | Traversal, absolute/drive paths, Windows junction escape, secret exclusions, redaction, empty diff allowlist and sanitized failures checked. |
| Live status | Implemented | Authenticated SSE/API snapshots and browser approval-to-failed transitions use actual persisted state. |
| History and reports | Implemented | Recorded real run survives restart; browser refresh and Markdown report export passed. |
| PostgreSQL | Implemented permanent storage | Native PostgreSQL 18, five migrations, schema validation, foreign-key rejection/rollback and restart persistence checked in an isolated database. |
| Redis | Implemented optional local integration | Real Redis threshold, window recovery and fail-closed outage behavior passed. Native local configuration still disables Redis unless enabled. |
| Docker | Implemented current deployment | All three application images built; frontend, API, engine, PostgreSQL and Redis started. Default stack has no Docker socket for sandbox execution. |
| Self-correction | Experimental | Real failing test, approved edit and passing retest with scripted model decisions passed. Qwen-driven correction remains unverified. |
| RAG | Planned | No embedding, indexing or retrieval implementation. |
| Long-term memory | Planned | Durable run history exists; automatic long-term retrieval does not. |

## Real-model evidence and approval boundaries

The previously completed Qwen run
`54bd2234-2529-4425-ab73-aa6a422ca33f` made three actual model calls and two
successful tools (file inventory and reading `calculator.py`), with zero retries
or errors. Its report explicitly says tests were not executed. This verification
reused its persisted evidence and report instead of repeating expensive inference.

Browser approval cases used explicitly labelled control fixtures, not invented
model output. Rejecting pending edit/test actions traversed the real API, engine
and LangGraph path, persisted failure, and preserved source bytes. A viewer could
neither see action controls nor approve directly through the API (403). Positive
approved edit/test execution was verified by the real Docker integration test,
using scripted planning. These checks do not establish real-Qwen debugging accuracy.

## Database, Redis and deployment evidence

Destructive verification used `agentflow_verify_1789574435`, an isolated copy of
the permanent native `agentflow` database. The permanent database was preserved.
All five migrations and JPA validation passed. An invalid foreign key failed and
was rolled back without changing the project count. Completed and waiting-approval
engine state remained equal after engine restart; history remained readable after
the API restart.

Real Redis allowed ten recovery requests, returned 429 on the eleventh, and
returned 200 after the 61-second wait. Pausing only the verification Redis container
produced a safe 503; the container was resumed afterward. No in-memory substitute
was used.

The isolated Compose project `agentflow-final-verification` built and started all
five services. Frontend HTTP/CSP, API health, frontend-proxied registration and
authenticated agent listing passed. The engine container could reach the host's
`qwen3:8b` model. Ollama was not moved into Docker. Verification services are
temporary; their database/volumes and ignored evidence are retained for inspection.

## Bugs reproduced and fixed

1. Approval admission failure could leave a run marked RUNNING/APPROVED without a
   worker. Rejected admission now restores the pending decision; failed submission
   releases worker capacity.
2. Quoted secrets, bearer tokens and URL passwords could escape output redaction.
   The sanitizer now covers those formats with focused regressions.
3. Sensitive-file exclusions were case-sensitive on Windows. Matching now folds
   case, including traversal of excluded directory names.
4. An empty Git diff allowlist could expand into an unrestricted diff. It now
   returns an empty result without invoking Git.
5. Unexpected tool errors could persist host paths. Uncontrolled exception details
   are replaced by safe error categories.
6. Malformed identifiers and missing workspace paths returned 503. They now return
   generic client errors (400), covered by backend regressions.
7. Some frontend actions did not match role permissions, and terminal runs could
   retain approval controls. Controls now follow backend permissions and state.
8. Sign-out could be unreachable in short desktop/mobile layouts. The sidebar now
   scrolls and mobile layouts retain account controls.

The sandbox test fixture also now hashes actual file bytes, avoiding Windows newline
differences without weakening the stale-file check. A temporary Windows JAR lock
was resolved by stopping the verification API before packaging; it was not an
application defect.

## Commands executed

These are the commands used, with private settings loaded from ignored local
configuration rather than written into this report. Run Java tests from `backend`,
Python tests from `agent-engine`, frontend commands from `frontend`, and the other
commands from the repository root. Existing dependencies were used.

```powershell
# Backend: $v contains the isolated verification database settings.
$env:JAVA_HOME = 'C:\Users\LENOVO\.jdks\openjdk-25.0.1'
$env:PATH = "$env:JAVA_HOME\bin;$env:PATH"
.\mvnw.cmd -q test "-Dspring.datasource.url=$($v.DATABASE_URL)" "-Dspring.datasource.username=$($v.DATABASE_USERNAME)" "-Dspring.datasource.password=$($v.DATABASE_PASSWORD)" '-Dspring.jpa.hibernate.ddl-auto=validate' '-Dspring.flyway.enabled=true' '-Drun.redis.integration=true'

# Packaging, from the root after stopping the verification API:
.\backend\mvnw.cmd -f backend/pom.xml -q package -DskipTests

# Python, from agent-engine:
$env:RUN_SANDBOX_INTEGRATION = 'true'
$env:SANDBOX_ENABLED = 'true'
.venv/Scripts/python.exe -m pytest -q

# Frontend:
npm test
npm run build
$env:E2E_ACCOUNTS = 'D:\projects\AgentFlow\work\final-verification\browser-accounts.json'
npx playwright test

# Isolated fixtures and additional probes, from root:
$env:E2E_CONFIG = 'D:\projects\AgentFlow\work\final-verification\environment.json'
agent-engine/.venv/Scripts/python.exe scripts/prepare-browser-e2e.py
agent-engine/.venv/Scripts/python.exe work/final-verification/verify_api.py
agent-engine/.venv/Scripts/python.exe work/final-verification/verify_redis.py

docker pull python:3.14-slim
docker compose -p agentflow-final-verification --env-file work/final-verification/compose.env -f docker-compose.yml -f work/final-verification/compose.override.yml config --quiet
docker compose -p agentflow-final-verification --env-file work/final-verification/compose.env -f docker-compose.yml -f work/final-verification/compose.override.yml up --build -d --wait --wait-timeout 180
```

The temporary HTTP probe scripts and result JSON remain in ignored
`work/final-verification/`; they are local evidence, not portable committed tests.
The maintained browser fixture helper and instructions are in
[`frontend/tests/e2e/README.md`](../frontend/tests/e2e/README.md).
Private configuration, passwords, generated accounts and logs are not committed.

## Remaining limits

RAG and automatic long-term retrieval remain planned; advanced workflow editing
is partial; real-Qwen self-correction remains experimental and unverified.
The engine requires one process, has no distributed leases or per-project edit
locks, and does not automatically roll back edits. Only Python unittest has a
sandbox adapter. Default Compose cannot run sandbox tests. Recovery has no email
delivery, and sessions have no refresh-token rotation. Security findings are
heuristic. TLS, managed secrets, pinned image digests, backup/restore drills and
multi-tenant hardening remain deployment work. An open-source license has not been
selected; documentation does not grant one.

The existing `b231191 Complete Project` commit was already present when work
resumed on September 17 and is preserved without amendment. This finalization
adds documentation only and performs no push.
