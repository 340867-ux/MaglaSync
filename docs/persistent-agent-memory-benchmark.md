# Measuring persistent agent memory fairly

This is a public technical note from the MAGLA team about evaluating **MAGLA Memory**, a separate hosted MCP-based project memory service. It is not part of the local MaglaSync extension and does not expose its private implementation or any user data.

## The problem

A new agent session can receive a convincing summary and still repeat completed work or rely on an outdated decision. A benchmark should test whether the next agent actually retrieves the right state, uses it, and preserves the required result.

## A useful comparison

Compare three arms using the same model, task, initial data and acceptance checks:

1. Ordinary conversation/history.
2. A carefully maintained manual HANDOFF, containing decisions, evidence and remaining work.
3. External memory with retrieval of the relevant state.

Keep model settings and provider pricing fixed. Separate cold and warm cache runs. Count the cost of retrieval, storage and any extra verification calls, not just the tokens in an MCP response.

Measure:

- Acceptance checks passed, including wrong-context and stale-decision failures.
- Input, output, cached-read and cached-write tokens separately.
- Number of paid model calls and memory operations.
- Total measured API cost, including retries and failed attempts.
- Wall-clock duration and repeated work.

## One observed example

In a controlled multi-step task with Astra, both runs passed the same 20 acceptance checks:

| Metric | Without memory | With memory | Change |
|---|---:|---:|---:|
| Recorded tokens | 19,615 | 5,145 | −73.8% |
| Measured model API cost | $0.08194 | $0.05169 | −36.9% |
| Acceptance checks passed | 20/20 | 20/20 | Same |

These are recorded results from **one internal test**, not a universal savings claim or an independent replication. The API figure is model API cost, not necessarily the total cost of operating a memory service. This does not measure subscription quota savings. A well-maintained manual HANDOFF is the next important baseline.

## Negative cases matter

Use synthetic tasks and explicit ground truth:

- Same project name but different unrelated records; reject the wrong match.
- A newer user correction supersedes an old decision.
- A verified result becomes stale when an input or validation rule changes.
- A previous failed action remains recorded, but a new dependency revision makes retrying appropriate.
- A fresh session receives a compact handoff but does not apply it; detect the incorrect outcome.
- An independent tenant cannot retrieve a marker belonging to another tenant.

A run with a failed acceptance check does not count as a success merely because it used fewer tokens.

## Code graphs: compare against memory, not just plain search

We also ran 32 paid model arms across eight different tasks. Each task had four arms: ordinary search, project memory, a local AST-derived code map, and memory plus that map. The model and acceptance criteria were held constant within each task; the synthetic edit and read-only SDK batches used different effort settings. The map indexed symbols, imports and calls, not compiler-resolved references.

| Batch | Memory only | Memory + code map | What the checks showed |
|---|---:|---:|---|
| Three synthetic code-edit tasks | 9,797 tokens | 8,591 tokens | More complete task coverage with the map, but the graph-based refund edit failed 16 additional signed-input regression cases. |
| Three read-only SDK contract questions; optional map tool | 17,765 tokens | 22,414 tokens | Both passed all 26 contract checks; the model chose the map in only one task. |
| Two new SDK questions with a compact preselected map | 6,428 tokens | 7,441 tokens | Both passed all 17 checks. The extra map cost tokens without improving accuracy. |

These are internal measurements on a small, deliberately varied set, not a population-wide benchmark and not a test of a particular third-party graph database. They suggest a practical rule: use a map when dependency navigation is likely to save more than its retrieval and context overhead. Preserve independent behavioral acceptance tests. A graph may tell you where a function lives; it does not, by itself, prove that all of its edge-case contracts were preserved.

For an incremental graph feature, **memory alone is the baseline to beat**, not just an agent that repeatedly reads and searches files.

## Feedback

Which baseline and failure cases would you add? The goal is a reproducible way to distinguish useful project continuity from simply sending fewer tokens.

Project information: https://mem.magla.ru/en

Official MCP Registry: [ru.magla.mem/memory (1.0.3)](https://registry.modelcontextprotocol.io/v0.1/servers?search=ru.magla.mem%2Fmemory). This record lists the hosted Streamable HTTP endpoint; the Registry does not certify individual client integrations. For connection instructions, see the [public MCP guide](https://mem.magla.ru/ru/docs/remote-mcp).
