# Azure KB Starter

A structured knowledge capture system for Azure management using Claude Code. Clone this repo, open it in Claude Code, and Claude automatically loads a five-agent system that captures, gates, and organizes everything it learns about your Azure environment.

No special tools. No infrastructure. Plain markdown files and az CLI.

---

## Requirements

- [Claude Code](https://claude.ai/code) — CLI or desktop app
- `az` CLI installed and authenticated (`az login`)
- **Model: claude-sonnet-4-6** (or current Sonnet release)

---

## Quick Start

```bash
git clone https://github.com/<your-org>/azure-kb-starter.git my-azure-kb
cd my-azure-kb
claude
```

`CLAUDE.md` loads automatically. First message:

```
Run initial discovery and capture everything.
```

---

## How It Works

### Five Agents

| Agent | What It Does | When To Use |
|-------|-------------|-------------|
| **AIOS-Expert** | Session orchestrator — reads KB state, briefs you, routes to the right agent | **Runs automatically every session start** |
| **Explorer** | Runs az CLI commands, captures results | Investigating, auditing, gathering facts |
| **Librarian** | Gates what enters Class A via 5-question admission check | Deciding if a finding is worth keeping |
| **Analyst** | Answers questions from existing KB entries, no live calls | "What do we know about X?" |
| **Brutal Critic** | Reviews KB quality — flags stale, duplicate, or unverified entries | Periodic quality sweeps |

**Switching agents:**
```
Act as Explorer — run the RBAC audit on rg-production
Act as Librarian — gate the findings from this session
Act as Analyst — what do we know about our storage account configuration?
Act as Brutal Critic — review everything captured in the last 30 days
```

---

### Three Trust Tiers

| Tier | Source | Trust | Folder |
|------|--------|-------|--------|
| **Class A** | Commands you ran, output you observed | Verified truth — trust completely | `azure-kb/class-a/` |
| **Class B** | Official Microsoft/Azure documentation | Authoritative reference — verify before applying | `azure-kb/class-b/` |
| **Class C** | Community sources (blogs, forums, Stack Overflow) | Hypothesis — always verify before trusting | `azure-kb/class-c/` |

**Hard rule:** Class B and Class C never become Class A without execution. "The docs say X" is not Class A. "I ran the command and saw X" is Class A.

---

### The Librarian's Admission Gate

Before any finding enters Class A, the Librarian runs five questions:

1. Was this command executed this session and the output directly observed?
2. Is this specific to this Azure environment — not general Azure behavior?
3. Is this still true right now (not potentially stale)?
4. Would a future session benefit from reading this instead of re-running?
5. Is this better or more specific than anything already in the KB on this topic?

All five must be YES. Any NO means reject or defer.

---

### KB Structure

```
azure-kb/
  class-a/          ← verified findings (executed commands)
  class-b/          ← official Microsoft documentation references
    networking/
    rbac/
    storage/
    compute/
    governance/
  class-c/          ← community sources (verify before trusting)
    networking/
    rbac/
    ...
  gotchas/          ← environment-specific traps
  indexes/          ← searchable summaries by domain
  decisions/        ← environment decisions (naming conventions, access patterns, etc.)
```

---

## Example Sessions

**Session 1 — Initial discovery:**
> `Run initial discovery and capture everything.`

Explorer runs 10 discovery commands. Librarian gates each result. Indexes updated.

**Session 2 — Answering a question:**
> `Act as Analyst — what VMs are running in rg-production and who has access?`

Analyst reads class-a/. Answers from KB. Flags any gaps for Explorer.

**Session 3 — Investigating an issue:**
> `Someone got an access denied on the storage account. Find out why.`

AIOS-Expert routes to Explorer. Explorer checks KB first (mandatory lookup order), runs targeted commands, Librarian gates the findings.

**Session 4 — Quality review:**
> `Act as Brutal Critic — review what we've captured. Flag anything stale or questionable.`

Critic reviews all class-a entries, reports: stale count, unverified count, duplicates, clean count.

**Session 5 — Adding vendor docs:**
> `Find the official Microsoft documentation on Azure RBAC built-in roles and add it as Class B.`

Librarian catalogs the official docs URL and summary to class-b/rbac/. Not Class A until executed.

---

## What You Get Over Time

| After | KB State |
|-------|----------|
| 1 session | 5-15 Class A entries, initial discovery complete |
| 5 sessions | Analyst answers most questions without live calls |
| 10 sessions | Critic has swept once — stale entries pruned, KB is tight |
| Ongoing | A structured, auditable record of your Azure environment's verified state |

---

## Model Recommendation

**Use Sonnet** (`claude-sonnet-4-6` or current equivalent).

Haiku lacks the reasoning depth for accurate Azure CLI output interpretation and multi-agent routing. Opus is unnecessary for this use case. Sonnet handles all five agents well.

```bash
claude --model claude-sonnet-4-6
```

---

## Upgrading

This system is behavioral — Claude follows the rules because they're in `CLAUDE.md`, not because they're mechanically enforced. That's intentional for a starter kit.

If you want hook-enforced write gates, automated capture loops, brake hooks that intercept destructive commands, and a full audit trail — that's a more advanced pipeline. This starter gives you the discipline layer. The enforcement layer is a separate build.
