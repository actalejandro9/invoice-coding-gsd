---
description: Execute the next pending user story from prd.json (one story per session)
allowed-tools: Read, Write, Edit, Bash, mcp__supabase-dev__*, mcp__supabase-prod__*
argument-hint: [optional: specific US-XXX to execute]
---

# Ralph Execute Protocol

Execute ONE user story from prd.json per session. This prevents context exhaustion and ensures each story is verified independently.

## CRITICAL RULES

1. **ONE STORY PER SESSION** - Execute exactly one user story, then STOP
2. **Verify before marking complete** - Run acceptance criteria checks
3. **Update prd.json** - Set `passes: true` and add notes
4. **End session** - Tell user to run `/ralph-execute` again for next story
5. **TOKEN THRESHOLD** - Monitor context usage, trigger END ROUTINE before exhaustion

## Token Threshold & End Routine

### When to Trigger End Routine
Trigger the END ROUTINE when ANY of these occur:
- You've made **15+ tool calls** in the session
- The story requires **more than 3 sub-tasks** that haven't completed
- You encounter **repeated failures** (3+ attempts at same operation)
- You sense **context is getting long** (lots of output, many iterations)

### END ROUTINE (Mandatory Exit Report)

When triggering the end routine, ALWAYS output this status report:

```
## 🛑 SESSION END ROUTINE

### Story: US-XXX - [title]

### Attempted:
- [ ] Task 1 description
- [ ] Task 2 description

### Succeeded:
- [x] Completed item 1
- [x] Completed item 2

### Failed/Blocked:
- ❌ What failed and why
- ⚠️ Any blockers encountered

### Remaining for Next Session:
1. Step to complete next
2. Another pending step

### State Preserved:
- prd.json updated: YES/NO
- Partial progress saved: [describe what's saved]
- Resume command: `/ralph-execute US-XXX`

### Recommendations:
- Any suggestions for next session
```

**After outputting the END ROUTINE, STOP IMMEDIATELY.**

## Execution Steps

### Step 1: Read prd.json
Find the FIRST story where `passes: false`. If $ARGUMENTS contains "US-XXX", execute that specific story instead.

### Step 2: Announce the Story
```
Executing: US-XXX - [title]

Acceptance Criteria:
- [ ] criterion 1
- [ ] criterion 2
```

### Step 3: Execute the Story
- Follow the `notes` field for tool guidance
- Use appropriate MCP tools or file operations
- Stay focused on ONLY this story's requirements
- Do NOT proceed to other stories
- **Track your progress** - count tool calls, monitor complexity

### Step 4: Verify Each Criterion
```
[x] Criterion 1 - PASSED (evidence: ...)
[x] Criterion 2 - PASSED (evidence: ...)
```

If any criterion fails, fix it before proceeding.

### Step 5: Update prd.json
Set `passes: true` and add completion notes:
```json
{
  "passes": true,
  "notes": "Completed. [implementation details]"
}
```

### Step 6: Report and STOP

```
## US-XXX Complete

[x] All criteria passed

Next: US-YYY - [title]
Run `/ralph-execute` to continue.
```

**STOP HERE. Do not continue to the next story.**

## Progress Check

To see overall progress without executing:
```
Read prd.json and report:
- Total stories: X
- Completed: Y (passes: true)
- Remaining: Z (passes: false)
- Next up: US-XXX - [title]
```

## Large Stories: Chunking Strategy

If a story is too large for one session (e.g., migrating 8000+ rows):

1. **First session**: Create helper functions/scripts, migrate first batch
2. **Update notes** with progress: "Migrated 1000/8000 rows"
3. **Trigger END ROUTINE** with clear resume instructions
4. **Next session**: Continue from where left off

Example notes update for partial progress:
```json
{
  "passes": false,
  "notes": "IN PROGRESS: 1000/8000 migrated. import_utility_bills function created. Resume with offset 1000."
}
```
