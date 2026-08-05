---
description: "Draft a daily standup for a module-scoped team — git-scoped to one module path, Claude-session aware, Linear-linked, posts to the daily-bot thread"
allowed-tools: Bash(date:*), Bash(git log:*), Bash(git branch:*), Bash(TZ={{TIMEZONE}} date:*), Bash(TZ={{TIMEZONE}} git log:*), Bash(find:*), Bash(TZ={{TIMEZONE}} find:*), Task, mcp__linear-server__list_issues, mcp__linear-server__get_issue, mcp__linear-server__list_projects, mcp__linear-server__save_issue, mcp__claude_ai_Slack__slack_read_channel, mcp__claude_ai_Slack__slack_read_thread, mcp__claude_ai_Slack__slack_send_message
---

## Context

All dates and ranges are anchored to {{TIMEZONE}} ({{UTC_OFFSET}}). Git work is scoped to the module: `{{MODULE_PATH}}`.

**"Previous working day" rule:** on Mondays the previous working day is **last Friday** (so the window spans Fri/Sat/Sun); on every other day it is simply yesterday. All the "yesterday" logic below is anchored to this previous working day. Use the **today's date** line to see the weekday, then pick the matching date/commit lines below — the Friday-anchored lines only when today is **Monday**, otherwise the yesterday-anchored ones.

- Today's date: !`TZ={{TIMEZONE}} date "+%Y-%m-%d (%A)"`
- Yesterday's date — use when today is NOT Monday: !`TZ={{TIMEZONE}} date -v-1d "+%Y-%m-%d (%A)"`
- Last Friday's date — use when today IS Monday: !`TZ={{TIMEZONE}} date -v-3d "+%Y-%m-%d (%A)"`
- Module commits from yesterday — use when today is NOT Monday: !`TZ={{TIMEZONE}} git log --oneline --since=yesterday.midnight --until=midnight --all -- {{MODULE_PATH}} 2>/dev/null | head -30`
- Module commits over the last 3 days (spans Fri/Sat/Sun) — use when today IS Monday: !`TZ={{TIMEZONE}} git log --oneline --since=3.days.ago --until=midnight --all -- {{MODULE_PATH}} 2>/dev/null | head -30`
- Module commits from today so far: !`TZ={{TIMEZONE}} git log --oneline --since=midnight --all -- {{MODULE_PATH}} 2>/dev/null | head -20`
- Recent Claude session files for this repo, each with its last-modified time, newest first: !`TZ={{TIMEZONE}} find {{CLAUDE_PROJECTS_DIR}} -maxdepth 2 -name '*.jsonl' -mtime -2 -path '*{{PROJECT_SLUG}}*' -exec stat -f '%Sm  %N' -t '%Y-%m-%d %H:%M' {} + 2>/dev/null | sort -r`

**Ticketing lives in Linear**, team **{{LINEAR_TEAM_NAME}}** (issue prefix `{{TICKET_PREFIX}}`, team id `{{LINEAR_TEAM_ID}}`). GitHub issues are NOT used for this standup — never call `gh issue`.

## Your task

You are helping {{USER_NAME}} draft their daily standup, then posting it to the daily-bot thread in Slack. The destination is the **{{SLACK_CHANNEL_NAME}}** channel (id `{{SLACK_CHANNEL_ID}}`); the bot that posts the daily prompt there is named **{{STANDUP_BOT_NAME}}** — that is the bot's name, not the channel's. Focus the standup on **{{MODULE_LABEL}}** work.

---

### Step 0 — Summarize Claude sessions with agents

The git log only captures work that landed as commits. Claude sessions capture work-in-progress, investigations, and edits that may not have been committed yet. Mine them with subagents.

1. Take the list of session files from the **Recent Claude session files** context above. If the list is empty, skip to Step 1.
2. **Pre-filter by mtime before spawning anything.** Each line carries the file's last-modified time. A session whose mtime is older than the start of the standup window cannot contain in-window messages, so **drop it without spawning an agent**. Only the surviving files get a subagent. (Spawning an agent per file unfiltered wastes most of them on `OUT_OF_SCOPE` returns.)
3. **Launch one subagent per surviving session file, all in a single message so they run in parallel** (use the `Explore` or `general-purpose` agent type). Give each agent this task, substituting the real file path and the dates from the context (use the **Previous working day** date from the context as `<PREV_WORKING_DAY>` — on Mondays this is last Friday):

   > Read the Claude session transcript at `<FILE_PATH>` (a JSONL file). First verify scope:
   > - Confirm the session's `cwd` field is under `{{REPO_PATH}}`.
   > - Confirm at least one message `timestamp` falls within the standup window in {{TIMEZONE}} ({{UTC_OFFSET}}): the window is `<PREV_WORKING_DAY>` 00:00 through now (on Mondays this spans Friday through today).
   >   **The `timestamp` fields are UTC** (ISO-8601 ending in `Z`). Apply the {{UTC_OFFSET}} shift before comparing against the window. Worked example for UTC-5: `2026-08-04T00:02:52Z` is `2026-08-03 19:02` locally, which is **outside** a window starting `2026-08-04 00:00` — do not count it as in-window.
   > - Confirm the work relates to the **{{MODULE_LABEL}}** module (e.g. files under `{{MODULE_PATH}}`, or `{{TICKET_PREFIX}}-*` tickets).
   >
   > If any check fails, return exactly `OUT_OF_SCOPE` and nothing else.
   >
   > Otherwise, read the user prompts (`last-prompt` / user messages) and the assistant's actions (edits, files touched, commands run) and return a tight summary:
   > - `title`: the session's `aiTitle` if present, else a 5-word summary.
   > - `work`: 1–3 bullets of concrete work done (what was built/changed/investigated), naming files or modules touched.
   > - `tickets`: any `{{TICKET_PREFIX}}-NNN` Linear issue references you found.
   > - `status`: `done`, `in-progress`, or `blocked` — your best read of where the work ended.
   > Keep it factual; do not invent work that isn't in the transcript.

4. Discard every `OUT_OF_SCOPE` result. Keep the rest as the **session summaries**, deduping sessions that clearly cover the same work as a git commit.
5. Agents can get the UTC→local shift wrong in either direction. If a summary's claimed window looks off by roughly a day, re-check that file's mtime line before trusting or dropping it.

---

### Step 1 — Map work to Linear tickets

1. Fetch the user's Linear issues in the **{{LINEAR_TEAM_NAME}}** team with `mcp__linear-server__list_issues`:
   - Open/in-progress: `assignee: "me"`, `team: "{{LINEAR_TEAM_NAME}}"` (default states are fine; note each issue's status).
   - Recently completed: same call with `updatedAt: "-P2D"` to catch issues closed in the last 2 days.
2. Read the module commits since the previous working day (and today so far), plus the **session summaries** from Step 0.
3. For each piece of work (commit or session), try to match it to a Linear issue by:
   - Looking for `{{TICKET_PREFIX}}-NNN` in the commit message, branch name, or session `tickets`.
   - Matching keywords against the fetched issue titles.
4. Build two lists:
   - **Mapped work** → commit/session + matched `{{TICKET_PREFIX}}-NNN` issue (keep its URL).
   - **Unmapped work** → work with no clear issue match.
5. When a commit and a session describe the same effort, merge them into one entry (prefer the commit's ticket link, enrich the description with session context).

---

### Step 2 — Handle unmapped work

If there is at least one unmapped item, first fetch the team's projects once with `mcp__linear-server__list_projects` (`team: "{{LINEAR_TEAM_NAME}}"`) so you can propose where each task belongs.

For each unmapped item:
- Pick the best-fit **Linear project** for the work (match the work against each project's name/summary). Never propose a task without naming its project.
- Show the user the item and say: "This has no matching ticket. I'd create: **[proposed title]** in project **[project name]** — create it in Linear? (yes / different project / skip)"
- If yes → create it with `mcp__linear-server__save_issue`: `team: "{{LINEAR_TEAM_NAME}}"`, the confirmed `project`, `title`, a short `description`, `assignee: "me"`. Add the returned `{{TICKET_PREFIX}}-NNN` + URL to the mapped list.
- If the user picks a different project → create it there instead.
- If no project fits, say so and ask the user which project to use (or whether to create it without one) before creating anything.
- If skip → include it in the draft as plain text (no link).

---

### Step 3 — Draft the standup

Build the message using this exact format (copy Slack emoji codes as-is, use `**bold**` for section headers, `•` for bullets, markdown link syntax for ALL ticket references):

```
GM team :capybara: :sparkle2:

**Yesterday** :white_check_mark:
• one-line description of what was done [TICKET-NNN](ISSUE_URL)
• Plain text entry (only if truly no ticket after Step 2)

**Today** :hammer:
• one-line description of what will be done [TICKET-NNN](ISSUE_URL)

**Blockers** :construction:
• Description of blocker, tagging person if relevant with <@SLACK_USER_ID>
• None (if no blockers)

**Questions** :question:
• Description, or None
```

**Rules:**
- **Section header for the past-work section is day-aware.** On Mondays (when the previous working day is Friday), title it `**On Friday**` instead of `**Yesterday**` — the work from Friday/Saturday/Sunday all goes under that header. On every other day, keep `**Yesterday**`. Match the header to the weekday name of the previous working day shown in the context if it is neither literally yesterday nor Friday.
- **Use `**bold**`, not `*bold*`, for the section headers.** `slack_send_message` takes standard markdown and converts it; single asterisks arrive as _italic_, which is not what the format wants.
- **Both the past-work section AND Today must use `[TICKET-NNN](URL)` markdown link format for every ticket** (Linear issue URLs). Plain text is only allowed for entries that have no ticket even after the create/skip step.
- *Past-work section* (*Yesterday* / *On Friday*): commits and `done` sessions from the previous working day window that map to a ticket go here with their link. Linear issues completed recently also go here. Never "I'm working on".
- *Today*: Linear issues currently in progress (including `in-progress` sessions) go here, also with their link.
- A ticket can appear in both sections if work started on the previous working day and continues today.
- Use the session summaries to enrich descriptions and to surface work that never hit git — but keep each bullet tight (ticket link + one short phrase).
- A `blocked` session is a strong signal for the *Blockers* section — surface it.
- If a section has nothing, write `• None`.
- **Do not add a signature line.** Slack appends `*Sent using* <@Claude>` on its own. Mention this when showing the draft so the user isn't surprised that the posted message has one extra line.

---

### Step 4 — Show the draft and enter edit loop

1. Show the full draft in a markdown code block so the user can read it clearly.
2. Ask: **"Does this look good, or do you want to adjust anything?"**
3. If the user requests changes → apply them and show the updated draft again.
4. Repeat until the user confirms it's ready.
5. **A clear go-ahead here ("send it", "post it", "yes, send") is approval to post.** Treat it as covering Step 5's confirmation too and go straight to posting — do not ask a second time for the same message. Only re-confirm if the message changed after the approval, or if the approval was ambiguous about posting (e.g. "looks good" with no send instruction).

---

### Step 5 — Post to the daily-bot thread in Slack

Only run this after the user has approved the draft (Step 4).

1. **Channel:** the destination is **{{SLACK_CHANNEL_NAME}}**, id `{{SLACK_CHANNEL_ID}}`. No search needed.
2. **Find today's daily-bot thread:** use `slack_read_channel` on `{{SLACK_CHANNEL_ID}}` (recent messages). Identify the most recent message **posted today by the {{STANDUP_BOT_NAME}} bot** — typically the bot posting the standup prompt (e.g. "What did you do yesterday?"). Note its `ts`.
   - If you can't confidently identify the bot's message for today, show the top candidate messages and ask which one to reply to (or for the thread link). Do **not** guess.
3. **Confirm the destination unless Step 4 already covered it:** show the channel and the bot message you'll reply under, and ask **"Post this as a thread reply to the daily bot? (yes / no)"**. Skip this question when Step 4's approval was an explicit send instruction.
4. On approval: call `slack_send_message` with `channel_id` `{{SLACK_CHANNEL_ID}}`, the final message, and `thread_ts` set to the bot message's `ts`. Then return the message link.
5. **If the send times out or errors, do NOT resend blindly.** The message frequently posts successfully and only the response times out; a blind retry double-posts in the thread. Instead call `slack_read_thread` on `{{SLACK_CHANNEL_ID}}` with the bot message's `ts` and look for the user's reply:
   - Reply present → it worked. Report success and note that the timeout was on the response, not the send.
   - Reply absent → retry the send once, then verify the same way again.
6. On **no**: stop and show the final message as a plain code block so the user can paste it themselves, and say:
   > "Ready to paste into the standup thread. :white_check_mark:"
