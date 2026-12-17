---
title: Interactive Mode (TUI)
description: Launch any Olympix tool, monitor live sessions, and manage results from a single interactive terminal UI.
sidebar:
  order: 2
---

The Olympix CLI includes an interactive terminal UI that lets you launch any tool, monitor live sessions, and manage results — all from a single entry point.

---

## Launching the TUI

Run `olympix` with no arguments:

```bash
olympix
```

The TUI requires an interactive terminal (not piped output). If you need non-interactive automation, see [Agent Mode](/cli/agent-mode/).

---

## Tool Selection Menu

The main menu presents all available tools with keyboard navigation:

```
  O L Y M P I X
  Proactive Smart Contract Security
  ─────────────────────────────────

  Select a tool to launch:

  ❯ [1] BugPocer - Interactive AI-powered security analysis
    [2] Mutation Testing - Generate mutation tests to verify test suite effectiveness
    [3] Unit Testing - Generate unit tests for OlympixUnitTest contracts
    [4] BugScout - Generate BugScout tests for smart contract security
    [5] Static Analysis - Scan contracts for vulnerabilities and security issues
    [6] Invariant Verification - Prove project invariants hold with a symbolic prover
```

| Key | Action |
|-----|--------|
| `↑` / `↓` | Navigate tools |
| `Enter` | Launch selected tool |
| `1`–`6` | Quick-select by number |
| `s` | Open Settings (theme, findings visibility, telemetry) |
| `q` / `Esc` | Exit |

### Settings (`s`)

Press `s` from the main menu to open **Settings**:

- **Theme** — `dark`, `light`, or `system` (saved to `~/.opix/config.json`)
- **Show Not Exploitable findings** — show or hide unreviewed Not Exploitable BugPoCer findings in the pager (saved to `~/.opix/config.json`)
- **Usage telemetry** — opt in or out of anonymous CLI/dashboard usage telemetry (never includes your code; saved to your Olympix account). Organization admins also see **Organization usage telemetry** to apply an opt-out across all members. You can also disable telemetry locally with `OLYMPIX_TELEMETRY_DISABLED=1` or `DO_NOT_TRACK=1`.

### Live sessions

If you have active or recently completed sessions, they appear below the tool list. Select a session to reconnect directly — no need to navigate through the tool's session picker first.

Sessions auto-refresh every 15 seconds while the menu is open.

---

## Interactive Tool Commands

Each tool also has its own dedicated command that launches directly into its interactive session manager. These are the same handlers the TUI dispatches internally:

| Command | Description |
|---------|-------------|
| `olympix static-analysis` | Interactive static analysis — file selection, scan, results |
| `olympix unit-testing` | Unit test session manager — list, reconnect, or start new |
| `olympix mutation-testing` | Mutation test session manager — list, reconnect, or start new |
| `olympix bugscout` | BugScout session manager — list, reconnect, or kill (with interactive coverage-mode & chain-length pickers) |
| `olympix bug-pocer` | BugPocer session manager — see [BugPoCer docs](/cli/bugpocer/) |
| `olympix verify-invariants` | Invariant verification — see [Invariant Verification docs](/cli/invariant-verification/) |

These commands accept the same workspace and path options as their `analyze` / `generate-*` counterparts:

```bash
# Launch static analysis on a specific workspace
olympix static-analysis -w /path/to/project

# Launch unit testing on a specific workspace
olympix unit-testing -w /path/to/project
```

:::tip[When to use which]
- **`olympix`** (TUI) — best for exploratory work; pick whatever tool you need from one place.
- **`olympix <tool>`** — best when you already know which tool you want.
- **`olympix analyze`** / **`olympix generate-unit-tests`** / etc. — the original non-interactive commands, still available for scripting and CI/CD.
:::

---

## Access Tiers

Some tools require a premium plan or account enablement:

| Tool | Requirement |
|------|-------------|
| Static Analysis | Free |
| Mutation Testing | Premium |
| Unit Testing | Premium |
| BugScout | Premium (enabled per account) |
| Invariant Verification | Premium (enabled per account) |
| BugPocer | Premium (enabled per account, with scan allowance) |

If a tool isn't enabled on your account, the menu shows the requirement and prevents selection. Contact [contact@olympix.ai](mailto:contact@olympix.ai) to enable access or upgrade.

---

## Helpful Links

- **[Agent Mode](/cli/agent-mode/)** — non-interactive JSON protocol for AI agent integrations
- **[BugPoCer](/cli/bugpocer/)** — detailed BugPoCer documentation
- **[BugScout](/cli/bugscout/)** — BugScout bounded adversarial verification guide
- **[Invariant Verification](/cli/invariant-verification/)** — symbolic invariant prover guide
- **[Analysis](/cli/analysis/)** — static analysis and reporting
- **[Unit Test Generation](/cli/unit-testing/)** — unit test generation guide
- **[Mutation Test Generation](/cli/mutation-testing/)** — mutation test generation guide
