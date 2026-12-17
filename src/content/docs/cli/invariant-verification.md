---
title: Invariant Verification
description: Formally verify project invariants with the Olympix symbolic prover pipeline.
sidebar:
  order: 7
---

Olympix Invariant Verification proves whether your protocol's critical invariants hold across reachable contract states using a symbolic prover pipeline — identifying verified properties, concrete counterexamples for violated invariants, and inconclusive obligations.

---

## Overview

Invariant Verification works from your project's validated context (`.opix/project-context.json`, which can be generated automatically or reused from a [BugPoCer](/cli/bugpocer/) scan). For each invariant, the pipeline formalizes the property, optionally runs a mutation-based vacuity filter so trivial invariants aren't reported as proven, and attempts to prove or refute it symbolically.

When invariant verification is run alongside a BugPoCer scan, its results are also included in the BugPoCer PDF report.

:::note[Access]
Invariant Verification is a premium feature enabled per account. Contact [contact@olympix.ai](mailto:contact@olympix.ai) if it is not yet enabled on your account.
:::

---

## CLI Commands

### Run Invariant Verification

From your project root:

```bash
olympix verify-invariants -w .
```

You can also launch Invariant Verification from the [interactive TUI](/cli/interactive-mode/) (`olympix` → `[6] Invariant Verification`).

**Available options:**

| Option | Description |
|--------|-------------|
| `-w, --workspace-path` | Root project directory path (default: current directory) |
| `--max-invariants <n>` | Cap on the number of invariants verified in this run, highest criticality first (default: all) |
| `--timeout-sec <sec>` | Per-obligation prover timeout in seconds |
| `--no-mutation` | Skip the mutation-based vacuity filter pass |
| `--max-mutants <n>` | Cap on mutants per contract during the vacuity filter |
| `--force-regenerate` | Force regeneration of `.opix/project-context.json` even if it already exists |
| `--agent` / `-am` | Run in [agent mode](/cli/agent-mode/#invariant-verification-agent-protocol) |

### Manage Sessions

Invariant verification runs asynchronously on Olympix servers, and results are emailed when complete. You can also list and reconnect to sessions from the CLI:

```bash
# List your invariant verification sessions
olympix list-invariant-sessions

# Reconnect to a session to inspect results
olympix connect-invariant-session -s <session-id>
```

---

## Understanding Results

Each verified session reports counts across three outcomes:

- **Verified** — the symbolic prover confirmed the invariant holds (and passed vacuity checks when enabled).
- **Violated** — the prover found a concrete counterexample that breaks the invariant.
- **Inconclusive** — the prover reached its timeout or could not decisively prove or refute the obligation.

---

## Need Help?

If you encounter any issues or have questions, reach out:

**Email:** [contact@olympix.ai](mailto:contact@olympix.ai)
