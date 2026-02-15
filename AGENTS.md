# Sync-up Codex Context (AGENTS.md)

## TL;DR

We are building an AI-assisted project planning & collaboration service.
User inputs concept/behavior → AI generates planning artifacts (IDEA/SCREENS/API/ERD/QUESTIONS) as JSON → saved as AiArtifact (Draft) → user answers Questions (decisions) → confirm creates Project + links artifact + initializes resources (Kanban, ChatRoom, ProjectMember).  
Frontend uses Next.js App Router + Tailwind + next-themes. Backend is Nest + Prisma + Postgres in Docker.

---

## Repos / Services

- frontend: Next.js (App Router) + Tailwind, running on :3000
- backend: NestJS + Prisma, running on :3001 (container internal :3000)
- db: Postgres on :5432

Routing/proxy pattern:

- Frontend calls `/api/...` (Next route handlers)
- Next route handlers proxy to backend using:
  - INTERNAL_BACKEND_URL (preferred, e.g. http://backend:3000 inside docker network)
  - NEXT_PUBLIC_API_URL fallback (e.g. http://localhost:3001)

---

## Current State (Implemented)

### Backend

- POST `/ai/project/generate` returns full draft bundle:
  - ideaNormalized, screens, apiSpec, erd, questions
  - saves AiArtifact and returns meta.artifactId
- AiArtifact persistence:
  - `contentJson` stores the bundle
  - `contentJson.decisions` saved on confirm
- GET endpoints:
  - GET `/ai/artifacts/:id` → { meta, contentJson }
  - GET `/ai/artifacts/latest`
  - GET `/ai/artifacts?limit=...`
- Confirm flow:
  - POST `/projects/confirm`:
    - validates artifact not confirmed
    - creates Project
    - merges decisions into artifact.contentJson.decisions
    - links artifact.projectId
    - derives policy from decisions and returns policy
    - auto-initializes:
      - ProjectMember(owner)
      - ChatRoom(project group)
      - KanbanBoard + default columns TODO / IN PROGRESS / DONE
- Project read APIs:
  - GET `/projects` list
  - GET `/projects/:id` returns { project, latestArtifact, policy }
- Kanban API:
  - GET `/projects/:id/kanban` returns board + columns + cards
  - If missing, auto-creates board + default columns (idempotent)

### Frontend

- Pages:
  - `/drafts` list
  - `/drafts/[artifactId]` draft detail + confirm button + status badge
  - `/projects` list
  - `/projects/[id]` project detail + tabs + decisions/policy UI + kanban summary/board tab
- DraftViewer component:
  - Tabs: IDEA (card UI), SCREENS (table), API (table), ERD (cards), QUESTIONS (selectable UI)
  - Reused in Draft and Project Artifact tab
- Decisions persistence on draft page:
  - localStorage key `draft:decisions:{artifactId}` before confirm
  - after confirm, decisions stored in DB (artifact.contentJson.decisions) and localStorage cleared
- Draft status:
  - DRAFT / DECIDED / CONFIRMED
  - if CONFIRMED: show "Open Project" button, DraftViewer readOnly

---

## Business Rules / Derived Policy

Decisions are stored as:
`contentJson.decisions = { schema_version, answers: {Q1, Q2, ...}, answeredAt }`

Policy derived from decisions:

- Q1:
  - "GitHub only" → auth.loginMethod = GITHUB_ONLY
  - "GitHub + Email" → auth.loginMethod = GITHUB_EMAIL
- Q2:
  - "1개" → repo.perProject = 1
  - "여러 개" → repo.perProject = MANY

Policy is returned by:

- POST `/projects/confirm` response
- GET `/projects/:id` response

Note: Repo-limiting enforcement will be implemented when repository add API exists.

---

## Definition of Done (Near-term)

1. E2E "Generate Draft" page

- Add a new page (e.g. `/generate`) with:
  - textarea for concept/behavior input
  - button triggers backend generate endpoint
  - navigate to `/drafts/{artifactId}` on success

2. LLM integration (after E2E page)

- Keep existing pipeline & Zod validation
- Replace Mock provider with LLM provider (OpenAI/Gemini)
- Strategy (MVP):
  - 1-shot bundle JSON generation (idea/screens/api/erd/questions)
  - 1 repair retry on JSON/schema failure
  - store modelName/promptHash/token usage when possible

3. Optional: Kanban card create API + UI

- POST `/projects/:id/kanban/cards` create a card in TODO column
- In service enforce derived policy later (repo constraints etc.)

---

## Constraints / Conventions

- Keep schemas validated (Zod) for AI outputs.
- For Next route handlers, prefer INTERNAL_BACKEND_URL for server-to-server calls in Docker.
- Keep UI: Tailwind + darkMode class via next-themes.
- Prefer idempotent backend initializers (upsert/createMany skipDuplicates).
- Avoid duplicating UI logic: reuse DraftViewer.

---

## Quick Test Commands

- Generate draft:
  curl -X POST http://localhost:3001/ai/project/generate -H "Content-Type: application/json" -d '{"ideaText":"...","language":"KO","mockPreset":"MEDIUM"}'
- Confirm:
  curl -X POST http://localhost:3001/projects/confirm -H "Content-Type: application/json" -d '{"artifactId":"...","title":"...","mode":"ONLINE","difficulty":"MEDIUM","decisions":{"Q1":"GitHub only","Q2":"1개"}}'
- Project:
  curl http://localhost:3001/projects/{projectId}
- Kanban:
  curl http://localhost:3001/projects/{projectId}/kanban

---

## E2E Scenario (Draft → Project)

1. Draft 생성
   - UI: `/generate`에서 아이디어 입력 → `Draft 생성` 클릭
   - API: POST `/ai/project/generate`
   - 결과: AiArtifact(Draft) 저장, `meta.artifactId` 반환
2. Questions 선택
   - UI: `/drafts/{artifactId}`에서 Questions 답변 선택
   - 상태: Draft status가 DECIDED로 표시
3. Confirm
   - UI: Draft 상세에서 Confirm 실행
   - API: POST `/projects/confirm`
   - 결과: Project 생성, artifact에 decisions 저장 + projectId 연결
4. Project 생성 확인
   - UI: `/projects/{id}`로 이동
   - 결과: Project + LatestArtifact + Policy 조회
5. Kanban / Repo 정책 반영
   - Kanban: GET `/projects/{id}/kanban` (없으면 자동 생성)
   - Policy: decisions 기반으로 auth/repo 정책 표시 (enforcement는 추후)
