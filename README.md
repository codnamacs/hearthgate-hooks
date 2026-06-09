# HearthGate Hooks — Example Scripts

Seven ready-to-use shell scripts that wire into [HearthGate](https://codnamacs.com/hearthgate)'s
Hooks tab. They run automatically when an SSH session to your Mac starts or
ends, and they're built to be both useful out of the box and short enough
to read in a minute and adapt to your own needs.

Every script is a single self-contained `.sh` file with no extra dependencies
beyond what ships with macOS.

For step-by-step setup inside HearthGate, use the official guide:
[Connection Hooks help](https://codnamacs.com/hearthgate/help/features/hooks).

## What HearthGate gives the scripts

When HearthGate runs a hook, it sets up the environment for you:

| Environment variable | When set | Example value |
|---|---|---|
| `HEARTHGATE_EVENT` | always | `on-connect`, `after-connect`, `on-disconnect`, `after-disconnect` |
| `HEARTHGATE_SESSION_DURATION_SEC` | disconnect events | `1716` |
| `HEARTHGATE_HOOK_TIMEOUT_SEC` | always | `30` |

The first argument (`$1`) also carries the event name, so you can write
scripts that work either way.

## The seven scripts

| File | What it does | Best for | Trigger |
|---|---|---|---|
| [01-macos-notification.sh](01-macos-notification.sh) | Native macOS banner with the event and session duration | Anyone, no setup | connect, disconnect |
| [02-voice-announce.sh](02-voice-announce.sh) | The Mac speaks "session started" / "session ended after N minutes" out loud | Across-the-room awareness, accessibility | connect, disconnect |
| [03-slack-webhook.sh](03-slack-webhook.sh) | Posts to a Slack channel via incoming webhook | Teams sharing a Mac, oncall rotations | connect, disconnect |
| [04-pause-music.sh](04-pause-music.sh) | Pauses Music.app, Spotify, and Podcasts the instant a session starts | Anyone who does screen-share over SSH | connect (+ optional resume) |
| [05-caffeinate-guard.sh](05-caffeinate-guard.sh) | Keeps the Mac awake for the duration of the session, releases when it ends | Long-running remote work on a Mac that normally sleeps | connect, disconnect |
| [06-lock-screen-saver.sh](06-lock-screen-saver.sh) | Locks the screen the moment the session ends | Shared physical space, café paranoia | disconnect |
| [07-csv-audit-log.sh](07-csv-audit-log.sh) | Appends every event to `~/Library/Logs/HearthGate-Access.csv` for spreadsheet review | Compliance, your own access trail, "when was I last on the box?" | all four |

## Use one

```bash
# 1. Clone or download
git clone https://github.com/codnamacs/hearthgate-hooks.git ~/HearthGate-Hooks

# 2. Make sure the script is executable
chmod +x ~/HearthGate-Hooks/01-macos-notification.sh
```

Then add the script from HearthGate's Hooks tab. The app-side workflow is
covered here: <https://codnamacs.com/hearthgate/help/features/hooks>.

## Test a script without an SSH connection

You don't need to actually make a remote session to see if a hook works.
Every script reads `HEARTHGATE_EVENT` from the environment, so you can
simulate any event from a Terminal window:

```bash
# Simulate a connect
HEARTHGATE_EVENT=on-connect ./01-macos-notification.sh

# Simulate a disconnect with a 25-minute session
HEARTHGATE_EVENT=on-disconnect \
  HEARTHGATE_SESSION_DURATION_SEC=1500 \
  ./07-csv-audit-log.sh
```

Each script's header comments include a one-line test recipe.

## Writing your own

The pattern every script uses:

```bash
#!/bin/bash
set -euo pipefail

EVENT="${HEARTHGATE_EVENT:-${1:-unknown}}"

case "$EVENT" in
    on-connect|after-connect)
        # your "session started" logic
        ;;
    on-disconnect|after-disconnect)
        # your "session ended" logic; HEARTHGATE_SESSION_DURATION_SEC is set
        ;;
esac
```

Exit non-zero only when something actually broke — HearthGate shows failed
hooks in the UI, so an unknown event is better logged to stderr and
exited 0.

## License

MIT — see [LICENSE](LICENSE). Use, modify, ship inside other projects, no
attribution needed (but appreciated).

## Looking for more?

- [HearthGate on the web](https://codnamacs.com/hearthgate)
- [Connection Hooks help](https://codnamacs.com/hearthgate/help/features/hooks)
- [codnamacs](https://codnamacs.com)
