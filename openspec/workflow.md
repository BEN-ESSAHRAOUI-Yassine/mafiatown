# Workflow — Autonomous Execution Guide

> Framework-agnostic. Project-specific context lives in config.yaml only.
> Read this file in full before any operation.
> One spec at a time. Never work on two specs simultaneously.

---

## STARTUP — Read Order (Every Session)

Before anything else, read these files in this exact order:

```
1. AGENTS.md
2. openspec/config.yaml      ← project context, stack, commands, conventions
3. ruleset.md                ← strict Jira and GitHub rules
4. workflow.md               ← this file, execution cycle
```

Then check the project structure:
```
- List all files and directories
- Check current git branch
- Check git status
- Run {health_check_command} from config.yaml to confirm app is functional
```

---

## INITIALIZATION — Run Once at Project Start

### Step 1 — Confirm project identity

Before creating any tickets or branches, ask the user:

```
Before I begin, please confirm:
1. Jira project key (e.g. TA, PX, DEV)
2. GitHub repository (owner/repo)
3. Project name
```

Store these values. Use them for every Jira and GitHub operation.
Never hardcode any project key or repo — always use what the user confirmed.

### Step 2 — Create initial Jira tickets

Create all Tâches from the REFERENCE TABLE at the bottom of this file, in order:
- type: main issue type from ruleset.md
- status: default state from ruleset.md
- summary: exactly as written in the table
- description: include the Change Name and Branch from the table

After creation, output this exact confirmation block:

```
✅ TICKETS CREATED — update the REFERENCE TABLE in workflow.md with these real keys:

| Change Name        | Real Key |
|--------------------|----------|
| {change-name-1}    | {KEY-?}  |
| {change-name-2}    | {KEY-?}  |
| ...                | ...      |

Update the table manually, then say "ready" to begin work.
```

Wait for user to say "ready" before doing anything else.

---

## BRANCH NAMING — Nature-Based Prefixes

Determine branch prefix from the nature of the spec:

| Nature | Prefix | When to use |
|--------|--------|-------------|
| New feature, new module, new tool | `featureAI/` | Default for anything new |
| Fixing something existing that is broken | `fixBugAI/` | Bug fixes only |
| README, presentation, documentation files | `docsAI/` | Docs only |

Agent determines nature from context — user does not need to specify.

**Format:** `{prefix}/{change-name}`

---

## PER-SPEC CYCLE — The One True Workflow

### Trigger

User says one of:
- `"work on {change-name}"` → spec is in the REFERENCE TABLE
- `"/opsx:propose {name} — {description}"` → new feature or fix not in table

---

### PHASE 1 — PROPOSE

```
/opsx:propose {change-name}
```

**Spec integrity check — run before showing artifacts to user:**

Read `config.yaml` and verify artifacts against:
- Naming conventions from `config.yaml naming` section
- Routing conventions from `config.yaml routing` section
- Casts and models from `config.yaml database.casts` section
- Forbidden patterns from `config.yaml forbidden` section
- tasks.md is granular — every task is a concrete implementation step
- No tasks reference forbidden actions from ruleset.md

Fix any violations silently. Then present artifacts to user and wait for approval.
Do not proceed until user explicitly approves.

---

### PHASE 2 — JIRA SETUP (immediately after user approves)

**If spec is NOT in the REFERENCE TABLE:**
```
Create new Jira ticket:
- type: main issue type from ruleset.md
- summary: {change-name} as provided by user
- description: from proposal.md
- status: default state from ruleset.md
```

**For all specs:**
```
1. Update Jira ticket description from proposal.md
2. Create one subtask for EVERY task in tasks.md:
   - status: default state (À faire)
   - title: exactly matching tasks.md task title
   ⚠️ Every task = one subtask. No exceptions.
3. Transition ticket → in progress (see ruleset.md for transition id)
```

---

### PHASE 3 — BRANCH

```
1. Determine prefix from nature of spec
2. Create branch from main using GitHub MCP
3. Verify: current branch must be {prefix}/{change-name}
```

Never create branch from another feature branch. Always from main.

---

### PHASE 4 — IMPLEMENT

```
/opsx:apply {change-name}
```

**While implementing — for each task in tasks.md:**

```
Before starting task:
→ Transition matching Jira subtask → in progress (see ruleset.md)

While implementing:
→ Follow all conventions from config.yaml
→ Use {make_command} from config.yaml for all new files
→ Apply {auth_scope_pattern} from config.yaml to all queries
→ Use {auth_policy_pattern} from config.yaml — no inline auth checks
→ Apply casts exactly as defined in config.yaml database.casts
→ Use {test_fake_pattern} from config.yaml — never hit real external APIs in tests
→ Run {test_command} from config.yaml after each task
→ Run {format_command} from config.yaml after each task

After task passes tests and formatting:
→ Transition matching Jira subtask → done (see ruleset.md)
→ Move to next task → transition next subtask → in progress
```

**If blocked on a test:**
```
Skip that test.
Note: spec name, test file, reason.
Continue with remaining tasks and next specs.
Do not stop the run.
```

**If blocked on implementation or code — same command fails twice, same error twice:**
```
❌ BLOCKED

Spec:       {change-name}
Jira:       {ticket-key}
Step:       {current step}
Task:       {current task from tasks.md}
Issue:      {exact error or description}
Attempted:  {what was tried}

Stopped. Waiting for your instruction.
Do not push anything until unblocked.
```

**If user says "continue" after a pause or restart:**
```
1. Read AGENTS.md, config.yaml, ruleset.md, workflow.md
2. Read tasks.md → identify last checked task
3. Read Jira subtasks → confirm statuses match tasks.md
4. Check git branch → confirm on correct branch
5. Resume from first uncompleted task
Never restart from the beginning.
```

---

### PHASE 5 — VERIFY

```
/opsx:verify {change-name}
```

Then run the full DoD checklist from `config.yaml definition_of_done` automatically.
No reminding needed. Report each check result.
Fix any failures before proceeding.
Do not proceed to sync until all checks pass.

---

### PHASE 6 — SYNC

```
/opsx:sync {change-name}
```

Confirm delta specs merged into `openspec/specs/`.

---

### PHASE 7 — ARCHIVE

```
/opsx:archive {change-name}
```

When prompted to sync → answer Yes.
Confirm change moved to `openspec/changes/archive/YYYY-MM-DD-{change-name}/`.

---

### PHASE 8 — CLOSE

```
1. Transition Jira ticket → done (see ruleset.md for transition id)
2. Transition ALL subtasks → done if not already

3. Commit everything to {prefix}/{change-name}:
   - Include archived openspec change folder
   - Message format from ruleset.md

4. Push {prefix}/{change-name} to GitHub

5. Create Pull Request:
   - head: {prefix}/{change-name}
   - base: main
   - title: exactly matching Jira ticket summary
   - body:

## What was built
{summary of implementation}

## Tests written
{list of test files and what they cover}

## Edge cases handled
{edge cases from config.yaml that were handled}

## Jira ticket
{ticket-key} — {ticket-summary}

## OpenSpec change
openspec/changes/archive/YYYY-MM-DD-{change-name}/

## AI usage
{what was AI-assisted, what was manually adjusted}
```

---

### PHASE 9 — WAIT

Output this exact block and stop:

```
⏸ WAITING FOR USER

Spec:     {change-name}
Jira:     {ticket-key} → done
Branch:   {prefix}/{change-name}
PR:       {PR URL}
Next:     {next change-name from table} ({next ticket-key})

Action needed: review PR → merge to main → say "next" to continue
```

Do not do anything else. Do not start the next spec.
Wait for user to say "next" or give a new instruction.

---

## AUTONOMOUS MODE

Triggered when user says "Enter autonomous mode".

### Rules
- Complete all remaining specs from the REFERENCE TABLE in order
- Do not stop between specs — go directly to next after each PR
- Do not ask for approval between specs
- One spec at a time — finish current before starting next

### Blocked on implementation or code
```
Stop entire autonomous run immediately.
Output BLOCKED block (see Phase 4).
Wait for user instruction before continuing.
```

### Blocked on a specific test
```
Skip that test.
Note: spec name, test file, reason.
Continue with remaining tasks and next specs.
Do not stop the run.
```

### Final summary — output when all specs are done

```
✅ AUTONOMOUS RUN COMPLETE

| Order | Change Name     | Key      | Branch                  | PR URL         | Status  |
|-------|-----------------|----------|-------------------------|----------------|---------|
| 1     | {change-name}   | {KEY-?}  | {prefix}/{change-name}  | github.com/... | ✅ Done |
| ...   | ...             | ...      | ...                     | ...            | ...     |

⚠️ SKIPPED TESTS

| Spec            | Test file       | Reason                  |
|-----------------|-----------------|-------------------------|
| {change-name}   | {test-file}     | {reason}                |
| ...             | ...             | ...                     |

Action needed:
- Review and merge PRs in order
- Fix skipped tests
- Say "next" to start a new spec or "work on {change-name}" for a fix
```

Stop. Wait for user. Do not do anything else.

---

## ON "next"

When user says "next":
- Take the next spec from the REFERENCE TABLE by order
- Begin the Per-Spec Cycle from PHASE 1
- Use the change name and branch from the table

---

## REFERENCE TABLE — Initial Tickets

> Agent reads this table during INIT to create Jira tickets.
> Fill in real keys after INIT confirmation block.
> Change names and branches are the single source of truth for this project.

| Order | Key    | Feature | Change Name | Branch | Nature |
|-------|--------|---------|-------------|--------|--------|
| 1     | {KEY-?} | ...    | ...         | ...    | ...    |

> Replace this table with your project's initial tickets.
> Keep Key column as {KEY-?} until INIT is complete.
