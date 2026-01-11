# DiscoPanel Copilot Instructions

## Project Overview

DiscoPanel is a monolithic Minecraft server manager.

- **Backend:** Go (1.24+), ConnectRPC, GORM (SQLite), Docker SDK.
- **Frontend:** SvelteKit (TypeScript), TailwindCSS, ConnectRPC Web Client.
- **Infrastructure:** Runs as a Docker container but manages _other_ containers via the Docker socket.

## Architecture & patterns

### Backend (Go)

- **Entry Point:** `cmd/discopanel/main.go` initializes dependencies (Store, DockerClient, Config) and starts the RPC server.
- **RPC Server:** `internal/rpc/server.go` wires up ConnectRPC services.
- **Services:** Located in `internal/rpc/services/`. Implement business logic. Use manual dependency injection (Store, Docker, Config).
- **Data Access:** `internal/db/` uses GORM with SQLite. Models defined in `models.go`, data access in `store.go`.
- **Docker Integration:** `internal/docker/` wraps the official Docker SDK. Critical for server management.
- **Minecraft Logic:** `internal/minecraft/` handles parsing props, versions, and modloaders.

### Frontend (SvelteKit)

- **Location:** `web/discopanel/`.
- **Communication:** Uses generated ConnectRPC clients (`lib/api/rpc-client.ts`) to talk to the backend.
- **State:** Stores in `lib/stores/` often mirror backend state.
- **Build:** Built as static site (`npm run build`) and embedded into the Go binary via `//go:embed` patterns.

## Development Workflows

### Building & Running

- **Dev Mode:** Run `make run` to start both backend (Go) and frontend (Vite) concurrently with hot-reload.
- **Full Build:** `make build` compiles the frontend and embeds it into a single Go binary.
- **Protobuf Generation:**
  - Definitions in `proto/discopanel/v1/`.
  - Run `make gen` (uses `buf`) to regenerate Go and TypeScript code.
  - **Always** run this after modifying `.proto` files.

### Testing

- Run `go test ./...` for backend tests.

## Coding Conventions

### Go (Backend)

- **Error Handling:** Return wrapped errors with context. Use `fmt.Errorf("context: %w", err)`.
- **Logging:** Use `pkg/logger`. Pass logger instances to services; do not use globals.
- **Context:** Always propagate `context.Context` through service methods and database calls.
- **Models:** DB models use GORM tags (`gorm:"..."`). RPC models are generated (`pb.Server`). Use conversion functions (e.g., `dbServerToProto`) to map between them.

### TypeScript (Frontend)

- **RPC Clients:** Use the generated clients from `gen/`. Do not manually fetch/axios unless necessary.
- **Components:** Svelte 5 syntax preferred if applicable, strict typing required.

## Critical Files

- `cmd/discopanel/main.go`: Application bootstrap.
- `internal/rpc/server.go`: RPC service registration.
- `internal/db/store.go`: Database operations.
- `proto/discopanel/v1/*.proto`: API contract.
- `web/discopanel/vite.config.ts`: Frontend proxy config.
- `Makefile`: Build and dev commands.
