---
title: BugScout
description: Run BugScout bounded adversarial verification to uncover multi-step exploits and generate Foundry test suites.
sidebar:
  order: 6
---

**BugScout** performs bounded adversarial verification on your Solidity contracts — exploring multi-step transaction sequences across attack strategies to uncover concrete exploits and generate runnable Foundry test suites.

:::note[Access]
BugScout is a premium feature enabled per account. Contact [contact@olympix.ai](mailto:contact@olympix.ai) if it is not yet enabled on your account.
:::

---

## CLI Commands

### Interactive Session Manager

Launch BugScout's interactive session manager from your project root (or select `[4] BugScout` from `olympix`):

```bash
olympix bugscout
```

The interactive flow lets you list past sessions, reconnect to finished runs, stop running sessions, or start a new run with interactive pickers for target contracts, **coverage mode** (`path` or `branch`), and **chain length**.

### Direct Dispatch

Dispatch a BugScout run directly (useful for scripting, CI, or [agent mode](/cli/agent-mode/#bugscout-agent-protocol)):

```bash
olympix generate-bugscout-tests -w . -p src/Vault.sol
```

**Available options:**

| Option | Description |
|--------|-------------|
| `-w, --workspace-path` | Root project directory path (default: current directory; positional `[repository-directory]` also accepted) |
| `-p, --path` | Solidity file path to run BugScout on (can be specified multiple times; up to 10 contract files) |
| `-cm, --coverage-mode` | Exploration strategy: `path` *(default)* or `branch` |
| `-cl, --chain-length` | Number of sequential function calls per exploration (allowed range: `1`–`5`) |
| `--no-<attack strategy id>` | Attack strategies to ignore (can be specified multiple times) |
| `--agent` / `-am` | Run in [agent mode](/cli/agent-mode/#bugscout-agent-protocol) |

### Session Management

BugScout runs are long-lived. `generate-bugscout-tests` dispatches the run and returns a session ID, and results are emailed when complete. You can also manage runs from the CLI:

```bash
# List your BugScout sessions
olympix list-bugscout-sessions

# Reconnect to a finished session to download generated tests and generate a PDF report
olympix connect-bugscout-session -s <session-id>

# Stop a running BugScout session (permanent; results are not saved)
olympix kill-bugscout-session -s <session-id>
```

---

## Results & Downloads

Reopening a completed BugScout session (`olympix bugscout`, `olympix list-bugscout-sessions`, or `olympix connect-bugscout-session -s <session-id>`) lands on a menu:

| Option | Action |
|--------|--------|
| `[0]` | Display Results (contracts, strategies, test cases, exploit test cases) |
| `[1]` | Generate and Save PDF Report |
| `[2]` | Download Generated Test Files |
| `[3]` | Back to Sessions |

- **Download Generated Test Files (`[2]`):** Writes the generated Solidity test sources (`.t.sol` test cases and exploit cases — the same files attached to the completion email) into `bugscout_tests_<session-id>/` in your working directory.
- **PDF report (`[1]`):** Summarizes contracts analyzed, strategies run, test cases, exploit cases, and path coverage.
- **Web Dashboard:** Links in the session footer let you view sessions directly at `https://dashboard.olympix.security`.

:::note[Legacy command aliases]
BugScout was previously called fuzz testing, then Bounded Adversarial Verification (BAV). The older command names (`generate-fuzz-tests`, `generate-bav-tests`, `fuzz-testing`, `bav`, and the `*-fuzz-session*` / `*-bav-session*` commands) still work as aliases.
:::

---

## Need Help?

If you encounter any issues or have questions, reach out:

**Email:** [contact@olympix.ai](mailto:contact@olympix.ai)
