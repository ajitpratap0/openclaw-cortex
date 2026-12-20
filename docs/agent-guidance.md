# OpenClaw Cortex Agent Reference

Use this reference for architecture and data semantics. Runtime, approval, and verification rules are in `../AGENTS.md`.

## Recall flow

```text
cmd recall
  -> recall.Recaller
  -> memgraph.Client entity-seeded graph walks
  -> embedder.Embedder
  -> memgraph.Client vector search
  -> recall.RRFMerge
  -> tokenizer.FormatMemoriesWithBudget
```

Final recall scoring uses nine weighted factors:

```text
0.45 similarity + 0.08 recency + 0.05 frequency + 0.10 type boost
+ 0.08 scope boost + 0.07 confidence + 0.07 reinforcement
+ 0.05 tag affinity + 0.05 graph proximity
```

Superseded memories receive a 0.3 multiplier and active conflicts a 0.8 multiplier. Type multipliers are rule 1.5, procedure 1.3, fact 1.0, episode 0.8, preference 0.7. Legacy confidence below 0.01 is treated as unknown and substituted with 0.7. Recency uses a seven-day exponential half-life.

## Store, capture, and lifecycle

`store` embeds and upserts a direct memory without LLM extraction. It supports memory type, scope, tags, confidence, TTL, and supersession metadata.

Capture performs LLM memory/entity extraction, contradiction detection, relationship triple extraction, episode provenance creation, heuristic classification, deduplication, temporal upsert, and entity/fact linking.

Lifecycle consolidation expires TTL memories and applies session decay. Changes to these paths need deterministic time tests and explicit invalidation/history coverage.

## LLM boundary

All completions use the `llm.LLMClient` interface:

```go
type LLMClient interface {
    Complete(ctx context.Context, model, systemPrompt, userMessage string, maxTokens int) (string, error)
}
```

Concrete implementations support direct Anthropic calls and an OpenAI-compatible gateway. The factory chooses from config. Keep provider details in `cmd/` wiring and preserve prompt escaping at the capture boundary.

The gateway integration is architectural documentation only; it does not authorize restoring the removed OpenClaw runtime.

## Memgraph interface and temporal model

The Memgraph client includes vector search, graph traversal, upsert, invalidation, history, temporal migration, episode creation, and provenance lookup. Tests should use the existing mock client.

Central memory fields include type, scope, confidence, last access, access count, project, validity interval, conflict group/status, and episode IDs. Search filters can include invalidated memories and point-in-time `AsOf` queries.

Memgraph stores `valid_from` as a string. Always serialize UTC RFC3339 with a trailing `Z`; non-UTC offsets and date-only values break lexicographic time filtering silently.

## External services

| Service | Documented local default | Role |
|---|---|---|
| Memgraph | `bolt://localhost:7687` | graph and vector persistence |
| Ollama embedding endpoint | `http://localhost:11434` | 768-dimensional embeddings |
| Anthropic or compatible gateway | configured | memory/entity/fact extraction |

These are defaults, not permission to install or start a service. Verify configuration and ask before service lifecycle operations.

## Configuration and versions

User config is loaded from `~/.openclaw-cortex/config.yaml` with `OPENCLAW_CORTEX_` overrides. Authentication uses environment/config references; never copy secret values into repository files.

`extensions/openclaw-plugin/index.ts` and `cmd/openclaw-cortex/main.go` expose plugin and binary versions. Keep them synchronized for versioned releases and test mismatch warnings.

## Verification focus

- Recall: vector/graph RRF order, penalties, boosts, and token-budget trimming.
- Capture: escaped prompt content, schema parsing, deduplication, conflicts, temporal invalidation, and episode provenance.
- External calls: context cancellation, timeouts, error wrapping, and no secret leakage.
- Data: point-in-time filters and UTC RFC3339 round trips.
- Release: race tests, linter, and plugin/binary version parity.
