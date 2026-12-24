# discord-notify

A zero-dependency bash script to push messages, files, and images to a Discord channel via a **webhook**. No bot token or app needed.

## Quick Start

### 1. Create a webhook

1. In Discord, open the target channel → **Edit Channel** → **Integrations** → **Webhooks** → **New Webhook**.
2. Name it, pick the channel, and click **Copy Webhook URL**.

### 2. Set the webhook URL

```bash
export DISCORD_WEBHOOK_URL="https://discord.com/api/webhooks/123456789/abcDEF..."
```

Or create a config file at `~/.discord-notifier.conf`:

```
DISCORD_WEBHOOK_URL=https://discord.com/api/webhooks/123456789/abcDEF...
DISCORD_USERNAME=Build Bot
DISCORD_AVATAR_URL=https://example.com/avatar.png
```

### 3. Send a message

```bash
discord-notify "Hello from the server!"
```

## Installation

```bash
chmod +x discord-notify
sudo ln -s "$(pwd)/discord-notify" /usr/local/bin/discord-notify
```

## Usage

```
discord-notify [OPTIONS] [MESSAGE...]
echo "hello" | discord-notify [OPTIONS]
some_command  | discord-notify [OPTIONS]
```

### Options

| Flag | Description |
|------|-------------|
| `-w, --webhook URL` | Webhook URL (overrides env/config) |
| `-u, --username NAME` | Override the webhook's display name |
| `--avatar URL` | Override the webhook's avatar image |
| `--tts` | Send as a text-to-speech message |
| `--code [LANG]` | Wrap the message body in a code block (optional language) |
| `--title TEXT` | Send as a rich embed with this title |
| `--color HEX` | Embed color, e.g. `ff0000` (implies embed) |
| `--head N` | Send only the first N lines |
| `--tail N` | Send only the last N lines |
| `-f, --file FILE` | Attach a file |
| `-i, --image FILE` | Attach an image (renders inline) |
| `--caption TEXT` | Message text alongside the file/image |
| `-r, --retries N` | Retry count on failure (default: 2) |
| `--retry-delay SECS` | Seconds between retries (default: 3) |
| `--timeout SECS` | Curl timeout in seconds (default: 30) |
| `--dry-run` | Print the request, don't send |
| `-v, --verbose` | Show full API response |
| `-V, --version` | Print version |
| `-h, --help` | Show help |

## Examples

```bash
# Simple message
discord-notify "Deployment finished"

# Multi-word (all args joined)
discord-notify Server restarted at $(date)

# Pipe command output as a code block
df -h | discord-notify --code

# Pipe with syntax highlighting
cat config.json | discord-notify --code json

# Rich embed with title + color
discord-notify --title "Disk Alert" --color ff0000 "Disk at 90%"

# Attach a file
discord-notify -f /var/log/syslog --caption "System log"

# Attach an image
discord-notify -i build-result.png --caption "Build #42"

# Custom display name + avatar
discord-notify -u "CI Bot" --avatar https://i.imgur.com/x.png "Build passed"

# Send only last 5 lines
journalctl -u nginx | discord-notify --tail 5

# Dry run (no actual send)
discord-notify --dry-run "test message"

# Override webhook inline
discord-notify -w "WEBHOOK_URL" "one-off message"
```

### Use in scripts

```bash
#!/usr/bin/env bash
# notify on deploy completion
deploy_app && discord-notify "Deploy succeeded" || discord-notify --title "Deploy FAILED" --color ff0000 "Check logs"
```

```bash
#!/usr/bin/env bash
# disk usage alert
USAGE=$(df / --output=pcent | tail -1 | tr -d ' %')
if (( USAGE > 90 )); then
    discord-notify --title "Disk alert" --color ff0000 "${USAGE}% used on $(hostname)"
fi
```

## Configuration priority

1. Command-line flags (`-w`, `-u`, `--avatar`)
2. Environment variables (`DISCORD_WEBHOOK_URL`, `DISCORD_USERNAME`, `DISCORD_AVATAR_URL`)
3. Config file (`~/.discord-notifier.conf` or `$DISCORD_NOTIFIER_CONF`)

## Notes

- Discord's text limit is **2000 characters**; longer messages are split into multiple chunks automatically.
- Rate limits (HTTP 429) are respected automatically using Discord's `retry_after`.
- Images attached with `-i` render inline in the channel.

## Requirements

- `bash` 4.0+
- `curl`

No other dependencies.

## License

MIT
