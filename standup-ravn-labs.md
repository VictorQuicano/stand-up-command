---
description: Draft daily standup for Ravn Labs — git-first, no ticket links, Slack-ready markdown
allowed-tools: Bash(date:*), Bash(git log:*), Bash(git branch:*)
---

## Context

- Today's date: !`date "+%Y-%m-%d"`
- Yesterday's date: !`date -v-1d "+%Y-%m-%d"`
- Git commits from yesterday: !`git log --oneline --since=yesterday.midnight --until=today.midnight --all 2>/dev/null | head -30`
- Git commits from today so far: !`git log --oneline --since=today.midnight --all 2>/dev/null | head -20`
- Current branch: !`git branch --show-current`

## Your task

You are helping {{USER_NAME}} draft their daily standup for the Ravn Labs Slack channel.

---

### Step 1 — Read the commits

Read the git commits from yesterday (and today so far if any). Group related commits into logical tasks — multiple commits for the same feature should become a single bullet, not several.

---

### Step 2 — Draft the standup

Build the message using this exact format (copy Slack emoji codes as-is, use `*bold*` for section headers, `•` for bullets):

```
GM team :capybara: :sparkle2:

*Yesterday* :white_check_mark:
• Short but clear description of what was completed — one extra detail if helpful

*Today* :hammer:
• Short but clear description of what will be done

*Blockers* :construction:
• Description of blocker, tagging person if relevant with <@SLACK_USER_ID>
• None (if no blockers)

*Questions* :question:
• Description, or None
```

**Rules:**
- No ticket links or issue numbers — describe the work directly.
- *Yesterday*: only finished work from commits. Never "I'm working on".
- Descriptions can be slightly more explicit than a ticket title — one short clause of context is fine (e.g. "fixed date picker crash on Safari" not just "fixed date picker").
- Don't over-explain — one line per bullet, max.
- *Today*: infer from open work visible in recent branches or commits in progress. If unclear, leave a `[?]` placeholder and ask the user.
- If a section has nothing, write `• None`.

---

### Step 3 — Show the draft and enter edit loop

1. Show the full draft in a markdown code block.
2. Ask: **"Does this look good, or do you want to adjust anything?"**
3. If the user requests changes → apply them and show the updated draft.
4. Repeat until the user confirms it's ready.
5. When confirmed, show the **final version as a plain code block** (ready to copy-paste into Slack) and say:

> "Ready to paste into the standup thread. :white_check_mark:"
