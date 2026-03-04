# openclaw-e2b-desktop

An [OpenClaw](https://openclaw.ai) skill for controlling [E2B](https://e2b.dev) cloud Linux desktop environments.

## Features

- Start and connect to E2B desktop sandboxes
- Mouse control: click, double-click, right-click, middle-click, drag, scroll
- Keyboard input: type text, press keys
- Screen: screenshot, get screen size, get cursor position
- Apps: launch apps, open URLs, list windows, run shell commands
- Streaming: start/stop desktop stream
- Sandbox lifecycle: start, kill

## Installation

```bash
clawhub install e2b-desktop
```

## Requirements

- `E2B_API_KEY` environment variable set
- Python 3 with `e2b-desktop` package: `pip install e2b-desktop`

## Usage

```bash
# Start a new sandbox
bash scripts/start_sandbox.sh

# Take a screenshot
bash scripts/screenshot.sh

# Click at coordinates
bash scripts/click.sh 100 200

# Type text
bash scripts/type_text.sh "Hello, World!"

# Kill the sandbox when done
bash scripts/kill_sandbox.sh
```

## Sandbox State

Sandbox ID is persisted in `~/.e2b_state` so all scripts can reconnect without passing IDs manually.

## License

MIT
