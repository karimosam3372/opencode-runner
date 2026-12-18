# opencode-runner

Runs OpenCode on a target repository from a Telegram command, in GitHub Actions.

Public on purpose: Actions minutes are unlimited on public repositories.

## How it is triggered

- `repository_dispatch` with event type `opencode` (sent by the Cloudflare Worker `tg-opencode-voice`)
- `workflow_dispatch` for manual tests

Payload (`client_payload`):

```json
{
  "repo": "owner/name",
  "model": "deepseek-chat",
  "instruction": "what to do",
  "number": "123",
  "chat_id": "-100..."
}
```

## What a run does

1. Clones `repo` into `./work` on branch `opencode/run-<number>` as `opencode-bot <opencode-bot@users.noreply.github.com>`
2. Installs OpenCode (`@opencode/cli`)
3. Writes a hardened `opencode.json`: DeepSeek on Render as the provider, `git push` and `gh` denied
4. Runs `opencode run --standalone --auto --model deepseek/<model> "<instruction>"`
5. Commits, pushes the branch, and posts one Telegram message with the branch, a compare link and `git diff --stat`
6. On failure posts the exit code and the last 30 log lines

Every message ends with the Actions run URL.

## Secrets

| Name | Purpose |
| --- | --- |
| `TELEGRAM_BOT_TOKEN` | posts the result back to the group |
| `DEEPSEEK_API_KEY` | model access |
| `REPO_TOKEN` | clone and push the target repository |

Variable: `TELEGRAM_CHAT_ID` (fallback chat for manual runs).
