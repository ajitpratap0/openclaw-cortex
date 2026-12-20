# OpenClaw Cortex Agent Instructions

These instructions extend the user's global policy. Read `docs/agent-guidance.md` for recall/capture flows, data model, scoring, and external-service details.

## Scope and runtime boundary

OpenClaw Cortex is a Go hybrid semantic-memory service backed by Memgraph vector/graph storage. The source repository is preserved, but the user's local OpenClaw runtime and integrations were intentionally removed.

- Do not reinstall or start OpenClaw runtime components, gateways, hooks, or integrations.
- Do not install or route work to local generation models without an explicit request.
- Ollama is documented here as the existing embedding interface. Do not install, start, or replace it unless the task explicitly requires that service work.
- Ask before starting/restarting Memgraph, Ollama, an LLM gateway, MCP services, or Docker Compose.
- Never run `openclaw-cortex reset --yes` without explicit approval; it irreversibly wipes memories.

## Commands

```bash
task build
task test
task test:short
task test:cover
task lint
task fmt
```

Equivalent focused commands:

```bash
go build -o bin/openclaw-cortex ./cmd/openclaw-cortex
go test -v -race -count=1 ./...
go test -short -count=1 ./...
go test -v -run TestName ./internal/recall/
go test -coverprofile=coverage.out -coverpkg=./... ./...
```

Inspect `Taskfile.yml` and current package layout before adding commands. Go race tests are mandatory before completion.

## Architecture

- `cmd/`: command wiring and all concrete external-service assembly.
- `internal/recall/`: multi-factor scoring and reciprocal-rank graph/vector merge.
- `internal/memgraph/`: graph/vector persistence and temporal history.
- `internal/embedder/`: embedding interface and Ollama HTTP implementation.
- `internal/capture/`: LLM extraction, entity extraction, and contradiction detection.
- `internal/classifier/`: heuristic memory classification.
- `internal/lifecycle/`: TTL expiry and session decay.
- `internal/llm/`: direct Anthropic and OpenAI-compatible gateway clients.
- `internal/models/`: memory, scope, conflict, and temporal data model.
- `pkg/tokenizer/`: output formatting to a token budget.

Only `cmd/` wires external services. Internal packages accept interfaces; preserve this boundary for testability.

## Required conventions

- Wrap internal errors as `fmt.Errorf("context: %w", err)`.
- Any function that touches Memgraph, embeddings, or LLMs accepts `context.Context` first and propagates cancellation.
- Preserve XML escaping of user/assistant content before LLM prompt interpolation.
- Temporal `valid_from` values must be UTC RFC3339 (`time.UTC().Format(time.RFC3339)`); lexical Cypher comparisons rely on that exact normalization.
- Keep plugin and binary versions synchronized when a release changes either surface.
- Maintain interface mocks rather than reaching external services from unit tests.

## Testing

- The repository's black-box tests live in top-level `tests/`; follow the established package structure.
- Use `MockGraphClient` (`internal/graph/mock_client.go`, implements `graph.Client`) for unit tests that must avoid live Memgraph.
- Add tests for recall scoring, invalidation/history, contradiction groups, time-based queries, prompt escaping, and context cancellation when those areas change.
- Full race testing is required. Report separately when external-service integration checks are unavailable.

## Branch and PR workflow

- `main` is protected; all changes go through a PR.
- Branches use `feat/<topic>`, `fix/<topic>`, `refactor/<topic>`, or `test/<topic>`.
- Required pre-PR checks are the race-enabled Go suite and clean golangci-lint.
- Preserve linear history; do not force-push protected branches or bypass hooks.
- Ask before any push to `main` or secrets/config changes.

## External service configuration

- Memgraph is the graph/vector store; the embedding service and LLM provider are external interfaces.
- Authentication may use a direct Anthropic environment variable or a configured gateway token. Never read, print, migrate, or create credentials without explicit scope.
- Configuration lives under `~/.openclaw-cortex/` with `OPENCLAW_CORTEX_` environment overrides. Treat that location as user state, not repository content.
- A documented endpoint does not imply the service is installed or should be started.
