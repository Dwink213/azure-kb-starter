# Azure KB Starter

A knowledge capture system for Azure management using Claude Code. Clone this repo, open it in Claude Code, and Claude automatically starts capturing everything it learns about your Azure environment — so you never re-derive the same thing twice.

---

## Requirements

- [Claude Code](https://claude.ai/code) (CLI or desktop app)
- `az` CLI installed and logged in (`az login`)
- **Model: claude-sonnet-4-6** (or current Sonnet) — required for all three agent roles

---

## Quick Start

```bash
git clone https://github.com/<your-org>/azure-kb-starter.git my-azure-kb
cd my-azure-kb
claude  # opens Claude Code in this directory
```

Claude Code automatically loads `CLAUDE.md` on startup. First message:

```
Act as Explorer — run the initial discovery and capture everything.
```

That's it. Claude runs 8 discovery commands, captures findings to `azure-kb/class-a/`, and builds the index. Every session after that starts by reading what it already knows.

---

## How It Works

Three agent modes — tell Claude which one to use:

| Mode | Command | What it does |
|------|---------|--------------|
| **Explorer** *(default)* | `Act as Explorer` | Runs az CLI commands, captures findings |
| **Librarian** | `Act as Librarian` | Reviews + cleans up entries, removes noise |
| **Analyst** | `Act as Analyst` | Answers questions from the KB without live calls |

### Initial Discovery Commands

Explorer runs these automatically when you ask for initial discovery:

```bash
az account show              # current subscription
az account list              # all subscriptions you can see
az group list                # all resource groups
az vm list --show-details    # all VMs and their status
az role assignment list      # who has what access
az network vnet list         # all virtual networks
az storage account list      # all storage accounts
az keyvault list             # all key vaults
```

---

## What Gets Captured

```
azure-kb/
  class-a/     ← verified findings (commands you ran, output you saw)
  gotchas/     ← environment traps and workarounds
  indexes/     ← one-line summaries by domain (rbac, vms, storage, etc.)
```

**Admission gate:** Claude asks 3 questions before writing any entry:
1. Did I run this command and see this output? *(must be yes)*
2. Is this specific to this environment? *(must be yes)*
3. Would the next session benefit from reading this? *(must be yes)*

Nothing gets written that wasn't actually executed and observed.

---

## Example Sessions

**Session 1 — Seed the KB:**
> `Act as Explorer — run the initial discovery and capture everything.`

**Session 2 — Answer a question:**
> `Act as Analyst — what VMs are running in rg-production?`

Claude reads class-a/ and answers from what it already knows. No live call if the answer is there.

**Session 3 — Investigate an issue:**
> `Someone got access denied on the storage account. Act as Explorer and find out why.`

Claude checks KB first, then runs targeted commands, captures the new finding.

**Session 4 — Periodic cleanup:**
> `Act as Librarian — review what we have and flag anything stale.`

---

## Recommended Model

**Use Sonnet** (`claude-sonnet-4-6` or current equivalent).

- Haiku: too limited for accurate Azure CLI output interpretation
- Sonnet: right balance of capability and cost for all three roles
- Opus: unnecessary for this use case

Set model in Claude Code: `claude --model claude-sonnet-4-6`

Or add to your shell profile:
```bash
export ANTHROPIC_MODEL=claude-sonnet-4-6
```

---

## Customizing

- **Add domains:** Create new index files in `azure-kb/indexes/` (e.g., `aks.md`, `sql.md`)
- **Add your own gotchas:** Drop markdown files in `azure-kb/gotchas/` manually
- **Change scope:** Edit `CLAUDE.md` to focus on specific resource types or subscriptions

---

## Upgrading to Full AWACS

This starter has no enforcement — it relies on Claude following the rules behaviorally. If you want:
- Hook-enforced write gates (can't write class-a without a command log entry)
- Automated capture loops
- Brake hooks that intercept destructive commands
- Quality-gated admission with a 5-question librarian decision

...that's the full [AWACS pipeline](https://awacs.ai). This starter is intentionally minimal — the right starting point before adding enforcement.
