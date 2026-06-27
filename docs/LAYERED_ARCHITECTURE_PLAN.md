# 개인 Agent: Layered Architecture 계획

**범위:** 본인 Google 계정 1개, 로컬 머신에서 실행하는 개인 Privacy Copilot Agent.
**주 Surface:** Web UI (Next.js). **스택:** Next.js App Router + TypeScript monorepo.

---

## 0. 4-Layer Architecture Overview

```mermaid
flowchart TB
  subgraph surface [Layer 1 - Surface / Interface]
    WebPages["Next.js Pages\n/ /chat /analysis"]
    RestAPI["REST API\n/api/analyze /api/gmail"]
    CLI["CLI scripts/\n(dev/debug)"]
  end

  subgraph frontend [Layer 2 - Frontend]
    Components["React Components\nChatPanel, EmailList, ReportView"]
    Hooks["Client Hooks\nuseAnalyze, useGmailSearch"]
    State["TanStack Query / SWR"]
  end

  subgraph backend [Layer 3 - Backend]
    RouteHandlers["Next.js Route Handlers"]
    CoreService["PrivacyAnalysisService"]
    DTO["DTO / Zod schemas"]
  end

  subgraph integration [Layer 4 - Integration]
    LlmAdapter["packages/llm\nCursor SDK adapter"]
    GwsAdapter["packages/gws\ngws CLI adapter"]
  end

  subgraph external [External]
    CursorAPI["Cursor Agent API"]
    GwsCLI["gws CLI"]
    GoogleWS["Gmail / Drive / Docs"]
  end

  WebPages --> Components
  Components --> Hooks
  Hooks --> State
  State -->|"fetch /api/*"| RestAPI
  RestAPI --> RouteHandlers
  CLI --> CoreService
  RouteHandlers --> CoreService
  CoreService --> LlmAdapter
  CoreService --> GwsAdapter
  LlmAdapter --> CursorAPI
  GwsAdapter --> GwsCLI
  GwsCLI --> GoogleWS
```

### 레이어별 책임

| Layer | 역할 | 금지 사항 |
|-------|------|-----------|
| **Surface** | 사용자/외부와의 접점 (URL, HTTP, CLI) | 비즈니스 로직, LLM/GWS 직접 호출 |
| **Frontend** | UI 렌더링, 사용자 입력, API 호출 | Cursor SDK, gws subprocess |
| **Backend** | 오케스트레이션, 검증, DTO 변환 | UI 코드, 외부 API raw 호출 |
| **Integration** | Cursor SDK / gws CLI 어댑터 | HTTP/UI 관심사 |

**의존 방향:** Surface → Backend → Integration → External (단방향)

---

## 0-1. Monorepo 구조

```
muse-privacy-copilot/
├── apps/
│   └── web/                          # Next.js App Router (Surface + Frontend + API)
│       ├── app/
│       │   ├── layout.tsx
│       │   ├── page.tsx              # Dashboard
│       │   ├── chat/page.tsx         # 대화형 분석
│       │   ├── analysis/[id]/page.tsx
│       │   └── api/
│       │       ├── analyze/route.ts  # POST: source + query → analysis
│       │       ├── gmail/route.ts    # GET: search messages
│       │       └── health/route.ts
│       ├── components/
│       │   ├── ChatPanel.tsx
│       │   ├── EmailList.tsx
│       │   └── AnalysisReport.tsx
│       ├── lib/
│       │   └── api-client.ts         # Frontend → Backend fetch wrapper
│       └── package.json
├── packages/
│   ├── core/                         # Backend domain logic
│   │   ├── src/
│   │   │   ├── env.ts                # zod env (CURSOR_API_KEY)
│   │   │   ├── privacy-service.ts    # PrivacyAnalysisService
│   │   │   ├── types.ts              # AnalysisResult, EmailSummary DTO
│   │   │   └── prompts.ts            # LLM system/user prompt templates
│   │   └── package.json
│   ├── llm/                          # Integration: Cursor SDK
│   │   ├── src/
│   │   │   ├── client.ts             # prompt(), createAgent(), stream()
│   │   │   └── errors.ts
│   │   └── package.json
│   └── gws/                          # Integration: gws CLI
│       ├── src/
│       │   ├── runner.ts             # runGws(), exit code handling
│       │   ├── gmail.ts              # listMessages, getMessage, decodeBody
│       │   └── drive.ts              # listFiles, exportDoc (later)
│       └── package.json
├── scripts/
│   └── cli-analyze.ts                # Surface: CLI entry (dev/debug)
├── .env.example
├── .nvmrc                            # Node 22+
├── package.json                      # workspace root
└── pnpm-workspace.yaml
```

---

## 0-2. Layer 1 — Surface (Interface)

Web-first. 브라우저가 주 진입점, CLI는 보조.

### Web Surface (REST API)

| Endpoint | Method | Input | Output |
|----------|--------|-------|--------|
| `/api/health` | GET | — | `{ status, gwsAuth, llmReady }` |
| `/api/gmail` | GET | `?q=&limit=` | `{ messages: EmailSummary[] }` |
| `/api/analyze` | POST | `{ source, query?, text?, messageId? }` | `{ analysis: AnalysisResult }` |
| `/api/analyze/stream` | POST | same | SSE stream (Phase 2) |

### Web Surface (Pages)

| Route | 설명 |
|-------|------|
| `/` | Dashboard — gws/auth 상태, 최근 분석 |
| `/chat` | 자연어로 "프라이버시 관련 메일 분석해줘" |
| `/analysis/[id]` | 분석 결과 상세 (수집항목, 제3자, 보관기간) |

### CLI Surface (보조)

```bash
pnpm cli --source gmail --query "subject:privacy"
pnpm cli --text "샘플 개인정보처리방침..."
```

→ `packages/core`의 `PrivacyAnalysisService`를 Backend API와 **동일하게** 호출.

---

## 0-3. Layer 2 — Frontend (Next.js)

**원칙:** Frontend는 `/api/*`만 호출. Integration layer 직접 접근 금지.

```mermaid
sequenceDiagram
  participant User
  participant ChatPanel as ChatPanel
  participant ApiClient as api_client
  participant API as api_analyze

  User->>ChatPanel: "privacy 메일 분석해줘"
  ChatPanel->>ApiClient: POST /api/analyze
  ApiClient->>API: { source: gmail, query: "subject:privacy" }
  API-->>ApiClient: AnalysisResult JSON
  ApiClient-->>ChatPanel: render report
  ChatPanel-->>User: 수집항목 / 제3자 / 보관기간 표시
```

**주요 컴포넌트:**
- `ChatPanel` — 사용자 입력 + 분석 요청 + 스트리밍 응답 (Phase 2)
- `EmailList` — `/api/gmail` 결과 목록, 클릭 시 분석 트리거
- `AnalysisReport` — 구조화된 JSON → readable UI (테이블/카드)

**Client 데이터 fetching:** TanStack Query (`useQuery`, `useMutation`)

**개인 Agent 보안:** `localhost:3000` only. middleware에서 `127.0.0.1` 체크 (선택).

---

## 0-4. Layer 3 — Backend (Core + API Routes)

### PrivacyAnalysisService (packages/core)

핵심 오케스트레이션 — Surface 종류와 무관하게 동일 로직:

```typescript
class PrivacyAnalysisService {
  async analyze(input: AnalyzeInput): Promise<AnalysisResult> {
    // 1. Fetch content
    const text = input.text
      ?? (input.source === "gmail" ? await this.gws.fetchEmailBody(input) : await this.gws.fetchDriveDoc(input));
    // 2. Sanitize (optional)
    // 3. LLM analyze
    const raw = await this.llm.prompt(buildPrivacyPrompt(text));
    // 4. Parse + validate DTO
    return parseAnalysisResult(raw);
  }
}
```

### Route Handler (apps/web/app/api/analyze/route.ts)

Thin controller — 검증 + service 호출 + 응답:

```typescript
export async function POST(req: Request) {
  const body = analyzeInputSchema.parse(await req.json());
  const result = await privacyService.analyze(body);
  return Response.json({ analysis: result });
}
```

### DTO (packages/core/types.ts)

```typescript
interface AnalysisResult {
  collectedItems: string[];
  thirdPartySharing: string[];
  retentionPeriod: string;
  userRights: string[];
  riskLevel: "low" | "medium" | "high";
  summary: string;
}
```

---

## 0-5. Layer 4 — Integration (LLM + GWS)

### packages/llm — Cursor SDK Adapter

| 함수 | 용도 |
|------|------|
| `prompt(text): Promise<string>` | one-shot 분석 |
| `createAgent()` | multi-turn / MCP (Phase 2) |
| `streamPrompt(text): AsyncIterable<string>` | SSE용 스트리밍 |

설정: `CURSOR_API_KEY` from env, `local: { cwd }`, `model: composer-2.5`

### packages/gws — gws CLI Adapter

| 함수 | gws 명령 |
|------|----------|
| `listMessages(q, limit)` | `gws gmail users messages list` |
| `getMessage(id)` | `gws gmail users messages get` + base64 decode |
| `checkAuth()` | `gws auth status` |
| `runGws(args)` | generic subprocess wrapper |

**인증:** gws OAuth (`~/.config/gws/`). Backend/Integration에서 gws subprocess 실행 시 자동 사용.

---

## 0-6. End-to-End Data Flow (Gmail 분석)

```mermaid
sequenceDiagram
  participant Browser
  participant API as api_analyze
  participant Core as PrivacyAnalysisService
  participant Gws as packages_gws
  participant Llm as packages_llm
  participant Ext as External

  Browser->>API: POST { source: gmail, query: "subject:privacy" }
  API->>Core: analyze(input)
  Core->>Gws: listMessages(query)
  Gws->>Ext: gws gmail users messages list
  Ext-->>Gws: message IDs
  Core->>Gws: getMessage(id)
  Gws->>Ext: gws gmail users messages get
  Ext-->>Gws: email body
  Core->>Llm: prompt(emailText)
  Llm->>Ext: Cursor Agent API
  Ext-->>Llm: analysis text
  Llm-->>Core: raw response
  Core-->>API: AnalysisResult DTO
  API-->>Browser: JSON
```

---

## 보안 주의

API Key는 `.env`에만 저장하고 **절대 커밋하지 않습니다**. 노출된 키는 [Cursor Dashboard](https://cursor.com/dashboard/integrations)에서 **폐기 후 재발급**하는 것을 권장합니다.

---

## 사전 요구사항

| 항목 | 필요 |
|------|------|
| Node.js | **v22.13+** (`@cursor/sdk` 필수) |
| npm / pnpm | 패키지 설치용 |
| Google Cloud | `gws auth setup` 1회 (개인 GCP 프로젝트) |
| gws OAuth | `gws auth setup` + `login` (본인 계정) |

**개인 Agent이므로 불필요:** Service Account, Domain-Wide Delegation, Workspace Admin, Secret Manager

---

## 구현 Phase

### Phase 1 — Foundation (MVP Backend + Integration)
1. Monorepo scaffold (`apps/web`, `packages/core|llm|gws`)
2. `packages/llm` — Cursor SDK adapter
3. `packages/gws` — runner + gmail helpers
4. `packages/core` — PrivacyAnalysisService + DTO
5. `apps/web/app/api/*` — Route Handlers
6. `scripts/cli-analyze.ts` — CLI surface
7. gws auth setup (대화형)

### Phase 2 — Frontend (Web-first Surface)
1. Dashboard (`/`)
2. Chat UI (`/chat`) + AnalysisReport
3. EmailList + Gmail search 연동
4. TanStack Query hooks

### Phase 3 — Enhancement
1. SSE streaming (`/api/analyze/stream`)
2. gws MCP → Cursor Agent autonomous mode
3. Drive/Docs source 추가
4. 분석 이력 local storage (SQLite or JSON file)

---

## 검증 방법

```bash
nvm use && pnpm install
# .env: CURSOR_API_KEY
gws auth status
pnpm dev                          # Next.js localhost:3000
curl localhost:3000/api/health
curl -X POST localhost:3000/api/analyze \
  -H "Content-Type: application/json" \
  -d '{"source":"gmail","query":"subject:privacy","limit":1}'
pnpm cli --source gmail --query "subject:privacy"
pnpm typecheck
```

성공 기준: Web API + CLI 모두 동일 `PrivacyAnalysisService`로 Gmail → LLM → AnalysisResult DTO 반환.

---

## Appendix: GWS CLI 설치 및 인증

```bash
npm install -g @googleworkspace/cli
```

**인증 (로컬 개발):**
```bash
gws auth setup    # Google Cloud 프로젝트 생성, API 활성화, OAuth 로그인
gws auth login    # 필요 시 재로그인
gws auth status   # 인증 상태 확인
```

---

## 4-1. GWS CLI Email (Gmail) 동작 방식

GWS CLI는 Gmail API v1을 두 가지 방식으로 노출합니다.

### 명령어 패턴

| 패턴 | 예시 | 용도 |
|------|------|------|
| **Raw API** | `gws gmail users messages list --params '{...}'` | Gmail REST API 그대로 호출 |
| **Helper (`+`)** | `gws gmail +send`, `+reply`, `+triage`, `+watch` | 자주 쓰는 작업 단축 |

### 주요 Email 작업

**메일 검색:**
```bash
gws gmail users messages list \
  --params '{"userId": "me", "q": "subject:privacy is:unread", "maxResults": 10}'
```

**메일 본문 조회:**
```bash
gws gmail users messages get \
  --params '{"userId": "me", "id": "MESSAGE_ID", "format": "full"}'
```

**메일 발송:**
```bash
gws gmail +send --to "recipient@example.com" --subject "Privacy review" --body "..."
```

---

## 4-2. `gws auth setup` — 개인 Agent 1회 설정

```bash
npm install -g @googleworkspace/cli
gcloud auth login
gws auth setup
gws auth login -s gmail,drive,docs
gws auth status
```

### 자주 막히는 지점

| 문제 | 해결 |
|------|------|
| Access blocked | GCP Console → OAuth consent screen → Test users 추가 |
| Too many scopes | `gws auth login -s gmail,drive,docs` |
| gcloud not found | gcloud 설치 또는 수동 OAuth 설정 |

---

## 4-3. 개인 Agent 인증 전략

| 구성요소 | 저장 위치 | 설정 방법 |
|----------|-----------|-----------|
| Cursor LLM | `.env` → `CURSOR_API_KEY` | Cursor Dashboard에서 발급 |
| Google Workspace | `~/.config/gws/` (OS keyring) | `gws auth setup` + `gws auth login` |

### 개인 Agent에서 하지 않을 것

- Service Account + Domain-Wide Delegation
- Secret Manager / K8s 배포
- OAuth 앱 Google 검증 (verified app) — 본인만 쓰면 불필요

### (선택) Cursor Agent + gws MCP 연동

```typescript
await using agent = await Agent.create({
  apiKey: env.CURSOR_API_KEY,
  model: { id: env.CURSOR_MODEL },
  local: { cwd: process.cwd() },
  mcpServers: [{
    name: "gws",
    command: "gws",
    args: ["mcp", "-s", "gmail,drive,docs"],
  }],
});
```
