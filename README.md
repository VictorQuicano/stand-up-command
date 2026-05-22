# standup-ravn-labs

A [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) slash command that drafts a daily standup message for the Ravn Labs Slack channel, using your recent git commits as the source of truth.

It reads your commits from yesterday and today, groups related commits into logical tasks, and produces a Slack-ready markdown message with `Yesterday / Today / Blockers / Questions` sections.

## What it does

- Pulls commits from yesterday and today across all branches via `git log`.
- Groups related commits into a single bullet per task.
- Formats the output with the team's Slack emoji conventions (`:capybara:`, `:white_check_mark:`, `:hammer:`, …).
- Enters an edit loop so you can tweak the draft before copying it into Slack.

No ticket links, no issue numbers — descriptions are derived directly from commit messages.

## Installation

1. Clone or download this repo.
2. Copy `standup-ravn-labs.md` into your Claude Code commands directory:

   ```bash
   cp standup-ravn-labs.md ~/.claude/commands/
   ```

   (Create `~/.claude/commands/` if it doesn't exist.)

3. Open the copied file and replace `{{USER_NAME}}` with your name.

4. Restart Claude Code (or open a new session) and the `/standup-ravn-labs` command should be available.

## Usage

From any git repository:

```
/standup-ravn-labs
```

Claude will read your recent commits, draft the standup, show it to you, and ask if you want to adjust anything. When you confirm, it returns a final code block ready to paste into Slack.

## Customization

The command is a single markdown file — edit it freely:

- **Tag teammates by Slack user ID.** The template uses `<@SLACK_USER_ID>` as a placeholder. If you want Claude to know specific teammates, add a line like:

  ```
  - Known Slack user IDs: Alice = `<@U0123456>`, Bob = `<@U0789012>`.
  ```

  under the `**Rules:**` section.

- **Change the emoji set** by editing the template in *Step 2*.

- **Adjust the time window** by tweaking the `git log --since=…` flags at the top.

## Requirements

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- A git repository with recent commits (the command reads `git log`).
- macOS `date` syntax (`date -v-1d`). On Linux, replace with `date -d "yesterday"`.

## License

MIT
