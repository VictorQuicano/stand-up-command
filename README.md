# stand-up-command

[Claude Code](https://docs.claude.com/en/docs/claude-code/overview) slash commands that draft your daily standup from your actual work, instead of from memory.

Two variants, from lightest to heaviest:

| Command | Sources | Ticket links | Posts to Slack |
|---|---|---|---|
| [`standup-ravn-labs`](standup-ravn-labs.md) | git commits | no | no — copy/paste |
| [`standup-affiliates`](standup-affiliates.md) | git commits + Claude session transcripts + Linear | yes | yes — replies in the daily-bot thread |

Pick `standup-ravn-labs` if you just want commits turned into bullets. Pick `standup-affiliates` if your team tracks work in Linear, posts standups under a daily bot's thread, and you do work that never lands as a commit.

---

## `standup-ravn-labs`

Reads your commits from yesterday and today, groups related commits into logical tasks, and produces a Slack-ready markdown message with `Yesterday / Today / Blockers / Questions` sections.

- Pulls commits from yesterday and today across all branches via `git log`.
- Groups related commits into a single bullet per task.
- Formats the output with the team's Slack emoji conventions (`:capybara:`, `:white_check_mark:`, `:hammer:`, …).
- Enters an edit loop so you can tweak the draft before copying it into Slack.

No ticket links, no issue numbers — descriptions are derived directly from commit messages.

### Install

```bash
cp standup-ravn-labs.md ~/.claude/commands/
```

Then open the copied file and replace `{{USER_NAME}}` with your name.

---

## `standup-affiliates`

A module-scoped standup for a team that tracks work in Linear. Beyond the commit log it mines your **Claude Code session transcripts**, so investigations, reviews and uncommitted edits still make it into the standup.

What it adds over the simpler command:

- **Module-scoped git log.** Only commits touching one path count, so a monorepo doesn't drown the standup in other teams' work.
- **Session mining.** Fans out one subagent per recent session transcript to summarize what you actually did, pre-filtering by file mtime so it doesn't spawn agents for sessions that can't be in the window.
- **Linear mapping.** Matches each piece of work to a `TICKET-NNN` issue by branch name, commit message or title keywords, and renders every bullet as a markdown link.
- **Ticket creation for unmapped work.** Proposes a title and a Linear project, asks first, then files it.
- **Weekend-aware window.** On Mondays the "previous working day" is Friday and the header becomes `On Friday`.
- **Posts itself.** Finds today's daily-bot prompt in the channel and replies in that thread, after you approve the draft.

### Install

```bash
cp standup-affiliates.md ~/.claude/commands/
```

Then open the copied file and fill in every `{{PLACEHOLDER}}`:

| Placeholder | What it is | Example |
|---|---|---|
| `{{USER_NAME}}` | your name, used in the prompts | `Ada Lovelace` |
| `{{TIMEZONE}}` | tz database name the dates are anchored to | `America/Lima` |
| `{{UTC_OFFSET}}` | that zone's offset, used when converting transcript timestamps | `UTC-5` |
| `{{REPO_PATH}}` | absolute path of the repo, used to scope sessions | `/Users/ada/work/monorepo` |
| `{{MODULE_PATH}}` | repo-relative path the git log is scoped to | `apps/web/src/app/billing/` |
| `{{MODULE_LABEL}}` | human name for that module | `billing` |
| `{{CLAUDE_PROJECTS_DIR}}` | where Claude Code stores session transcripts | `/Users/ada/.claude/projects` |
| `{{PROJECT_SLUG}}` | substring identifying this repo's transcript folders | `work-monorepo` |
| `{{LINEAR_TEAM_NAME}}` | Linear team name | `Billing` |
| `{{LINEAR_TEAM_ID}}` | Linear team UUID | `21f3f21c-…` |
| `{{TICKET_PREFIX}}` | Linear issue prefix | `BIL` |
| `{{SLACK_CHANNEL_NAME}}` | destination channel, for display | `#billing-eng` |
| `{{SLACK_CHANNEL_ID}}` | destination channel id | `C01234567` |
| `{{STANDUP_BOT_NAME}}` | name of the bot whose thread you reply under | `Billing DS` |

Note that `{{SLACK_CHANNEL_NAME}}` starts with `#`, which begins a comment in YAML — the `description:` line in the frontmatter is quoted for exactly this reason. Keep the quotes.

### Requirements

- The Linear MCP server, for issue lookup and creation.
- The Slack MCP server, for reading the channel and posting the reply.
- Claude Code session transcripts on disk (they are there by default).

---

## Customization

Both commands are single markdown files — edit them freely:

- **Tag teammates by Slack user ID.** The templates use `<@SLACK_USER_ID>` as a placeholder. To let Claude tag specific people, add a line under `**Rules:**`:

  ```
  - Known Slack user IDs: Alice = `<@U0123456>`, Bob = `<@U0789012>`.
  ```

- **Change the emoji set** by editing the template in the drafting step.
- **Adjust the time window** by tweaking the `git log --since=…` flags at the top.
- **Widen the scope** of `standup-affiliates` by pointing `{{MODULE_PATH}}` at the repo root.

## Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- A git repository with recent commits (the commands read `git log`).
- macOS `date` and `stat` syntax (`date -v-1d`, `stat -f`). On Linux, use `date -d "yesterday"` and `stat -c '%y %n'`.

## License

MIT
