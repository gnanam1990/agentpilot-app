# AgentPilot

> An LLM-powered chat assistant for Kite Mainnet — ask about wallets, sessions, and transactions in natural language.

## Overview

AgentPilot is a Next.js web app that provides a conversational interface to Kite Mainnet (Chain ID 2366). Users chat with an LLM-powered assistant about wallet balances, agent sessions, transactions, and general Kite ecosystem questions. It is built on the Vercel AI SDK with streaming responses and a shadcn/ui interface. It is aimed at developers and users exploring the Kite ecosystem.

## Features

- Streaming chat interface backed by an LLM provider via the Vercel AI SDK.
- Quick-start prompt suggestions on the empty chat screen.
- Example prompts gallery covering common Kite tasks (`/examples`).
- Settings page placeholder for API configuration (`/settings`).
- Dark-mode-ready theming (Tailwind CSS v4 + `next-themes`).
- Kite-focused system prompt scoped to Kite Mainnet.

See [Status](#status) for which capabilities are fully wired versus scaffolded.

## Tech stack

- **Framework:** Next.js 16 (App Router), React 19
- **Language:** TypeScript
- **AI:** Vercel AI SDK (`ai`, `@ai-sdk/react`) with an LLM provider integration
- **MCP:** `@modelcontextprotocol/sdk` (client scaffolding)
- **UI:** shadcn/ui, Base UI, Tailwind CSS v4, `lucide-react`
- **Validation:** Zod
- **Package manager:** pnpm

## Getting started

### Prerequisites

- Node.js 20+
- pnpm
- An API key for the LLM provider used by the AI SDK integration

### Installation

```bash
pnpm install
```

### Configuration

Create a `.env.local` file in the project root. The AI SDK provider integration reads its API key from the environment.

| Variable            | Purpose                                                  |
| ------------------- | -------------------------------------------------------- |
| `ANTHROPIC_API_KEY` | API key for the LLM provider used by the chat endpoint.  |

Do not commit secret values. `.env*` files are git-ignored.

### Running

```bash
pnpm dev      # start the dev server (http://localhost:3000)
pnpm build    # production build
pnpm start    # serve the production build
pnpm lint     # run ESLint
```

## Usage

Key routes:

- `/` — main chat interface. Type a question or pick a suggested prompt to start a conversation.
- `/examples` — gallery of example prompts for common Kite operations.
- `/settings` — placeholder for API configuration.

The chat endpoint lives at `app/api/chat/route.ts` and streams responses from the LLM provider using the system prompt defined in `lib/system-prompt.ts`.

## Project structure

```
app/
  api/chat/route.ts   # streaming chat endpoint
  page.tsx            # main chat UI
  examples/page.tsx   # example prompts gallery
  settings/page.tsx   # settings placeholder
  layout.tsx          # root layout + header
components/
  chat/tool-call.tsx  # tool-call visualization component
  ui/                 # shadcn/ui primitives
lib/
  system-prompt.ts    # assistant system prompt
  kite-tools.ts       # Kite tool definitions (metadata)
  mcp-client.ts       # MCP client scaffolding
  utils.ts
```

## Status

Preview / work in progress.

- **Chat** is functional end to end: messages stream from the LLM provider once the provider API key is configured.
- **Tool execution is not yet wired.** The chat endpoint does not pass tools to the model. `lib/kite-tools.ts` defines tool metadata (`kpass_get_user`, `kpass_list_sessions`, `kpass_get_wallet_balance`, `kpass_health_check`) and `lib/mcp-client.ts` provides a client stub whose `callTool` returns placeholder output rather than calling a live MCP server.
- The `ToolCall` visualization component exists but is not yet rendered in the chat flow.
- The **settings** page is a placeholder; it does not persist configuration.

## License

No license specified.
