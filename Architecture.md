# Architecture

This document describes the technical architecture of QAnubis: how the layers are organized, how external services are abstracted, and how the application is deployed.

---

## Provider Pattern

QAnubis uses a **Provider/Adapter pattern** for all external services. Application code never imports an SDK directly — it depends only on a TypeScript interface. Swapping providers (e.g. replacing MinIO with S3) requires only:

1. Implementing the interface for the new provider
2. Changing an environment variable

No changes to routers, components, or business logic.

### Providers and their implementations

| Provider | Interface | Implementations | Selected via |
|----------|-----------|-----------------|-------------|
| Storage | `IStorageProvider` | `MinioStorage`, `S3Storage` | `STORAGE_PROVIDER` env |
| Email | `IEmailProvider` | `NodemailerEmail` | `EMAIL_PROVIDER` env (extensible) |

### Storage provider

```ts
// src/providers/storage/interface.ts
interface IStorageProvider {
  upload(key: string, buffer: Buffer, contentType: string): Promise<void>
  getPresignedUrl(key: string, expiresInSeconds?: number): Promise<string>
  delete(key: string): Promise<void>
  exists(key: string): Promise<boolean>
}
```

**Implementations:**

| Class | `STORAGE_PROVIDER` value | Use case |
|-------|--------------------------|----------|
| `MinioStorage` | `minio` | Local development, self-hosted production |
| `S3Storage` | `s3` | AWS S3 or Cloudflare R2 (same S3-compatible API) |

`S3Storage` works for both AWS S3 and Cloudflare R2 — they share the same SDK (`@aws-sdk/client-s3`). Only the endpoint URL differs, set via `STORAGE_ENDPOINT`.

**Factory:**
```ts
// src/providers/storage/index.ts
export function getStorageProvider(): IStorageProvider {
  switch (process.env.STORAGE_PROVIDER) {
    case 's3':    return new S3Storage()
    case 'minio': return new MinioStorage()
    default:      return new MinioStorage() // local dev default
  }
}
```

### Email provider

```ts
// src/providers/email/interface.ts
interface IEmailProvider {
  send(options: {
    to: string | string[]
    subject: string
    html: string
    text?: string
  }): Promise<void>
}
```

**Implementations:**

| Class | `EMAIL_PROVIDER` value | Use case |
|-------|------------------------|----------|
| `NodemailerEmail` | `nodemailer` (default) | Any SMTP — MailHog (dev), Brevo, Gmail, self-hosted |

Adding a new provider (e.g. Resend) means creating `src/providers/email/resend.ts` implementing `IEmailProvider` and adding a case in the factory. Nothing else changes.

**Factory:**
```ts
// src/providers/email/index.ts
export function getEmailProvider(): IEmailProvider {
  switch (process.env.EMAIL_PROVIDER) {
    case 'nodemailer': return new NodemailerEmail()
    default:           return new NodemailerEmail()
  }
}
```

### File structure

```
src/
└── providers/
    ├── storage/
    │   ├── interface.ts      ← IStorageProvider
    │   ├── minio.ts          ← MinioStorage
    │   ├── s3.ts             ← S3Storage (AWS S3 + Cloudflare R2)
    │   └── index.ts          ← factory
    └── email/
        ├── interface.ts      ← IEmailProvider
        ├── nodemailer.ts     ← NodemailerEmail
        └── index.ts          ← factory
```

---

## Application layers

```
Browser
  │
  ├── React components (Client Components)
  │     └── tRPC client (src/server/client.tsx)
  │
  └── React Server Components
        └── tRPC server caller (src/server/server.tsx)

Next.js App Router (src/app/)
  │
  ├── /api/trpc/[trpc]   ← tRPC HTTP handler
  └── /api/auth/[...]    ← NextAuth handler

tRPC Routers (src/server/routers/)
  │
  ├── Uses Prisma client   → PostgreSQL
  └── Uses providers/      → Storage, Email
```

All business logic lives in tRPC procedures. Routers are the only place that call `getStorageProvider()` or `getEmailProvider()`.

---

## Deployment targets

### Production — VPS with Docker

The recommended production deployment. Full control, no vendor constraints, no serverless timeouts.

```
VPS
├── Docker container: qanubis app (Next.js standalone)
├── Docker container: PostgreSQL
├── Docker container: MinIO  ← or swap to Cloudflare R2 via STORAGE_PROVIDER=s3
└── (optional) Docker container: Nginx reverse proxy
```

The app is built with `output: 'standalone'` in `next.config.ts`, producing a self-contained Node.js server with no Vercel dependency.

The release pipeline publishes a Docker image to **GitHub Container Registry (GHCR)** — free for public repositories. Self-hosters pull the image directly:

```bash
docker pull ghcr.io/unipampa-lesse/qanubis:latest
```

### Demo — Vercel

Used for the official demo instance and PR previews during development. Vercel is **not** the recommended production target because of serverless function timeouts (10s default), which can be hit during PDF metadata extraction on upload.

Environment variables for the Vercel instance point to Cloudflare R2 (`STORAGE_PROVIDER=s3`) and an external SMTP (`EMAIL_PROVIDER=nodemailer`).

### Local development

`docker compose up -d` starts all required services:

| Service | Port | Purpose |
|---------|------|---------|
| PostgreSQL | 5432 | Database |
| MinIO | 9000 / 9001 | Object storage + admin UI |
| MailHog | 1025 / 8025 | SMTP catcher + email UI |

No external accounts needed. All services are local.

---

## Environment variables

| Variable | Required | Description |
|----------|----------|-------------|
| `DATABASE_URL` | ✅ | PostgreSQL connection string |
| `NEXTAUTH_SECRET` | ✅ | NextAuth signing secret |
| `NEXTAUTH_URL` | ✅ | Public base URL of the app |
| `GOOGLE_CLIENT_ID` | Auth | Google OAuth — omit to disable Google login |
| `GOOGLE_CLIENT_SECRET` | Auth | Google OAuth |
| `STORAGE_PROVIDER` | ✅ | `minio` or `s3` |
| `STORAGE_ENDPOINT` | ✅ | MinIO or R2/S3 endpoint URL |
| `STORAGE_ACCESS_KEY` | ✅ | Storage access key |
| `STORAGE_SECRET_KEY` | ✅ | Storage secret key |
| `STORAGE_BUCKET` | ✅ | Bucket name |
| `EMAIL_PROVIDER` | ✅ | `nodemailer` (default) |
| `SMTP_HOST` | Email | SMTP server host |
| `SMTP_PORT` | Email | SMTP server port |
| `SMTP_USER` | Email | SMTP username |
| `SMTP_PASS` | Email | SMTP password |
| `SMTP_FROM` | Email | Sender address (e.g. `noreply@qanubis.app`) |
