# skill-issue

The team's agent skills and shared agent instructions, for Claude Code, Codex and OpenCode, on
macOS, Linux and Windows.

## Install or update

Needs Node 18+ and the GitHub CLI (`gh`), signed in with an account that can read this repo.

```sh
gh release download -R User17745/skill-issue --pattern "*.tar.gz" --clobber
tar -xzf skill-issue-*.tar.gz
node skill-issue-*/install.mjs
```

On Windows, run the same three lines in PowerShell (`tar` is built into Windows 10 and later). If
several versions are in the folder, replace the `*` with the version you want. The Slacko installer
runs these steps for you.

Then restart your agents.

## What it does

- Copies each skill to `~/.agents/skills/<skill>` and links it into `~/.claude/skills`,
  `~/.codex/skills` and `~/.config/opencode/skills`.
- Installs the team instructions as `~/.agents/AGENTS.md`, linked as `AGENTS.md` for each agent,
  and makes sure `~/.claude/CLAUDE.md` loads them.
- `frontend-design` (Anthropic) and `sentry-cli` (Sentry) are fetched fresh from their own repos;
  if that fails, the copies in this package are used.
- **Nothing of yours is deleted.** Anything it would replace is backed up first: skill folders to
  `~/.agents/backups/<time>/`, instruction files next to themselves as `AGENTS.<time>.md`.
- Re-running is safe. Skills dropped from a newer version are removed, but only ones this installer
  put there.

Options: `--dry-run` shows what would change, `--yes` doesn't ask, `--offline` skips the upstream
fetch.

## Skills

| Skill | What it's for |
| --- | --- |
| jira | Jira Cloud work through the `jira` CLI |
| new-project | Setting up a brand-new project: docs, roadmap, repo, CI/CD, releases |
| notion | Workplace context from Notion through the `ntn` CLI |
| pyar-e | Opening or updating a PR and taking it to green CI |
| review-fix | Reviewing changes with any available reviewer and fixing valid findings |
| say-it-aloud | Audio replies, with a natural local voice or the OS voice |
| ship | Committing and pushing finished work the same way every time |
| slack-reply | Handling requests forwarded from Slack by Slacko |
| walkthrough | Narrated walkthrough and demo videos of web apps |
| frontend-design | Intentional UI design (Anthropic's skill) |
| sentry-cli | Sentry from the command line (Sentry's skill) |

Licences: our skills are MIT (each has `LICENSE.txt`); `frontend-design` is Apache 2.0 and
`sentry-cli` is FSL-1.1, as published by their owners.
