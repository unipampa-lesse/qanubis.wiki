# Migration Plan: qanubis-legacy → qanubis

This document tracks the migration of QAnubis from the original Laravel/PHP stack to a modern TypeScript/Next.js stack. It records not just *what* is being done, but *why* each decision was made, so future contributors can understand the rationale.

---

## Why migrate at all?

The legacy application (qanubis-legacy) works, but its stack creates friction for open-source contribution:

- PHP/Laravel requires a separate environment setup (Composer, PHP, MySQL/Postgres)
- Frontend is jQuery + Bootstrap with no type safety or component model
- No automated testing pipeline
- Hard to deploy without a traditional server

The new stack lowers the barrier for contributors and makes the codebase easier to evolve long-term.

---

## Stack decisions

### TypeScript + Next.js (App Router) — no separate backend

**Decision:** The entire application lives in a single Next.js project. There is no separate REST or GraphQL backend service.

**Why:**
- The app is CRUD + PDF viewing + charts. None of this requires a dedicated backend process.
- PDF rendering and D3/chart visualizations are client-side regardless of the backend choice.
- A single deployable unit is simpler to maintain for a small open-source team.
- Next.js Server Actions and tRPC Route Handlers cover everything Laravel's controllers did.

**Trade-off accepted:** Serverless function cold starts are a minor UX consideration but acceptable for a research tool that is not latency-critical.

---

### tRPC for API layer

**Decision:** All client↔server communication goes through tRPC. No REST endpoints.

**Why:**
- End-to-end TypeScript type safety — the client knows the exact shape of every response without a separate contract/schema file.
- Zod validation on inputs at the procedure level replaces Laravel's Form Requests.
- Already set up in the project with `publicProcedure` and `protectedProcedure`.

---

### Object storage for PDFs (S3-compatible)

**Decision:** PDFs are stored in an S3-compatible object storage service, not on the local filesystem.

**Why:**
- Next.js deployed on any container is stateless — files written to disk do not persist between requests.
- The legacy app stored files at `storage/app/public/{user}/{project}/` which is incompatible with this model.
- S3-compatible APIs (AWS S3, Cloudflare R2, MinIO for self-hosting) are supported by all major hosting providers.

**For local development:** MinIO via Docker Compose will be used as a drop-in S3 replacement so contributors don't need cloud credentials.

---

### Provider pattern for all external services

**Decision:** All external service integrations (storage, email) are abstracted behind TypeScript interfaces. Application code depends on the interface, never on the concrete SDK.

**Why:**
- An open-source project must allow self-hosters to use their own infrastructure without forking the code.
- Swapping a provider (e.g. MinIO → Cloudflare R2, MailHog → Brevo) requires only setting an environment variable and optionally adding a new implementation class.
- Prevents accidental direct SDK imports from spreading across the codebase.

See [Architecture](Architecture.md) for the full interface definitions, implementations, and factory pattern.

---

### ORM: Prisma

**Decision:** Prisma as the ORM for database access.

**Why:**
- Most widely adopted ORM in the TypeScript/Node.js ecosystem — familiar to most contributors.
- Auto-generated, fully typed client from the schema file eliminates a whole class of runtime errors.
- `prisma migrate` gives a clear, auditable migration history analogous to Laravel's migrations.
- Excellent documentation lowers the barrier for new open-source contributors.

**Schema location:** `prisma/schema.prisma` in the `qanubis/` project root.

---

### Authentication

**Decision:** NextAuth v4 with Google OAuth (already implemented) + email/password to be added.

**Why email/password too:** The legacy app had email/password login with verification. Not all researchers have or want to use a Google account.

---

### Email: Nodemailer + MailHog (dev) + configurable SMTP (production)

**Decision:** Nodemailer as the email library. MailHog in Docker Compose for local development. Production SMTP provider configured via environment variables.

**Why not a SaaS provider as a hard dependency:**
- Open-source contributors should be able to run the full application locally with `docker compose up` — no external accounts needed.
- MailHog captures all outgoing emails and exposes them at `http://localhost:8025`, making email flows (verification, invites, password reset) testable with zero configuration.
- In production, any SMTP-compatible service works: Resend, Brevo, Gmail, or a self-hosted mail server. The maintainer configures it via `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS` environment variables.

**Cost:** Free at any scale for self-hosters. For the official hosted instance, Brevo's free tier (300 emails/day, 9,000/month) is sufficient for a research tool at early scale.

---

### Rich text editor: Tiptap

**Decision:** Tiptap with `@tiptap/starter-kit` for memo content editing.

**Why:**
- MIT licensed core — no cost at any scale.
- `StarterKit` covers all memo needs: headings, bold, italic, lists, blockquotes, code blocks.
- Outputs structured JSON (not HTML), which aligns with the `Memo.content: Json` schema field and keeps rendering logic separate from stored data.
- Largest community among React rich-text editors — most familiar to contributors.
- The paid Tiptap extensions (real-time collaboration, AI) are not needed.

---

### Deployment strategy

**Decision:** VPS with Docker is the only production target.

**Why VPS over serverless platforms:**
- Serverless functions have short timeouts (10–60 s) that can be exceeded during PDF metadata extraction on large files.
- Self-hosted research institutions need full control over their data — no data should flow through a third-party hosting provider's infrastructure.
- Docker on a VPS (Hetzner, DigitalOcean, etc.) costs ~€5–10/month and has no platform constraints.

**Release pipeline:**
- CI builds a Docker image and publishes to **GitHub Container Registry (GHCR)** — free for public repositories.
- Self-hosters pull the image: `docker pull ghcr.io/unipampa-lesse/qanubis:latest`

See [Architecture](Architecture.md) for the full deployment diagram and environment variable reference.

---

## Timeline context

This is a solo project with an 8-month window to deliver v1. Phase estimates below reflect solo development pace. The PDF viewer (Phase 4) is the highest-risk phase and should be prioritized — it is the core feature of the tool and requires the most iteration to feel right.

The word cloud visualizations have been moved to v2 to create buffer time. Everything else in [Features v1](Features.md) is in scope.

---

## Migration phases

### Phase 1 — Foundation ✅ *completed*
> Goal: the app can persist and retrieve data, and all external service abstractions are in place.

- [x] Add `output: 'standalone'` to `next.config.ts`
- [x] Set up Prisma 7 with full schema — all entities from [Domain Model](Domain_Model.md)
- [x] Implement `IStorageProvider` interface + `S3StorageProvider` (covers MinIO + R2 + S3)
- [x] Implement `IEmailProvider` interface + `NodemailerEmailProvider`
- [x] Add MailHog, MinIO, and MinIO bucket init to `docker compose up -d`
- [x] Add `PrismaAdapter` to NextAuth — OAuth accounts persist correctly
- [x] Add email/password `CredentialsProvider` to NextAuth with bcrypt
- [x] Create `src/lib/env.ts` — Zod validation of all env vars at startup (fail-fast)
- [x] Create `src/app/api/health/route.ts` — health check endpoint for load balancers
- [x] Create `.env.example` with all local defaults pre-filled
- [x] Create `prisma/seed.ts` with admin user, researcher, project, codes, memo
- [x] Add `pnpm setup`, `prisma:migrate`, `prisma:seed`, `prisma:generate`, `prisma:studio` scripts
- [x] Add `prisma:generate` step to CI workflows (pr-validation + release)
- [x] Add performance indexes to schema (`Session.userId`, `Quote.documentId`, `Quote.createdById`, `QuoteComment`, `SupportTicket`, `TicketMessage`)

**Implementation notes:**
- Prisma 7 requires `prisma/config.ts` with `defineConfig({ datasource: { url } })` — the `url` is no longer in `schema.prisma`
- `PrismaClient` is initialized with `new PrismaPg(pool)` adapter from `@prisma/adapter-pg`
- Storage provider: MinIO (local) and S3/R2 (production) use the same `S3StorageProvider` — only env vars differ
- `pnpm setup` = `prisma migrate dev` + `prisma db seed`; run once after cloning

> **Note:** `ProjectMember` is introduced in Phase 1 because collaboration is a v1 requirement. Adding it later would require a breaking schema change. See [Features](Features.md) for role definitions.

---

### Phase 2 — Projects & Documents ✅ *completed*
> Goal: a user can create a project, invite collaborators, and upload a PDF.

- [x] Project CRUD (create, list, edit, delete)
- [x] Invite collaborators by email (owner only)
- [x] Member management: view members, change roles, remove members
- [x] Leave project (non-owner)
- [x] Transfer ownership to another member
- [x] Document upload to object storage (multipart, 50 MB limit)
- [x] Document listing per project
- [x] Document deletion with storage cleanup
- [x] PDF metadata extraction on upload (page count, embedded title)
- [x] Dashboard page — project grid with create modal
- [x] Project detail page — tabbed (Documents / Members)
- [x] Invite acceptance page (`/invite/[token]`)

**Implementation notes:**
- Authorization is enforced by three tRPC middleware: `projectProcedure` (any member), `collaboratorProcedure` (OWNER/COLLABORATOR), `ownerProcedure` (OWNER only). Each reads `input.projectId` and fetches the caller's `ProjectMember` record.
- Document upload is a `POST /api/upload/document` multipart route (not tRPC) because tRPC doesn't natively stream multipart bodies. The route enforces the same role check manually via `projectMember.findUnique`.
- `pdf-parse` is a CommonJS module — imported via `require()` in `src/lib/pdf.ts` to avoid ESM default-export issues. Metadata extraction is non-fatal; failures are swallowed and defaults (0 pages, null title) are stored.
- The caller's role is derived on the project detail page by matching `session.user.id` against the `member.list` response. The UI defaults to `COLLABORATOR` (read-only) while the member list is loading.
- `src/components/icons/index.tsx` — a small set of Heroicons SVG components used across Phase 2 UI; avoids adding a full icon library dependency for now.

---

### Phase 3 — Code scheme ✅ *completed*
> Goal: a user can define their coding hierarchy.

- [x] Code CRUD with parent-child relationships
- [x] Color assignment to codes
- [x] Code tree visualization (client-side)

**Implementation notes:**
- `code.list` uses `projectProcedure` (any member can read); `create`, `update`, `delete` use `collaboratorProcedure` (OWNER/COLLABORATOR only).
- Codes are stored flat in the DB and assembled into a tree client-side (`buildTree` in `CodesTab.tsx`) using a Map keyed by `id` — O(n) with two passes.
- `Code.parentId` FK is `ON DELETE SET NULL`: deleting a parent makes its children root-level codes, they are **not** deleted. `QuoteCode.codeId` is `ON DELETE CASCADE`: deleting a code removes its quote associations.
- Text color (`textColor`) is auto-derived from the background color on pick using a luminance calculation, but remains user-overridable.
- Delete confirmation (`DeleteConfirm` panel inline in the tree row) shows: quote count affected + direct child count. Children warning explicitly states they will become root codes, not be deleted.

---

### Phase 4 — PDF viewer & quote extraction ✅ *completed*
> Goal: the core analysis workflow works.

- [x] PDF.js integration in the browser
- [x] Text selection → quote creation flow
- [x] Assign one or more codes to a quote
- [x] Visual highlight overlay for coded quotes
- [x] Quote deletion
- [x] Quote comments/annotations

**Implementation notes:**
- `pdfjs-dist` v5 added to dependencies. Worker file (`pdf.worker.min.mjs`) is copied to `public/` by the `postinstall` script and served statically; the worker URL is `/pdf.worker.min.mjs`.
- pdfjs-dist v5 `page.render()` takes `{ canvas: HTMLCanvasElement, viewport }` — the `canvasContext` parameter was removed in this major version.
- `PdfViewer` is dynamically imported with `{ ssr: false }` in the viewer page because pdfjs-dist requires browser APIs.
- Text selection uses `window.getSelection()` + a tree-walk over the PDF.js text-layer DOM to compute global char offsets `{ start, end }` per page. These are stored in `Quote.position: Json`. Highlights are reconstructed client-side by reversing the offset walk and calling `Range.getClientRects()` to get bounding rectangles relative to the page container element.
- The text layer div has `role="document"` and holds the `onMouseUp` handler for selection capture.
- Selecting text shows an inline "Quote" button tooltip; clicking it immediately calls `quote.create` with no form. Code assignment and comments are done from the sidebar after creation.
- Highlight overlays are absolutely-positioned `<button>` elements rendered on top of the text layer; clicking one selects the corresponding quote in the sidebar.
- The viewer page lives at `/dashboard/projects/[projectId]/documents/[documentId]` and composes `PdfViewer` (left) with a quote sidebar (right). The sidebar groups quotes by page and includes lazy-loaded comments per quote.
- `quote.deleteComment` uses `projectProcedure` (any member) and adds a manual VIEWER guard: a VIEWER can delete their own comment but not others'.

---

### Phase 5 — Memos ✅ *completed*
> Goal: research notes are supported.

- [x] Memo CRUD per project

**Implementation notes:**
- `memo.list` returns summary rows (no content body) sorted by `updatedAt desc` — avoids sending Tiptap JSON on every tab open.
- `memo.get` fetches the full content for a single memo; called only when a memo is selected.
- `memo.update` accepts `name` and `content` independently, both optional — allows the name input to save without touching content and vice versa.
- `Prisma.InputJsonValue` cast is required when passing `Record<string, unknown>` to a `Json` field due to Prisma's strict JSON typing.
- `MemosTab` is a split-pane: memo list on the left (w-56), Tiptap editor on the right (flex-1). Selecting a memo triggers `memo.get`; the editor is dynamically imported with `ssr: false`.
- Content auto-saves 800 ms after the last keystroke via a debounced `setTimeout`; save status ("Saving…" / "Saved") is shown inline in the header.
- Memo name is editable inline: clicking the title enters edit mode (input), blur or Enter saves via `memo.update`, Escape cancels.
- `selectMemo(id)` wrapper co-locates selection + UI state reset (save status, name edit mode) to avoid a `useEffect` triggered only by `selectedId`.
- Auto-selection of the first memo uses the functional updater `setSelectedId(prev => prev ?? memos[0].id)` so no `selectedId` dependency is needed in the effect.
- `@tiptap/react` v3 and `@tiptap/starter-kit` v3 added to dependencies. Toolbar covers bold, italic, strikethrough, inline code, H2/H3, bullet/numbered lists, blockquote, code block, undo/redo.

---

### Phase 6 — Reports & visualizations ✅ *completed*
> Goal: analysis and export work.

- [x] Quotes × Codes heatmap (Observable Plot)
- [x] Code co-occurrence heatmap (Observable Plot)
- [ ] Codes treemap (d3-hierarchy) — deferred to v2
- [x] Quote explorer (filter by code + document)
- [x] Export: quotes grouped by code (text + CSV)
- [x] Export: quotes grouped by document (text + CSV)

> Word clouds moved to v2 — see [Features](Features.md).
> Codes treemap also moved to v2 to keep Phase 6 scope manageable.

**Implementation notes:**
- `report.quotes` tRPC procedure returns all quotes for a project across every document (document name, page, codes, author). Aggregation (heatmap matrices, export grouping) is done client-side to avoid complex SQL and keep the server layer simple.
- `ChartsPanel` uses `@observablehq/plot` v0.6 dynamically imported with `ssr: false`. Two charts: Quotes × Codes heatmap (`cell` mark, blues scheme) and Code Co-occurrence heatmap (`cell` mark, greens scheme — symmetric, both triangles rendered).
- `QuoteExplorer` filters client-side by document, code, and free-text search. No pagination for v1; the number of quotes in a research project is typically small.
- `ExportPanel` generates files entirely in the browser (`Blob` + `URL.createObjectURL`) — no server API needed. Outputs `.txt` and `.csv` for both "by code" and "by document" groupings.
- All three sub-features live in a `ReportsTab` with its own sub-tab bar (Explorer / Charts / Export), mounted as a project tab between Memos and Members.

---

### Phase 7 — Admin panel ✅ *completed*
> Goal: administrators can monitor the tool, manage users, and handle support.

- [x] Admin-only route group (`/dashboard/admin`) with server-side role guard
- [x] User list with stats and role management (suspend / make admin)
- [x] Projects overview with stats
- [x] Platform stats dashboard (users, projects, documents, quotes, tickets)
- [x] Support ticket list and message thread
- [x] Ticket status management (OPEN → IN_PROGRESS → RESOLVED → CLOSED)
- [ ] Usage metrics chart (activity over time) — deferred to v2

**Implementation notes:**
- `adminProcedure` added to `trpc.ts`: a middleware on top of `protectedProcedure` that fetches the user record and throws `FORBIDDEN` if `role !== ADMIN`.
- Admin routes live under `/dashboard/admin/` so they inherit the dashboard shell (sidebar + header). A server component `layout.tsx` in that segment calls `getAuthSession()` + Prisma role check and redirects to `/dashboard` for non-admins — the guard is enforced before any client JS runs.
- `user.me` tRPC procedure added: returns current user's id, name, email, and role. Used by `AppSidebar` to conditionally render the Admin nav link (shown only when `role === ADMIN`).
- Admin router: `stats`, `listUsers`, `updateUser`, `listProjects`, `listTickets`, `getTicket`, `updateTicketStatus`, `replyTicket`.

---

### Phase 8 — Polish & parity ✅ *completed*
> Goal: feature parity with qanubis-legacy confirmed, ready for public release.

- [x] Edit project metadata from the project page (name, description, color)
- [x] PDF download button on the documents tab (lazy presigned URL, force-download via `ResponseContentDisposition`)
- [x] User profile page (`/dashboard/profile`) — display name editing and password change
- [x] Support ticket workflow — user-facing: open ticket, view thread, reply, re-opens on reply if RESOLVED
- [x] Reports: Summary sub-tab — Documents table (quote count, codes used) and Codes table (quote count, documents)
- [x] Scanned PDF detection — warning banner when `page.getTextContent()` returns no items on page 1
- [x] Replace all `window.confirm()` calls with `ConfirmModal` component
- [x] Fix modal z-index stacking (AppHeader `z-99999` → all modals `z-[100000]`)
- [x] Expand seed data — 5 users covering all roles, 2 projects, hierarchical codes, memos, support tickets
- [x] Update User Manual in wiki (complete v1 manual)
- [x] Update Contribution Guidelines for new stack (seed accounts, local setup)

**Implementation notes:**
- `EditProjectModal` added alongside the existing `CreateProjectModal`; wired via owner-only "Edit project" button on the project detail page.
- `document.getDownloadUrl` tRPC procedure generates a presigned URL with `ResponseContentDisposition: attachment; filename="..."`. `DownloadButton` component uses `enabled: fetch` flag so the URL is only generated on demand.
- Profile page uses two separate tRPC mutations: `user.updateProfile` (name) and `user.changePassword` (current password verified with bcrypt before updating). Password section hidden for OAuth-only accounts.
- `support` router added: `createTicket`, `listMyTickets`, `getMyTicket`, `replyToMyTicket`. Replying to a RESOLVED ticket re-opens it automatically.
- `SummaryPanel` component added to the Reports tab between Charts and Export sub-tabs.
- Scanned PDF detection: `page.getTextContent()` called once on page 1 after load; if `items.length === 0`, a warning banner renders above the page navigation.
- `ConfirmModal` component created in `src/components/ui/`; uses `z-[100000]` to render above the sticky AppHeader (`z-99999`).
- Admin stats `openTickets` counter now filters `status IN ("OPEN", "IN_PROGRESS")` instead of counting all tickets.
- Admin projects list now includes quote count column via `_count.quotes`.

---

### Chart libraries for reports

**Decision:** Observable Plot as the primary chart library, with targeted D3 usage where Plot falls short.

**Why Observable Plot:**
- Created by the author of D3; built on top of D3 internally.
- Declarative, concise API — a heatmap that takes 100 lines in raw D3 takes ~10 in Plot.
- Designed for exploratory data analysis, which matches the research use case of QAnubis.
- Composes naturally with direct D3 calls when needed.

**Chart-by-chart breakdown:**

| Chart | Library | Reason |
|-------|---------|--------|
| Quotes × Codes heatmap | Observable Plot (`cell` mark) | Natively supported |
| Code co-occurrence heatmap | Observable Plot (`cell` mark) | Natively supported |
| Codes word cloud | `d3-cloud` | No native word cloud in Plot or any React lib |
| Quote text word cloud | `d3-cloud` | Same as above |
| Codes treemap | `d3-hierarchy` | Plot has no treemap; D3 hierarchy is the standard |
| Summary tables | React components | Plain HTML tables, no chart library needed |

**Trade-off accepted:** Two chart types require direct D3 usage. Since Observable Plot is built on D3, mixing them in the same project is natural and has no extra cost.

---

## Open decisions

Decisions that need to be made before the relevant phase starts. Each item links to the phase it blocks.

| Decision | Blocks | Options | Notes |
|----------|--------|---------|-------|
| **User avatar storage** | Phase 1 | Generated avatar (DiceBear/Gravatar — no storage needed) vs uploaded image in object storage | Generated avatars are zero-cost and zero-complexity; uploaded images require resize/thumbnail pipeline |
| **Password policy** | Phase 1 | Min length, complexity rules | Minimum: 8 characters. Complexity rules TBD |
| **JWT session duration** | Phase 1 | 1 day, 7 days, 30 days | Affects UX (how often users re-login) vs security |
| **Concurrent edit conflict strategy** | Phase 2+ | Last-write-wins vs optimistic locking vs real-time sync | Last-write-wins is simplest for v1; real-time sync is v2 |
| **Quote text editability** | Phase 4 | Allow editing selected text after creation vs codes/comments only | Editing text post-creation risks breaking the `position` offsets |
| **Admin notification for new tickets** | Phase 7 | Email notification vs in-app only | Needs email provider configured; can be in-app only for v1 |

---

---

## Testing strategy

Tests live in `qanubis/tests/`. Stack: **Vitest + React Testing Library**.

### What to test and when

| Type | What | When to write |
|------|------|---------------|
| **Unit — providers** | `S3StorageProvider`, `NodemailerEmailProvider` with mocked SDK clients | When implementing providers (Phase 1 ✅ — tests pending) |
| **Unit — tRPC procedures** | Input validation (Zod), authorization guards, business logic | Together with each procedure |
| **Unit — utilities** | Pure functions (e.g. PDF position utils, color contrast checks) | When the function is written |
| **Integration — auth** | Sign-up, sign-in, invite flow with a real test DB | Phase 2 |
| **E2E — core workflow** | Upload PDF → create quote → assign code → view in report | Phase 4 (PDF viewer complete) |

### What NOT to test
- Next.js routing and middleware behavior (framework-level)
- Prisma query syntax (covered by TypeScript types)
- Third-party library internals

### Provider test pattern

Providers use real SDKs internally. Unit tests mock the SDK client, not the network:

```ts
// tests/providers/storage.test.ts
import { S3StorageProvider } from "@/providers/storage/s3"
import { mockClient } from "aws-sdk-client-mock"
import { S3Client, PutObjectCommand } from "@aws-sdk/client-s3"

const s3Mock = mockClient(S3Client)

beforeEach(() => s3Mock.reset())

test("upload sends correct command", async () => {
  s3Mock.on(PutObjectCommand).resolves({})
  const provider = new S3StorageProvider()
  await provider.upload("projects/x/doc.pdf", Buffer.from(""), "application/pdf")
  expect(s3Mock.calls()).toHaveLength(1)
})
```

The `aws-sdk-client-mock` package needs to be installed when writing these tests.

---

*This document is updated as decisions are made. Each completed phase should have its implementation notes added here before moving to the next.*
