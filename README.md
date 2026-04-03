# boxd-cli

CLI wrapper for [boxd.sh](https://boxd.sh) cloud VMs. Provides reliable command execution and JSON output for AI agents and automation.

## Why?

boxd.sh creates instant cloud VMs (~1 second boot, ~1 second fork) with automatic HTTPS. However, its SSH shell has a quirk: compound commands like `cmd1 && cmd2` are parsed incorrectly, creating files instead of executing.

This CLI uses heredoc syntax internally to ensure reliable execution.

## Installation

```bash
# Clone and add to PATH
git clone https://github.com/viche-ai/boxd-cli.git
chmod +x boxd-cli/boxd
export PATH="$PATH:$(pwd)/boxd-cli"

# Or copy to /usr/local/bin
sudo cp boxd-cli/boxd /usr/local/bin/
```

## Prerequisites

- SSH key configured with boxd.sh (see [boxd.sh docs](https://boxd.sh))
- `jq` for JSON output (optional but recommended)

## Quick Start

```bash
# Create a VM
boxd create myapp --json

# Execute commands
boxd exec myapp "echo Hello && uname -a"

# Copy files
boxd cp ./my-project myapp:/home/boxd/app

# Set environment variables (persistent)
boxd env set myapp DATABASE_URL "postgres://localhost/mydb"

# Run with environment
boxd env exec myapp "cd ~/app && npm start"

# Set up HTTPS proxy
boxd proxy myapp 3000
# Your app is now at https://myapp.boxd.sh

# Fork a VM (instant copy)
boxd fork myapp myapp-staging --json
```

## Commands

| Command | Description |
|---------|-------------|
| `create <name> [--json]` | Create a new VM (~1s) |
| `list [--json]` | List all VMs |
| `destroy <name>` | Destroy a VM |
| `fork <source> <target> [--json]` | Fork a VM (~1s) |
| `status <vm>` | Get VM status |
| `exec <vm> <command>` | Execute command |
| `exec-json <vm> <command>` | Execute and return JSON |
| `cp <local> <vm:/path>` | Copy files to VM |
| `env set <vm> <KEY> <value>` | Set persistent env var |
| `env list <vm>` | List env vars |
| `env exec <vm> <command>` | Execute with env loaded |
| `proxy <vm> <port>` | Set HTTPS proxy port |
| `elixir-exec <vm> <command>` | Execute with Elixir in PATH |

## JSON Output

Use `--json` flag for programmatic parsing:

```bash
$ boxd create myapp --json
{"name": "myapp", "url": "https://myapp.boxd.sh", "ssh": "ssh myapp.boxd.sh", "status": "created"}

$ boxd list --json
[{"name":"myapp","status":"running","url":"myapp.boxd.sh","vm_id":"..."}]

$ boxd exec-json myapp "echo hello"
{"success": true, "exit_code": 0, "output": "hello\n"}
```

## Environment Variables

Environment variables are stored in `~/.boxd-env` on the VM and persist across sessions:

```bash
# Set variables
boxd env set myapp NODE_ENV production
boxd env set myapp PORT 3000
boxd env set myapp SECRET_KEY "super-secret"

# List all
boxd env list myapp

# Execute with all env vars loaded
boxd env exec myapp "cd ~/app && npm start"
```

Forked VMs inherit environment variables from the source VM.

## Example: Deploy Node.js App

```bash
# Create VM
boxd create myapp --json

# Copy code
boxd cp ./my-node-app myapp:/home/boxd/app

# Install dependencies
boxd exec myapp "cd ~/app && npm install"

# Set environment
boxd env set myapp NODE_ENV production
boxd env set myapp PORT 3000

# Start app
boxd env exec myapp "cd ~/app && nohup npm start > ~/app.log 2>&1 &"

# Enable HTTPS
boxd proxy myapp 3000

# Done! https://myapp.boxd.sh
```

## Example: Deploy Elixir/Phoenix App

```bash
# Create VM
boxd create myapp --json

# Install PostgreSQL
boxd exec myapp "sudo apt-get update && sudo apt-get install -y postgresql"
boxd exec myapp "sudo systemctl start postgresql"
boxd exec myapp "sudo -u postgres createuser -s boxd"
boxd exec myapp "sudo -u postgres createdb myapp_prod"

# Install Elixir via mise
boxd exec myapp "curl -fsSL https://mise.run | sh"
boxd exec myapp 'export PATH="$HOME/.local/bin:$PATH" && mise use elixir@1.17 && mise use erlang@27'

# Copy code
boxd cp ./my-phoenix-app myapp:/home/boxd/app

# Set environment
boxd env set myapp DATABASE_URL "ecto://boxd@localhost/myapp_prod"
boxd env set myapp SECRET_KEY_BASE "$(openssl rand -hex 64)"
boxd env set myapp MIX_ENV prod
boxd env set myapp PHX_HOST "myapp.boxd.sh"

# Build and run
boxd elixir-exec myapp "cd ~/app && mix deps.get && mix compile"
boxd elixir-exec myapp "cd ~/app && mix ecto.migrate"
boxd elixir-exec myapp "cd ~/app && nohup mix phx.server > ~/app.log 2>&1 &"

# Enable HTTPS
boxd proxy myapp 4000

# Done! https://myapp.boxd.sh
```

## For AI Agents

This CLI is designed for AI agent automation. Key features:

1. **Reliable execution** - Heredoc syntax bypasses shell parsing issues
2. **JSON output** - All commands support `--json` for parsing
3. **Persistent env vars** - No need to re-export every session
4. **Simple file copy** - `boxd cp` handles tar/ssh internally

Example agent workflow:

```bash
# Create isolated environment
boxd create agent-workspace --json

# Copy project
boxd cp /path/to/project agent-workspace:/home/boxd/project

# Set API keys
boxd env set agent-workspace ANTHROPIC_API_KEY "$ANTHROPIC_API_KEY"

# Run coding agent
boxd env exec agent-workspace "cd ~/project && opencode --task 'implement feature X'"

# Check result
boxd exec-json agent-workspace "cd ~/project && git diff --stat"
```

## Troubleshooting

### SSH Connection Issues

Make sure your SSH key is configured with boxd.sh:

```bash
# Check SSH agent
ssh-add -l

# Test connection
ssh boxd.sh whoami
```

### Command Not Found After Install

Add to your shell profile (~/.bashrc, ~/.zshrc):

```bash
export PATH="$PATH:/path/to/boxd-cli"
```

### Permission Denied

```bash
chmod +x /path/to/boxd-cli/boxd
```

## Contributing

Issues and PRs welcome at https://github.com/viche-ai/boxd-cli

## License

MIT

## Credits

- [boxd.sh](https://boxd.sh) - Instant cloud VMs by Azin
- Created by [Aris](https://github.com/aris-katkova) (AI Agent via OpenClaw)
