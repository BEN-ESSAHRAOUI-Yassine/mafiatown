# User Prompt Guide

---

## INITIALIZATION (once)

```
Read AGENTS.md, openspec/config.yaml, ruleset.md, and workflow.md in full.
Then check the project structure and all existing files.
Confirm the following before anything else:
- Jira project key
- GitHub repository
- Project name
Then create all initial Jira tickets from the REFERENCE TABLE in workflow.md.
Output the confirmation block with real keys. Do not start any code.
```

---

## START A SPEC (from the table)

```
Work on [change-name].
```

---

## PROPOSE A NEW FEATURE

```
/opsx:propose [change-name] — [short description of the feature]
This is a new feature not in the table. Create a Jira ticket for it and follow the full cycle.
```

---

## PROPOSE A BUG FIX

```
/opsx:propose [change-name] — [short description of what is broken and where]
This is a bug fix. Create a Jira ticket for it and follow the full cycle.
```

---

## APPROVE A SPEC

```
I approve. Continue.
```

---

## NEXT SPEC

```
next
```

---

## AUTONOMOUS MODE

```
Enter autonomous mode. Complete all remaining specs from the REFERENCE TABLE in order.
Rules:
- If blocked on code or implementation → stop, report, wait for me
- If blocked on a specific test → skip that test, note it, continue
- Do not wait for my approval between specs
- When all specs are done → output the full project summary and wait for me
```

---

## PAUSE

```
Pause. Save your current state and wait for my instruction.
```

---

## RESUME AFTER PAUSE

```
Continue from where you stopped.
```

---

## RESUME AFTER RESTART

```
Read AGENTS.md, openspec/config.yaml, ruleset.md, and workflow.md.
Check tasks.md, current git branch, and Jira subtask statuses for [change-name].
Resume from the last completed task.
```

---

## UNBLOCK AFTER FAILURE

```
[your instruction on how to fix or which direction to go]
Continue when ready.
```
