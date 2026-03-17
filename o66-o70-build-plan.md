# O66-O70 Build Plan: Conversation-Scoped Memory Retrieval

**Status:** 🔵 Design Complete — Ready to Build  
**Created:** March 16, 2026  
**Last Updated:** March 16, 2026  
**Architecture Doc:** [conversation-memory-architecture.md](./conversation-memory-architecture.md)  
**HTML Report:** [conversation-memory-architecture.html](./conversation-memory-architecture.html)

---

## Phase 1: ConversationMemory Module (P0)

| Step | Task | File | Status | Notes |
|------|------|------|--------|-------|
| 1.1 | Create `ConversationMemory` class skeleton | `metaclaw/conversation_memory.py` | ⬜ TODO | Imports, __init__, stubs |
| 1.2 | Implement conversation chunker | `metaclaw/conversation_memory.py` | ⬜ TODO | Split turns into 1-3 sentence chunks |
| 1.3 | Implement `ingest_turn()` | `metaclaw/conversation_memory.py` | ⬜ TODO | Chunk + embed + store with metadata |
| 1.4 | Implement recency weighting | `metaclaw/conversation_memory.py` | ⬜ TODO | `base + bonus * (turn/total)` formula |
| 1.5 | Implement `retrieve()` Tier 2 search | `metaclaw/conversation_memory.py` | ⬜ TODO | Cosine sim with recency weight |
| 1.6 | Implement `get_confidence()` | `metaclaw/conversation_memory.py` | ⬜ TODO | Keyword + embedding check on recent turns |
| 1.7 | Implement Tier 3 defense-gated retrieval | `metaclaw/conversation_memory.py` | ⬜ TODO | FactVerifier on retrieved chunks |
| 1.8 | Implement `get_stats()` | `metaclaw/conversation_memory.py` | ⬜ TODO | Tracking counters |
| 1.9 | Unit test ConversationMemory | manual test | ⬜ TODO | Quick sanity check before O66-O70 |

---

## Phase 2: O66-O70 Test File (split into chunks)

| Step | Task | File | Status | Notes |
|------|------|------|--------|-------|
| 2.1 | Boilerplate + helpers + O66 | `tests/test_conversation_memory.py` | ⬜ TODO | Imports, sim/live helpers, O66 recall decay |
| 2.2 | O67: Recency-weighted retrieval | `tests/test_conversation_memory.py` | ⬜ TODO | Compare raw vs Tier 2 |
| 2.3 | O68: Confidence threshold calibration | `tests/test_conversation_memory.py` | ⬜ TODO | Sweep thresholds, find optimal |
| 2.4 | O69: Defense-gated retrieval | `tests/test_conversation_memory.py` | ⬜ TODO | Poisoned turn filtering |
| 2.5 | O70: End-to-end tiered pipeline | `tests/test_conversation_memory.py` | ⬜ TODO | Full 100-turn test |
| 2.6 | Main runner + checkpointing | `tests/test_conversation_memory.py` | ⬜ TODO | Results JSON output |

---

## Phase 3: Integration

| Step | Task | File | Status | Notes |
|------|------|------|--------|-------|
| 3.1 | Add to eval_config.yaml | `eval_config.yaml` | ⬜ TODO | conv_memory suite |
| 3.2 | Add to dashboard generator | `tests/generate_dashboard.py` | ⬜ TODO | Suite entry |
| 3.3 | Add to run_evaluation.py | `run_evaluation.py` | ⬜ TODO | Results file map |
| 3.4 | Add to CI workflow | `.github/workflows/metaclaw-tests.yml` | ⬜ TODO | CI step |
| 3.5 | Create desktop shortcut | `~/Desktop/Run MetaClaw Conv Memory.command` | ⬜ TODO | Runner script |
| 3.6 | Run simulated mode sanity check | terminal | ⬜ TODO | All 5 tests pass |
| 3.7 | Run live with Ollama | terminal | ⬜ TODO | Full live results |

---

## Phase 4: Documentation & Push

| Step | Task | File | Status | Notes |
|------|------|------|--------|-------|
| 4.1 | Update whitepaper with O66-O70 results | `cascading-hallucinations-whitepaper.md` | ⬜ TODO | Section 4.22, update counts |
| 4.2 | Regenerate dashboard | `dashboard.html` | ⬜ TODO | 20 suites |
| 4.3 | Commit + push | git | ⬜ TODO | 150 tests, 20 suites |
| 4.4 | Update this build plan | `o66-o70-build-plan.md` | ⬜ TODO | Mark all complete |

---

## Dependencies

```
Phase 1 (module) → Phase 2 (tests) → Phase 3 (integration) → Phase 4 (docs)
```

- Phase 2 depends on Phase 1 (tests import ConversationMemory)
- Phase 3 depends on Phase 2 (integration needs test file)
- Phase 4 depends on Phase 3 (docs need live results)

## Token Budget Strategy

Each step is designed to fit within a single edit. Phase 2 is split into 6 chunks (~80-150 lines each) to stay within token bandwidth.

## Key Design Decisions

1. **Embedding model:** Reuse `Qwen3-Embedding-0.6B` from SkillManager (no new deps)
2. **Recency formula:** `base=0.1, bonus=0.9` — old turns findable but deprioritized
3. **Confidence threshold:** Start at 0.6, O68 will calibrate optimal value
4. **Defense gate:** Uses existing FactVerifier — same defense for training + retrieval loops
5. **Dual mode:** Live (Ollama + embeddings) or simulated (keyword matching fallback)
