# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Initial setup (install deps, generate Prisma client, run migrations)
npm run setup

# Development server (Turbopack)
npm run dev

# Build for production
npm run build

# Lint
npm run lint

# Tests (vitest with jsdom)
npm test

# Run a single test file
npx vitest run src/lib/__tests__/file-system.test.ts

# Reset database
npm run db:reset

# After schema changes, regenerate Prisma client
npx prisma generate
npx prisma migrate dev
```

The dev server requires `NODE_OPTIONS='--require ./node-compat.cjs'` (already included in npm scripts) due to Node.js compatibility shims.

## Environment

Create a `.env` file at the project root:
- `ANTHROPIC_API_KEY` — if omitted, the app falls back to a `MockLanguageModel` that returns static component code
- `JWT_SECRET` — defaults to `"development-secret-key"` if not set

## Code Style

Use comments sparingly. Only comment complex or non-obvious code.

## Architecture

**UIGen** is a Next.js 15 (App Router) app that lets users generate React components through an AI chat interface with a live preview.

### Core Data Flow

1. User sends a message via `ChatInterface` → `ChatContext` calls `POST /api/chat`
2. `/api/chat/route.ts` runs `streamText` (Vercel AI SDK) with two tools: `str_replace_editor` and `file_manager`
3. The AI uses those tools to create/modify files in a `VirtualFileSystem` instance (server-side)
4. Tool call results stream back to the client; `ChatContext` forwards each tool call to `FileSystemContext.handleToolCall`
5. `FileSystemContext` applies changes to the client-side `VirtualFileSystem`
6. `PreviewFrame` detects the change via `refreshTrigger`, calls `createImportMap` + `createPreviewHTML`, and injects the result into a sandboxed `<iframe>` as `srcdoc`

### Virtual File System (`src/lib/file-system.ts`)

A pure in-memory FS (`VirtualFileSystem`) that lives both server-side (during a request) and client-side (as React state). Serialized as `Record<string, FileNode>` for storage in Prisma (`Project.data`) and transport over the wire.

### JSX Transform Pipeline (`src/lib/transform/jsx-transformer.ts`)

Client-side only. Babel Standalone transpiles JSX/TSX files to ES modules. An import map is built so the preview iframe can resolve:
- `react`, `react-dom` → `https://esm.sh/react@19`
- Local files → `Blob` URLs
- `@/` alias → root of virtual FS
- Unknown third-party packages → `https://esm.sh/<package>`

The preview always expects `/App.jsx` as the entry point (falls back to `/App.tsx`, `/index.jsx`, etc.).

### AI Tools

- **`str_replace_editor`** (`src/lib/tools/str-replace.ts`) — `view`, `create`, `str_replace`, `insert` commands on the virtual FS
- **`file_manager`** (`src/lib/tools/file-manager.ts`) — `rename`, `delete` commands

The generation system prompt (`src/lib/prompts/generation.tsx`) instructs the model to always create `/App.jsx` first and use Tailwind CSS (not inline styles). Local imports must use the `@/` alias.

### Auth

JWT-based, stored in an httpOnly cookie (`auth-token`). Server-only logic lives in `src/lib/auth.ts`. Middleware (`src/middleware.ts`) protects `/api/projects` and `/api/filesystem`. Anonymous users can use the app; their work is tracked in `sessionStorage` via `src/lib/anon-work-tracker.ts` and can be claimed upon sign-up.

### Database

SQLite via Prisma. Schema: `User` (email/password) and `Project` (messages stored as JSON string, VFS data stored as JSON string). Prisma client is generated into `src/generated/prisma/`.

### UI Components

- `src/components/ui/` — shadcn/ui primitives (Radix UI + Tailwind)
- `src/components/chat/` — chat panel (ChatInterface, MessageList, MessageInput, MarkdownRenderer)
- `srctml/components/editor/` — Monaco-based code editor and file tree
- `src/components/preview/` — iframe preview
- `src/components/auth/` — sign-in/sign-up dialogs

### State Management

Two React contexts (both in `src/lib/contexts/`):
- `FileSystemContext` — owns the client-side `VirtualFileSystem`, exposes CRUD + `handleToolCall`
- `ChatContext` — owns message history, streams from `/api/chat`, dispatches tool calls to `FileSystemContext`
