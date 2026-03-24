# OpenClaw Project Context

OpenClaw is an extensible, multi-channel AI gateway and personal assistant designed to run "real tasks on a real computer." It provides a unified control plane (the Gateway) for managing AI agents across various messaging platforms and local environments.

## Project Overview

- **Purpose:** A personal AI assistant that respects privacy, security, and user-defined rules, supporting a wide range of messaging channels and local execution.
- **Architecture:**
  - **Gateway:** A central Node.js server (WebSocket/RPC) that acts as the control plane.
  - **Extensions:** Modular integrations for chat channels (WhatsApp, Telegram, Slack, Discord, etc.) and core features.
  - **Agents:** Isolated execution environments for AI tasks.
  - **UIs:** A CLI-first experience with a terminal UI (TUI) and a web-based Control UI (built with Lit).
  - **Companion Apps:** Native apps for macOS, iOS, and Android (located in `apps/`).
- **Core Technologies:** Node.js (>= 22.12.0), TypeScript, pnpm, Express, WebSockets, Vitest, Lit (UI), and various messaging SDKs.

## Building and Running

The project uses `pnpm` as the primary package manager and a set of custom scripts for various tasks.

### Key Commands

- **Setup:** `openclaw onboard` or `openclaw setup` for initial configuration.
- **Installation:** `pnpm install`
- **Building:** `pnpm build` (Builds both the Gateway and the Control UI).
- **Development:**
  - `pnpm gateway:watch`: Start the gateway with auto-reload.
  - `pnpm ui:dev`: Start the web UI development server.
  - `pnpm tui:dev`: Start the terminal UI in development mode.
- **Running:** `openclaw gateway run` (Start the gateway in the foreground).
- **Maintenance:** `openclaw doctor` (Health checks and troubleshooting).

## Testing

OpenClaw has a comprehensive test suite using Vitest, split into different configurations:

- **Unit Tests:** `pnpm test` or `pnpm test:fast`
- **Channel Tests:** `pnpm test:channels`
- **E2E Tests:** `pnpm test:e2e`
- **Live Tests:** `pnpm test:live` (Requires active credentials/connectivity).
- **Extension Tests:** `pnpm test:extensions`

## Development Conventions

- **Code Style:** Uses `oxlint` for linting and `oxfmt` for formatting. Run `pnpm lint` and `pnpm format` before submitting changes.
- **UI Development:** The web UI (`ui/`) uses **Lit** with **legacy decorators**. Use `@state()` and `@property()` instead of standard decorators.
- **Modularity:** Keep the core engine lean. New features or channel integrations should be added as **extensions** in the `extensions/` directory or as **skills** (distributed via ClawHub).
- **Security:** Prioritize secure defaults and explicit user control over high-power workflows.
- **PR Guidelines:**
  - One topic per PR.
  - Mark AI-assisted PRs clearly.
  - Resolve or address all bot review conversations before requesting human review.
  - Run `pnpm build && pnpm check && pnpm test` to verify changes.

## Key Directories

- `src/`: Core gateway and CLI source code.
- `extensions/`: Channel integrations and modular features.
- `ui/`: Web-based Control UI source.
- `apps/`: Native companion application source code.
- `docs/`: Project documentation.
- `scripts/`: Build and maintenance utilities.
