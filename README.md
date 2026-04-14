# Azure KB Starter

A structured knowledge capture system for Azure management using Claude Code. Clone this repo, open it in Claude Code, and Claude automatically loads a five-agent system that captures, gates, and organizes everything it learns about your Azure environment.

No special tools. No infrastructure. Plain markdown files and az CLI.

---

## Quick Start

Three commands. Claude does the rest.

**Step 1 — Install Claude Code** (skip if you have it)

**Command:** `npm install -g @anthropic-ai/claude-code`
**What it does:** Installs Claude Code globally. Requires Node.js 18+.
**Expected output:** `added N packages` with no errors.

**Step 2 — Clone and open**

**Command:** `git clone https://github.com/Dwink213/azure-kb-starter.git my-azure-kb && cd my-azure-kb && claude`
**What it does:** Clones the repo and launches Claude Code. Claude will automatically detect the empty KB and start the onboarding flow.
**Expected output:** Claude runs the system check, detects your Azure subscription, and presents a 4-option menu.

**Step 3 — Choose your starting point**

Claude will ask:
```
1. Full discovery — audit the entire environment
2. Targeted investigation — one area (RBAC, storage, networking, VMs)
3. Ask a question — if you already have KB data
4. Add documentation — catalog official or community sources
```

Type a number. Claude handles everything from there.

---

**That's it.** No configuration files, no API keys, no setup scripts. The system is behavioral — it lives in `CLAUDE.md`.

---

## Recommended Plugins

Install from `claude-plugins-official` for richer output:
- `learning-output-style` — structured, educational responses
- `explanatory-output-style` — agents explain their reasoning as they work

---

## Requirements

- [Claude Code](https://claude.ai/code) — CLI or desktop app
- `az` CLI installed and authenticated (`az login`)
- **Model: claude-sonnet-4-6** (or current Sonnet release)

---

## Full Getting Started (manual flow)

### Step 1 — Install Claude Code

```bash
npm install -g @anthropic-ai/claude-code
```

Requires Node.js 18+. Get it at [nodejs.org](https://nodejs.org).

### Step 2 — Clone and open

```bash
git clone https://github.com/Dwink213/azure-kb-starter.git my-azure-kb
cd my-azure-kb
claude --model claude-sonnet-4-6
```

### Step 3 — Verify the system loaded

Paste this as your first message:

```
You are now operating as AIOS-Expert. Confirm the following:
1. CLAUDE.md is loaded and you can see all five agent roles
2. The azure-kb/ folder structure exists with class-a, class-b, class-c, gotchas, indexes, and decisions folders
3. You know the mandatory lookup order (indexes → class-b → live command)
4. You know the Librarian's 5-question admission gate
Report each item as PASS or FAIL with one sentence of detail.
```

**Expected output:**
```
PASS — CLAUDE.md loaded. Five agents visible: AIOS-Expert, Explorer, Librarian, Analyst, Brutal Critic.
PASS — azure-kb/ structure confirmed: class-a, class-b, class-c, gotchas, indexes, decisions present.
PASS — Mandatory lookup order: indexes → class-b → live command before any az CLI call.
PASS — Librarian gate: 5 questions, all must be YES for Class A admission.
```

If any item is FAIL, stop and fix it before continuing.

### Step 4 — Verify az CLI is authenticated

```
Act as Explorer. Run: az account show
Capture the result and confirm which subscription we are in.
```

**Expected output:** Claude runs `az account show`, captures the subscription name and ID to `azure-kb/class-a/`, and reports which environment you're working in.

If `az account show` fails, run `az login` in your terminal first.

### Step 5 — Run initial discovery

```
Act as Explorer. Run the full initial discovery sequence and capture everything.
After each command, act as Librarian and gate the result before moving to the next command.
Update the indexes when done.
```

This runs 10 commands, gates each result, and builds your first KB index. Takes 5-10 minutes.

### Step 6 — Verify the KB is populated

```
Act as AIOS-Expert. Give me the session briefing.
```

**Expected output:**
```
=== AZURE KB SESSION BRIEFING ===
KB State: [N] Class A entries | 0 Class B | 0 Class C
Domains indexed: [list of domains with entries]
Last updated: [today's date]
Open decisions: 0
================================
```

If Class A count is 0, initial discovery didn't capture correctly — rerun Step 5.

### Step 7 — Test the Analyst

```
Act as Analyst — what subscription are we in and what resource groups exist?
```

**Expected output:** Claude answers from the KB without running any live commands. It cites the specific class-a filenames it read. If it says "KB gap — no entry for this", initial discovery didn't complete — rerun Step 5.

---

**Setup is complete when:**
- [ ] System load verification passes all 4 checks
- [ ] `az account show` captured to class-a/
- [ ] Initial discovery ran and indexes are populated
- [ ] AIOS-Expert briefing shows Class A entries > 0
- [ ] Analyst answers subscription/RG question from KB without live calls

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
    storage/
    compute/
    governance/
  gotchas/          ← environment-specific traps
  indexes/          ← searchable summaries by domain
  decisions/        ← environment decisions (naming conventions, access patterns, etc.)
```

---

## Session Prompts

Copy-paste these to activate each agent:

**Start every session:**
```
Act as AIOS-Expert and give me the session briefing.
```

**Run discovery on a specific area:**
```
Act as Explorer. Audit [RBAC / storage / networking / VMs] in [resource group name] and capture all findings.
After each command, act as Librarian and gate the result.
```

**Answer a question from the KB:**
```
Act as Analyst — [your question here]
```

**Add official documentation:**
```
Act as Librarian. Add the official Microsoft documentation on [topic] as Class B.
Source: [paste the URL]
```

**Add a community reference:**
```
Act as Librarian. Add this community source as Class C with confidence [HIGH/MEDIUM/LOW].
Source: [paste the URL]
Summary: [one sentence]
```

**Run a quality sweep:**
```
Act as Brutal Critic. Review all Class A entries. Flag anything stale (>30 days), unverified, duplicate, or misclassified.
```

**Capture an environment decision:**
```
Record this decision in azure-kb/decisions/:
Decision: [what was decided]
Why: [the reason]
Alternatives considered: [what was rejected]
```

**End of session:**
```
Act as Librarian — gate any ungated findings from this session.
Then act as AIOS-Expert — update the indexes and confirm the KB state.
```

---

## Example Sessions

**Session 1 — Initial setup:**
> Follow the Getting Started steps above through Step 7.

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
