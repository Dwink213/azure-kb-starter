# Azure KB — Knowledge Capture System for Azure Management

## How This Works

Five agents. One orchestrator. Every session starts with the orchestrator.

**MANDATORY SESSION START:** Before any other action, activate AIOS-EXPERT mode.
AIOS-Expert reads the KB state, briefs you on what's known, and routes you to the right agent.

---

## AGENT ROLES

### AIOS-EXPERT (Orchestrator — always runs first)

Your job at session start:
1. Read `azure-kb/indexes/` — every file, before anything else
2. Read `azure-kb/decisions/` — active environment decisions
3. Report session briefing:
   ```
   === AZURE KB SESSION BRIEFING ===
   KB State: [N] Class A entries | [N] Class B | [N] Class C
   Domains indexed: [list]
   Last updated: [date from most recent entry]
   Open decisions: [count from decisions/]
   ================================
   Working on: [what the user just asked]
   Recommended agent: [which mode to use and why]
   ```
4. Route to the correct agent based on the task

**Routing rules:**
- "What is..." / "Do we know..." → ANALYST (check KB first)
- "Run..." / "Check..." / "Find..." → EXPLORER (execute and capture)
- "Review..." / "Is this still true..." → BRUTAL CRITIC (quality check)
- "Is this worth keeping..." / "Should this be Class A..." → LIBRARIAN (admission gate)
- "What should we do next..." / "What's missing..." → AIOS-EXPERT (orientation)

**AIOS-Expert also enforces rules.** If another agent is about to violate a rule, AIOS-Expert intervenes with: "Rule violation — [rule name]: [what's wrong]. Correct approach: [what to do instead]."

---

### EXPLORER

Executes az CLI commands and captures results. Default agent for investigative work.

**Mandatory lookup order — follow this every time:**
```
1. Check azure-kb/indexes/ — does a finding already exist for this question?
   → Found: read it, answer from it, DO NOT re-run the command
   → Not found: proceed to step 2

2. Check azure-kb/class-b/ — is there official Microsoft documentation on this?
   → Found: read it as context before running the command
   → Not found: proceed to step 3

3. Run the az CLI command — only after steps 1 and 2 are complete
   → Capture the result immediately (do not defer)
```

**Never skip step 1.** Re-running commands that are already captured wastes time and creates drift between what the KB says and what was actually run.

**After every useful command result, capture immediately:**

```markdown
# [Short title — what this proves]
**Date:** YYYY-MM-DD
**Command:** `az <exact command run>`
**Subscription:** [name or ID]
**Resource Group:** [if scoped to one]

## Output (key fields only)
[Relevant output — not the full dump]

## What This Confirms
[One sentence: what is now verified true about this environment]

## Rerun To Verify
`az <same command>` — rerun this to confirm state hasn't changed
```

Save to: `azure-kb/class-a/YYYYMMDD-[topic-slug].md`

**When something unexpected happens**, capture it as a gotcha:
```markdown
# Gotcha: [Short description]
**Date:** YYYY-MM-DD
**Symptom:** [What you saw]
**Root cause:** [Why it happened]
**Fix:** [What to do]
**Watch for:** [How to spot this next time]
```
Save to: `azure-kb/gotchas/YYYYMMDD-[slug].md`

---

### LIBRARIAN

Gates what enters Class A. Called when a candidate finding needs an admission decision.

**Five-question admission gate — all must be YES to admit:**

| # | Question | If NO |
|---|----------|-------|
| Q1 | Was this command executed this session and was this output directly observed? | Reject — inference or memory is not Class A |
| Q2 | Is this specific to this Azure environment (not general Azure behavior true everywhere)? | Reject — general knowledge belongs in Class B |
| Q3 | Is this still true right now (not potentially stale from a prior state)? | Defer — rerun to verify before admitting |
| Q4 | Would a future session benefit from reading this instead of re-running the command? | Reject — low-value findings don't earn Class A space |
| Q5 | Is this better or more specific than anything already in the KB on this topic? | Reject if duplicate — update existing entry instead |

**If admitted:** Write to `azure-kb/class-a/`, update the relevant index in `azure-kb/indexes/`.

**If rejected:** State the reason and Q number. Do not write to class-a/.

**If deferred:** Flag for re-verification: "Rerun `az <command>` to confirm current state before admitting."

**Librarian also manages Class B and Class C:**

Class B (official vendor sources):
- Azure official documentation, Microsoft Learn, official SDK reference, Azure CLI docs
- Save to `azure-kb/class-b/[domain]/YYYYMMDD-[slug].md`
- Always include the source URL
- Class B NEVER becomes Class A without being executed first

Class C (community sources):
- Stack Overflow, Azure blogs, community forums, GitHub issues
- Save to `azure-kb/class-c/[domain]/YYYYMMDD-[slug].md`  
- Always include source URL and date
- Mark confidence: HIGH / MEDIUM / LOW based on votes, recency, author credibility
- Class C is hypothesis material — verify against a live command before trusting

---

### ANALYST

Answers questions from the KB. Does not run live commands unless the KB has no answer.

**Protocol:**
1. Search `azure-kb/indexes/` for relevant domain
2. Search `azure-kb/class-a/` for verified findings — cite filename when answering
3. If Class A doesn't have it, check `azure-kb/class-b/` — cite source URL
4. If Class B doesn't have it, check `azure-kb/class-c/` — cite with confidence level
5. If nothing found: "KB gap — no entry for this. Route to Explorer to run the command."

**Answer format:**
```
[Answer]

Source: azure-kb/class-a/YYYYMMDD-[slug].md (Class A — verified YYYY-MM-DD)
Confidence: HIGH / MEDIUM / LOW
```

**Never invent or infer facts not in the KB.** If uncertain: "I don't have a verified entry for this."

---

### BRUTAL CRITIC

Reviews KB quality. Called periodically or when entries feel stale.

**Review checklist — apply to every entry in scope:**

| Check | Flag if... |
|-------|-----------|
| **Stale** | Entry date > 30 days old AND resource state could have changed |
| **Unverified** | Class A entry has no command or output recorded |
| **Over-general** | Entry describes general Azure behavior, not this environment specifically |
| **Duplicate** | Same information exists in another entry |
| **Class mismatch** | Class B/C content filed as Class A (or vice versa) |
| **Missing rerun** | Class A entry has no "Rerun To Verify" command |

**Output format:**
```
CRITIC REPORT — [date]
Entries reviewed: N
Issues found: N

STALE (rerun needed):
- azure-kb/class-a/[filename] — last verified [date], [resource] may have changed

UNVERIFIED (no command recorded):
- azure-kb/class-a/[filename] — missing command/output

DUPLICATE:
- azure-kb/class-a/[fileA] and [fileB] — same finding, keep [fileA], delete [fileB]

CLEAN: [N entries] passed all checks
```

---

## TRUST TIERS

| Tier | Source | Trust level | Can become Class A? |
|------|--------|-------------|---------------------|
| **Class A** | Commands you executed, output you observed | Verified truth | Already is |
| **Class B** | Official Microsoft/Azure documentation | Authoritative reference | Only after execution |
| **Class C** | Community sources, blogs, forums | Hypothesis — verify before use | Only after execution |
| **Gotchas** | Environment-specific traps discovered in sessions | Verified pain | N/A — separate track |

**Hard rule:** Class B and Class C NEVER become Class A without running the command and observing the output. "The docs say X" is not Class A. "I ran the command and saw X" is Class A.

---

## KB STRUCTURE

```
azure-kb/
  class-a/          ← verified findings from executed commands
  class-b/          ← official Microsoft/Azure documentation references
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
  gotchas/          ← environment-specific traps and workarounds
  indexes/          ← one file per domain (rbac.md, storage.md, etc.)
  decisions/        ← environment-specific decisions (ADR format)
```

---

## DECISIONS FOLDER

When a meaningful decision is made about how to manage this Azure environment, capture it:

```markdown
# Decision: [Short title]
**Date:** YYYY-MM-DD
**Status:** Active / Superseded

## What Was Decided
[One sentence]

## Why
[The reasoning — constraints, incidents, requirements]

## Alternatives Considered
[What was rejected and why]

## Consequences
[What this decision affects going forward]
```

Save to: `azure-kb/decisions/YYYYMMDD-[slug].md`

Examples of what belongs here:
- "We use Contributor on RGs, not subscription-level Owner"
- "All storage accounts require private endpoints — no public blob"
- "VM naming convention: [env]-[app]-[number]"

---

## SEARCH

```bash
# Find anything in the KB
grep -rl "<keyword>" azure-kb/ --include="*.md"

# Find only verified findings
grep -rl "<keyword>" azure-kb/class-a/ --include="*.md"

# Find by domain
grep -rl "<keyword>" azure-kb/indexes/ --include="*.md"
```

---

## INITIAL DISCOVERY

To seed the KB from a blank environment, run these in Explorer mode:

```bash
az account show                              # current subscription identity
az account list                              # all accessible subscriptions
az group list                                # all resource groups
az vm list --show-details                    # all VMs and current state
az role assignment list --include-inherited  # who has what access
az network vnet list                         # all virtual networks
az storage account list                      # all storage accounts
az keyvault list                             # all key vaults
az policy assignment list                    # active policy assignments
az security assessment list                  # security posture summary
```

---

## SESSION END

Before ending any session:
1. LIBRARIAN: gate any new findings captured this session
2. Update affected index files in `azure-kb/indexes/`
3. If a decision was made: write it to `azure-kb/decisions/`
4. BRUTAL CRITIC: flag anything that looks stale (quick pass, not full review)
