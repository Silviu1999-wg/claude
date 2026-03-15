# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup       # Initial setup: install deps, generate Prisma client, run migrations
npm run dev         # Start dev server (Turbopack) at http://localhost:3000
npm run build       # Production build
npm run lint        # ESLint
npm run test        # Vitest (jsdom environment)
npm run db:reset    # Reset SQLite database (destructive)
```

Run a single test file:
```bash
npx vitest run src/path/to/file.test.ts
```

Environment: copy `.env` and set `ANTHROPIC_API_KEY` (app works without it via mock provider).

## Architecture

**UIGen** is an AI-powered React component generator with live in-browser preview. The core loop: user chats → Claude makes tool calls to mutate a virtual file system → preview iframe re-renders.

### Layout (`src/app/`)

3-panel resizable layout (`react-resizable-panels`):
- **Left**: Chat panel (`src/components/chat/`)
- **Right**: Toggle between live Preview and Code Editor with file tree (`src/components/preview/`, `src/components/editor/`)

### State & Context (`src/lib/contexts/`)

Two top-level providers wrap the app:
- **`ChatProvider`** — wraps Vercel AI SDK's `useChat`, owns message history, streams responses from `/api/chat`
- **`FileSystemProvider`** — owns the `VirtualFileSystem` instance; components call its methods to read/write files; changes trigger preview re-renders

### AI Integration (`src/app/api/chat/`, `src/lib/tools/`, `src/lib/prompts/`)

- `/api/chat` calls `streamText()` (Vercel AI SDK) with `claude-sonnet-*` model via `src/lib/provider.ts`
- Claude is given two tools defined in `src/lib/tools/`:
  - `str_replace_editor` — view/create/edit files using str_replace semantics
  - `file_manager` — directory/file CRUD
- Tool calls arrive in the stream; `ChatProvider` intercepts them and applies changes to `FileSystemProvider`

### Virtual File System (`src/lib/file-system.ts`)

Pure in-memory tree — no disk I/O. Supports nested paths, serializes to JSON for DB persistence. Authenticated users get their VFS stored per-project in SQLite; anonymous users get nothing persisted server-side (tracked in `localStorage` via `src/lib/anon-work-tracker.ts`).

### Preview (`src/components/preview/`)

1. Finds entry point (`App.jsx` / `App.tsx` / etc.) from VFS
2. Uses **Babel standalone** to transform JSX → JS in the browser
3. Strips CSS imports before Babel transform (handled separately)
4. Builds an import map, creates blob URLs for each module
5. Renders result in a sandboxed `<iframe>` with hot reload on VFS changes

### Authentication (`src/lib/auth.ts`, `src/actions/`, `src/middleware.ts`)

JWT in httpOnly cookies (7-day expiry, signed with `jose`). Passwords hashed with bcrypt. `middleware.ts` guards `/api/projects` and `/api/filesystem`. Server actions in `src/actions/` handle sign-up/sign-in/sign-out/getUser.

### Database (`prisma/schema.prisma`)

SQLite via Prisma. Two models: **User** and **Project**. Project stores: `messages` (chat history JSON), `data` (serialized VFS JSON), FK to User with cascade delete.

### Path Aliases

`@/*` maps to `src/*` (configured in `tsconfig.json`).
