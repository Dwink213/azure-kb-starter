# Azure KB Starter — Quick Start

A five-agent knowledge capture system for Azure management. Claude Code becomes your Azure analyst — it runs `az` commands, gates what it captures, and builds a searchable KB of verified facts about your environment.

---

## Before You Start

You need:
- [Claude Code](https://claude.ai/code) installed (`npm install -g @anthropic-ai/claude-code`)
- `az` CLI installed and logged in (`az login`)
- Node.js 18+

---

## Four Steps

**1. Clone**

**Command:** `git clone https://github.com/Dwink213/azure-kb-starter.git my-azure-kb`
**What it does:** Creates your local KB folder. Starts empty by design.
**Expected output:** Cloned into `my-azure-kb/`

**2. Open**

**Command:** `cd my-azure-kb && claude`
**What it does:** Launches Claude Code and loads the 5-agent system from `CLAUDE.md`.
**Expected output:** Claude Code opens with a blank prompt — it's waiting for you.

**3. Trigger onboarding**

**Command:** type `start` and press Enter
**What it does:** Runs the SYSTEM CHECK, detects your Azure subscription, and presents the menu.
**Expected output:** Claude confirms 5 agents loaded and asks what you want to do.

**4. Choose your starting point**

Claude will present this menu:
```
1. Full discovery       — audit the entire environment (recommended first session)
2. Targeted audit       — one area: RBAC, storage, networking, VMs, or policies
3. Ask a question       — answer from existing KB data
4. Add documentation    — catalog official Microsoft docs or community sources
```

Type a number. Claude handles everything from there.

---

## What Happens Next

Claude runs `az` commands, explains what each result means and why it matters, then gates each finding before it enters the KB. After a full discovery session you'll have a searchable, verified record of your Azure environment.

**Recommended plugins** (install from `claude-plugins-official`):
- `learning-output-style`
- `explanatory-output-style`

---

## How to Use It After Setup

Every session starts the same way — just run `claude` in the repo folder. Claude reads the KB state and briefs you before doing anything.

```
# Answer a question from the KB
Act as Analyst — what VMs are running and who has access?

# Investigate something new
Act as Explorer — audit storage account configuration in rg-production

# Review what's been captured
Act as Brutal Critic — flag anything stale or unverified
```

Your KB content stays local and is never committed — each environment keeps its own findings.
