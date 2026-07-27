# Architecture — Artier Chat

## Modul & Shared Services

```
┌───────────────────────────────────────────────────────────────────────┐
│                        Artier Dashboard                               │
│  ┌─────────────────────────┐  ┌─────────────────────────────────────┐ │
│  │     Artier Chat         │  │        Artier Claw                   │ │
│  │  (percakapan murni)     │  │  (agentic, tool/ skill execution)   │ │
│  │  chat → streaming →     │  │  dynamic role → skill dispatch →    │ │
│  │  artifact render        │  │  loop reasoning → result            │ │
│  └─────────────────────────┘  └─────────────────────────────────────┘ │
│                          │                        │                   │
│                          ▼                        ▼                   │
│              ┌────────────────────────────────────────┐               │
│              │         Provider System (shared)        │               │
│              │  OpenAI-compatible | Anthropic-compatible│              │
│              │  Multi-type: chat/agent/image-gen/video  │              │
│              └────────────────────────────────────────┘               │
│              ┌────────────────────────────────────────┐               │
│              │      Media Gen Service (shared)         │               │
│              │  Agnes AI | Custom Provider adapter    │               │
│              │  Auto image-to-URL via object storage   │               │
│              └────────────────────────────────────────┘               │
│              ┌────────────────────────────────────────┐               │
│              │      Skill & Agent Library (shared)     │               │
│              │  skills | agents | automation templates │               │
│              └────────────────────────────────────────┘               │
└───────────────────────────────────────────────────────────────────────┘
```

## Kontrak Interface Penting

### ProviderService
```typescript
interface ProviderService {
  list(type?: ProviderType): ProviderProfile[];
  get(id: string): ProviderProfile;
  create(profile: CreateProviderDTO): ProviderProfile;
  update(id: string, data: UpdateProviderDTO): ProviderProfile;
  delete(id: string): void;
  decryptKey(id: string): string; // hanya di memory
  getActiveForModule(module: 'chat' | 'claw' | 'image-gen' | 'video-gen'): ProviderProfile;
}
```

### MediaGenService
```typescript
interface MediaGenService {
  generateImage(params: ImageGenParams): Promise<{ url: string }>;
  generateVideo(params: VideoGenParams): Promise<{ taskId: string; poll(): Promise<VideoResult> }>;
  uploadReference(file: Buffer, fileName: string): Promise<{ url: string; cleanup(): void }>;
}
```

### SkillLibrary
```typescript
interface SkillLibrary {
  search(query: string, type?: SkillType): Skill[];
  get(id: string): Skill;
  create(skill: CreateSkillDTO): Skill;
  update(id: string, data: UpdateSkillDTO): Skill;
  delete(id: string): void;
  matchForPrompt(prompt: string): { persona: Persona | null; requiredSkills: Skill[] };
}
```

### ClawRuntime
```typescript
interface ClawRuntime {
  startSession(prompt: string, providerId: string): ClawSession;
  processTurn(sessionId: string, message: string): AsyncIterable<ClawEvent>;
  // events: 'thinking' | 'tool_call' | 'tool_result' | 'skill_confirm' | 'text' | 'done' | 'error'
  interrupt(sessionId: string): void;
}
```

### N8nMCPClient
```typescript
interface N8nMCPClient {
  searchWorkflows(query?: string): WorkflowSummary[];
  createWorkflow(name: string, nodes: any[]): { id: string };
  executeWorkflow(id: string): { executionId: string };
  getWorkflowDetails(id: string): WorkflowDetail;
}
```

### OnlyOfficeMCPClient
```typescript
interface OnlyOfficeMCPClient {
  // Tool: fill_template — replace placeholders in docx/pptx/xlsx
  fillTemplate(params: { 
    templateUrl: string; 
    replacements: Record<string, string>;
    outputName?: string;
  }): Promise<{ url: string; format: string }>;

  // Tool: create_document — generate doc from scratch via Office JS script
  createDocument(params: {
    script: string;          // raw Office JS API script
    outputFormat: 'docx' | 'xlsx' | 'pptx';
  }): Promise<{ url: string; format: string }>;

  // Tool: convert_document — cross-format conversion
  convertDocument(params: {
    url: string;
    targetFormat: 'pdf' | 'docx' | 'html' | 'markdown';
  }): Promise<{ url: string; format: string }>;

  // Tool: edit_presentation — update slides, charts, text
  editPresentation(params: {
    templateUrl: string;
    slides: SlideEdit[];
    addSlides?: SlideDef[];
  }): Promise<{ url: string }>;

  // Tool: extract_content — read text/tables from document
  extractContent(params: {
    url: string;
    type: 'text' | 'tables' | 'all';
  }): Promise<{ content: any }>;

  // Tool: execute_builder_script — raw Document Builder API script
  executeBuilderScript(params: {
    script: string;
    async?: boolean;
  }): Promise<{ urls: Record<string, string> }>;
}
```

### OnlyOffice MCP Server (Custom — dibangun sendiri)
Karena OnlyOffice tidak punya native MCP server (beda dengan n8n yang built-in sejak v2.20+), kita buat wrapper MCP server sendiri. Container terpisah di network `onlyoffice-network`, berkomunikasi dengan Document Builder API internal.

```
┌─────────────────┐    MCP over HTTP     ┌──────────────────────────────┐
│  Artier Claw     │ ◄─────────────────► │  OnlyOffice MCP Server       │
│  (MCP client)    │    tools:            │  (custom Node.js/TS)         │
│                   │    fill_template    │                              │
│                   │    create_document  │  ┌────────────────────────┐  │
│                   │    convert_format   │  │  Document Builder API  │  │
│                   │    edit_presentation│  │  POST /docbuilder     │  │
│                   │    extract_content  │  └────────┬───────────────┘  │
│                   │    execute_script   │           │                    │
│                   └─────────────────────┘           ▼                    │
│                                         ┌────────────────────────┐  │
│                                         │  OnlyOffice Document   │  │
│                                         │  Server Container      │  │
│                                         │  (onlyoffice/documentserver)│
│                                         └────────────────────────┘  │
│                                         ┌────────────────────────┐  │
│                                         │  MinIO (template +     │  │
│                                         │  output storage)       │  │
│                                         └────────────────────────┘  │
└─────────────────────────────────────────┴──────────────────────────┘
```

## Pola Alur Penting

### Auto image-to-URL
Upload → object storage → signed URL (1h) → kirim ke provider → auto-hapus setelah task selesai (+1h grace)

### AI-assisted OnlyOffice editing (via MCP)
User prompt → Claw panggil OnlyOffice MCP Server tool → server execute Document Builder API → output ke MinIO → Claw kirim signed URL ke user → user bisa buka embed editor untuk edit manual

### Auto image-to-URL

### n8n Automation via MCP
User NL prompt → Claw tentukan workflow structure → MCP call ke n8n create workflow → preview ke user → user approve → simpan ref di skill library

---

## Versi Library/SDK (dicek 2026-07-27 via Context7)

| Library | Versi | Catatan |
|---------|-------|---------|
| **Next.js** | v16.x (latest), v15.x LTS | App Router, React 19 |
| **Tailwind CSS** | v4.x | `@import "tailwindcss"`, inline `@theme`, no separate config file |
| **shadcn/ui** | v3.x (CLI @latest) | `npx shadcn@latest init -t next`, komponen Radix + Aria |
| **Prisma** | v7.x | `prisma.config.ts`, `prisma migrate deploy` |
| **Zustand** | v5.x | state management React |
| **uWebSockets.js** | v20.x | WebSocket + HTTP, 10x+ performa Socket.IO |
| **OnlyOffice Doc Server** | v8.x (image `onlyoffice/documentserver`) | JWT default sejak v7.2, config via env vars |
| **n8n MCP Server** | v2.20.0 minimum | Instance-level MCP, endpoint `/mcp-server/http`, Bearer token |
| **Agnes AI** | terkini | Image: `POST /v1/images/generations` (sync). Video: `POST /v1/videos` (async) |
| **reveal.js** | v5.x | CDN `<script>` + API `Reveal.initialize()`, no build step |
| **PostgreSQL** | 16 | Database relasional |
| **Redis** | 7 | Cache, queue, pub/sub |
| **MinIO** | latest | Object storage S3-compatible |
| **Podman** | 5.x | Quadlet `.container`/`.network`/`.volume` |

---

## Deployment: Container & Quadlet

```
┌─────────────────────────────────────────────────────┐
│          Caddy reverse proxy (:443)                  │
├─────────────────────────────────────────────────────┤
│  Network: artier-internal                            │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐       │
│  │ Artier │ │ Postgres│ │ Redis  │ │ MinIO  │       │
│  │ App    │ │ :5432  │ │ :6379  │ │ :9000  │       │
│  └────────┘ └────────┘ └────────┘ └────────┘       │
│  ┌────────┐ ┌──────────────┐                        │
│  │Media   │ │ Sandbox CU   │ (network terisolasi)   │
│  │Gen     │ └──────────────┘                        │
│  └────────┘                                         │
├─────────────────────────────────────────────────────┤
│  Network: n8n-network                               │
│  ┌──────────────────────────────┐                   │
│  │  n8n (BYO) :5678            │                   │
│  │  MCP endpoint /mcp-server   │                   │
│  └──────────────────────────────┘                   │
├─────────────────────────────────────────────────────┤
│  Network: onlyoffice-network                        │
│  ┌──────────────────────────────┐  ┌──────────────┐ │
│  │  OnlyOffice DocServer        │  │  OnlyOffice  │ │
│  │  :80 (internal)              │  │  MCP Server  │ │
│  │                              │  │  :3001       │ │
│  └──────────────────────────────┘  └──────────────┘ │
└─────────────────────────────────────────────────────┘
```

### Dependency Antar Container
```
Caddy → [Artier, OnlyOffice, MinIO (public)]
Artier → [Postgres, Redis, MinIO, MediaGen, n8n (MCP), OnlyOffice]
MediaGen → [MinIO]
n8n → [Postgres (opsional, BYO)]
```
