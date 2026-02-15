# CLAUDE.md

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language, and Claude AI generates functional React code with real-time visual feedback. Supports authenticated (persistent) and anonymous (in-memory) usage.

## Tech Stack

- **Framework**: Next.js 15 (App Router) with React 19
- **Language**: TypeScript (strict mode)
- **Styling**: Tailwind CSS v4
- **Database**: SQLite via Prisma ORM
- **AI**: Vercel AI SDK + Anthropic Claude API
- **Editor**: Monaco Editor (in-browser)
- **Preview**: Babel standalone JSX transformation in iframe
- **Auth**: JWT sessions with bcrypt password hashing
- **UI Components**: shadcn/ui (Radix UI primitives)

## Commands

- `npm run dev` — Start dev server (Turbopack)
- `npm run build` — Production build
- `npm run test` — Run tests (Vitest)
- `npm run setup` — Install deps + Prisma setup
- `npm run db:reset` — Reset database

## Project Structure

```
src/
├── app/                    # Next.js App Router pages & API routes
│   ├── api/chat/route.ts   # AI streaming endpoint
│   └── [projectId]/        # Dynamic project pages
├── components/
│   ├── auth/               # Auth UI (AuthDialog, SignIn/SignUpForm)
│   ├── chat/               # Chat interface (ChatInterface, MessageInput, MessageList)
│   ├── editor/             # Code editor (CodeEditor, FileTree)
│   ├── preview/            # Live preview (PreviewFrame)
│   └── ui/                 # shadcn/ui primitives
├── hooks/                  # React hooks (use-auth)
├── lib/
│   ├── file-system.ts      # Virtual file system class
│   ├── auth.ts             # JWT session management
│   ├── provider.ts         # AI model provider (Claude/Mock)
│   ├── contexts/           # React context providers (chat, file-system)
│   ├── prompts/            # AI system prompts
│   ├── tools/              # AI tool definitions (str-replace, file-manager)
│   └── transform/          # JSX transformation utilities
├── actions/                # Server actions (auth, projects)
└── generated/              # Auto-generated Prisma client
```

## Architecture

- **Virtual File System**: All file operations happen in-memory via `VirtualFileSystem` class — no disk I/O
- **AI Tool Calling**: Claude uses structured tools (`str_replace_editor`, `file_manager`) to manipulate the virtual FS
- **Context Providers**: `ChatProvider` and `FileSystemProvider` manage global state via React Context
- **Dual Mode**: Real Claude provider when API key is set; `MockLanguageModel` fallback for testing/demo
- **Server Components**: Default in App Router; `"use client"` directive for interactive components
- **Server Actions**: Used for auth and database operations

## Conventions

- **Path alias**: `@/*` maps to `./src/*`
- **Component files**: PascalCase (e.g., `ChatInterface.tsx`)
- **Utility files**: kebab-case (e.g., `file-system.ts`)
- **Tests**: Colocated in `__tests__/` directories alongside source
- **UI components**: shadcn/ui in `components/ui/`, feature components in subfolders
- **Database**: Prisma schema in `prisma/schema.prisma`, SQLite at `prisma/dev.db`
