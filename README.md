# Vertex AI CLI

> Unified terminal launcher for Claude Code and Gemini CLI via Google Cloud Vertex AI

A streamlined installer and launcher that configures both Claude (Anthropic) and Gemini (Google) AI assistants to run through Vertex AI, with seamless model switching and team-wide configuration support.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Shell](https://img.shields.io/badge/Shell-Bash-green.svg)](https://www.gnu.org/software/bash/)
[![Platform](https://img.shields.io/badge/Platform-Linux%20%7C%20macOS-blue.svg)](https://github.com/yourusername/vertex-ai-cli)

---

## Features

- **Single command launcher** — Type one command to start either Claude or Gemini
- **Automatic GCP setup** — Handles authentication, API enablement, and IAM permissions
- **Runtime model switching** — Change AI providers and models without reinstalling
- **Team-friendly config** — Optional repository-level `config.env` ensures consistent settings
- **VS Code integration** — Automatically configures `settings.json` for Vertex AI
- **Multi-shell support** — Works with zsh, bash, and fish

---

## Quick Start

### Prerequisites

- **Google Cloud SDK** (gcloud) — [Install](https://cloud.google.com/sdk/docs/install)
- **Node.js 16+** — [Install](https://nodejs.org) or use `nvm install --lts`
- **GCP project** with billing enabled
- **Vertex AI permissions** (`roles/aiplatform.user` or higher)

### Installation

```bash
# Clone this repository
git clone https://github.com/yourusername/vertex-ai-cli.git
cd vertex-ai-cli

# Run the installer (one command, fully guided)
bash install.sh
```

The installer will:
1. Check dependencies (gcloud, node)
2. Authenticate with Google Cloud
3. Configure your GCP project and region
4. Choose your default AI (Claude or Gemini) and model
5. Enable Vertex AI APIs
6. Set up environment variables for terminal and VS Code
7. Install the `vertex-ai` command globally

**Important:** After installation, enable models in [Vertex AI Model Garden](https://console.cloud.google.com/vertex-ai/model-garden):
- Claude: `claude-sonnet-4-5`, `claude-sonnet-4-6`, `claude-haiku-4-5`
- Gemini: `gemini-2.5-pro`, `gemini-2.5-flash`

### First Run

```bash
# Reload your terminal
source ~/.zshrc  # or ~/.bashrc

# Start with default AI (Claude or Gemini as configured)
vertex-ai

# Or specify which AI to use
vertex-ai /gemini
vertex-ai /claude
```

---

## Usage

### Launch AI

```bash
vertex-ai          # Launch default AI
vertex-ai /claude  # Launch Claude
vertex-ai /gemini  # Launch Gemini
vertex-ai g        # Shorthand for Gemini
vertex-ai c        # Shorthand for Claude
```

### Configuration Commands

```bash
vertex-ai /model    # Change default model interactively
vertex-ai /gcloud   # Show current GCP configuration
vertex-ai /project  # Change GCP project and region
vertex-ai setup     # Re-run setup wizard
vertex-ai --help    # Show all commands
```

### Model Selection

When you run `vertex-ai /model`, you'll see:

**Claude models:**
- `claude-sonnet-4-5` — Medium cost, medium speed (recommended)
- `claude-sonnet-4-6` — High capacity
- `claude-haiku-4-5` — Low cost, fast

**Gemini models:**
- `gemini-2.5-pro` — Most capable (recommended)
- `gemini-2.5-flash` — Fast and cost-efficient

---

## Team Setup

This tool is designed for team-wide deployment with consistent settings.

### Repository Configuration

The `config.env` file can be committed to your repository to define default settings:

```bash
GCP_PROJECT_ID="my-gcp-project"
GCP_REGION="us-east5"
DEFAULT_AI="claude"
DEFAULT_MODEL="claude-sonnet-4-5"
CMD_NAME="vertex-ai"
```

When team members run `bash install.sh`, they'll use these settings automatically (no questions asked).

### Individual Overrides

Users can override settings locally by editing:
```bash
~/.config/vertex-ai-cli/config.env
```

### Updating Team Defaults

1. Edit `config.env` in the repository
2. Commit and push changes
3. Team members reinstall:
   ```bash
   bash uninstall.sh
   bash install.sh
   ```

---

## How It Works

### Architecture

```
┌─────────────┐
│ install.sh  │ Entry point
└──────┬──────┘
       │
       v
┌─────────────┐
│  setup.sh   │ Installer
├─────────────┤
│ • gcloud    │ Authenticate with GCP
│   auth      │
│ • Enable    │ Enable aiplatform.googleapis.com
│   APIs      │
│ • Configure │ Set project, region, model
│ • Install   │ Create /usr/local/bin/vertex-ai
│   command   │
└──────┬──────┘
       │
       v
┌─────────────┐
│ ai-cli.sh   │ Runtime launcher
├─────────────┤
│ • Load      │ ~/.config/vertex-ai-cli/config.env
│   config    │
│ • Check     │ gcloud auth
│   auth      │
│ • Handle    │ /gemini, /model, /project, etc.
│   commands  │
│ • Launch    │ claude OR gemini with env vars
└─────────────┘
```

### Environment Variables

The installer sets these in your shell RC and VS Code `settings.json`:

```bash
export CLAUDE_CODE_USE_VERTEX=1
export ANTHROPIC_VERTEX_PROJECT_ID="my-gcp-project"
export CLOUD_ML_REGION="us-east5"
export GOOGLE_CLOUD_PROJECT="my-gcp-project"
```

### Files Installed

| Path | Description |
|---|---|
| `/usr/local/bin/vertex-ai` | Symlink to launcher (command name is configurable) |
| `/usr/local/lib/vertex-ai-cli/ai-cli.sh` | Runtime launcher script |
| `~/.config/vertex-ai-cli/config.env` | User configuration file |
| `~/.zshrc` (or `~/.bashrc`) | Environment variables (added block) |
| `~/.config/Code/User/settings.json` | VS Code configuration (merged) |

---

## Configuration Reference

### config.env

Located at `~/.config/vertex-ai-cli/config.env` after installation.

```bash
# GCP project and region
GCP_PROJECT_ID="your-project-id"
GCP_REGION="us-east5"  # or europe-west1, us-central1

# Default AI and model
DEFAULT_AI="claude"    # or "gemini"
DEFAULT_MODEL="claude-sonnet-4-5"  # or other supported models

# Terminal command name
CMD_NAME="vertex-ai"  # the word you type to launch
```

### Supported Regions

- `us-east5` (USA - recommended for Claude)
- `europe-west1` (Europe)
- `us-central1` (USA Central)

See [Vertex AI locations](https://cloud.google.com/vertex-ai/docs/general/locations) for full list.

---

## Troubleshooting

### Command not found after install

```bash
# Reload your shell
source ~/.zshrc  # or ~/.bashrc

# Check if command is in PATH
which vertex-ai

# If still not found, check symlink
ls -la /usr/local/bin/vertex-ai
```

### Permission denied

```bash
# Fix permissions
sudo chmod 755 /usr/local/lib/vertex-ai-cli/ai-cli.sh
sudo chmod 755 /usr/local/bin/vertex-ai
```

### 403 Forbidden from Vertex AI

You need the `aiplatform.user` role:

```bash
gcloud projects add-iam-policy-binding YOUR-PROJECT-ID \
  --member="user:YOUR-EMAIL@example.com" \
  --role="roles/aiplatform.user"
```

Replace:
- `YOUR-PROJECT-ID` with your GCP project
- `YOUR-EMAIL@example.com` with your Google account

### Credentials expired

```bash
gcloud auth application-default login
```

### Model not available error

Enable models in Vertex AI Model Garden:

1. Go to https://console.cloud.google.com/vertex-ai/model-garden
2. Search for Claude or Gemini models
3. Click "Enable" for each model you want to use
4. Wait 1-2 minutes for activation

### VS Code not using Vertex AI

Check if environment variables were added:

```bash
# Linux / macOS
cat ~/.config/Code/User/settings.json | grep claudeCode.env

# Expected output:
# "claudeCode.env": {
#   "CLAUDE_CODE_USE_VERTEX": "1",
#   ...
# }
```

If missing, re-run setup:
```bash
bash setup.sh
```

---

## Uninstall

```bash
cd /path/to/vertex-ai-cli
bash uninstall.sh
```

This removes:
- ✅ Command symlink (`/usr/local/bin/vertex-ai`)
- ✅ Library files (`/usr/local/lib/vertex-ai-cli/`)
- ✅ Shell RC environment variables
- ✅ VS Code `claudeCode.env` configuration
- ✅ Config directory (`~/.config/vertex-ai-cli/`)

This does NOT remove:
- ❌ Claude Code CLI (use `npm uninstall -g @anthropic-ai/claude-code`)
- ❌ Gemini CLI (use `npm uninstall -g @google/gemini-cli`)
- ❌ Google Cloud SDK (gcloud)

---

## Advanced Usage

### Custom Command Name

During installation, you can choose any command name:

```bash
# When prompted:
Command name [vertex-ai]: ai

# Then use:
ai /claude
ai /gemini
```

### Multiple GCP Projects

Switch projects at runtime:

```bash
vertex-ai /project
# Follow prompts to change project and region
# Changes persist in ~/.config/vertex-ai-cli/config.env
```

### CI/CD Integration

For automated deployments:

```bash
# Set environment variables directly (no install needed)
export CLAUDE_CODE_USE_VERTEX=1
export ANTHROPIC_VERTEX_PROJECT_ID="your-project"
export CLOUD_ML_REGION="us-east5"
export GOOGLE_CLOUD_PROJECT="your-project"

# Use Claude Code directly
claude <args>
```

### Shell Script Integration

```bash
#!/bin/bash
source ~/.config/vertex-ai-cli/config.env

export CLAUDE_CODE_USE_VERTEX=1
export ANTHROPIC_VERTEX_PROJECT_ID="$GCP_PROJECT_ID"
export CLOUD_ML_REGION="$GCP_REGION"
export GOOGLE_CLOUD_PROJECT="$GCP_PROJECT_ID"

claude --model claude-sonnet-4-5 "Your prompt here"
```

---

## Security & Privacy

- **No API keys required** — Uses GCP Application Default Credentials (ADC)
- **Credentials location** — `~/.config/gcloud/application_default_credentials.json`
- **Auto token refresh** — gcloud SDK handles expiration automatically
- **Safe to commit** — `config.env` contains no secrets, only project IDs and preferences
- **IAM-controlled access** — Uses your GCP IAM permissions for authorization

---

## Requirements Summary

| Requirement | Minimum | Recommended |
|---|---|---|
| **gcloud SDK** | Latest | Latest |
| **Node.js** | 16.x | 20.x LTS |
| **npm** | 7.x | Latest |
| **GCP project** | Any with billing | Dedicated AI project |
| **IAM role** | `aiplatform.user` | `aiplatform.user` |
| **Enabled APIs** | `aiplatform.googleapis.com` | — |

---

## File Structure

```
vertex-ai-cli/
├── install.sh       # Entry point — validates and launches setup
├── uninstall.sh     # Cleanup script
├── setup.sh         # Interactive installer
├── ai-cli.sh        # Runtime launcher
├── config.env       # Team configuration (optional, can be committed)
├── CLAUDE.md        # Claude Code documentation
├── README.md        # This file
├── LICENSE          # MIT License
└── CONTRIBUTING.md  # Contribution guidelines
```

---

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on:
- Reporting bugs
- Suggesting features
- Submitting pull requests
- Code style guidelines

### Adding a New Model

1. Edit `ai-cli.sh` — add model to `cmd_model()` menu
2. Update `CLAUDE.md` and `README.md` — "Supported Models" sections

### Adding a New Slash Command

1. Edit `ai-cli.sh`:
   - Add case to `handle_args()`
   - Implement `cmd_<name>()` function
2. Update documentation — "Runtime Commands" sections

### Testing Changes

```bash
# Clean install
bash uninstall.sh
bash install.sh

# Test all commands
vertex-ai /gcloud
vertex-ai /model
vertex-ai /project
vertex-ai /claude
vertex-ai /gemini
```

---

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## Support

For issues or questions:
- Check [troubleshooting section](#troubleshooting) above
- [Open an issue](https://github.com/yourusername/vertex-ai-cli/issues)
- Review [Claude Code documentation](https://docs.anthropic.com/claude/docs/claude-code)
- Review [Vertex AI documentation](https://cloud.google.com/vertex-ai/docs)

---

## Links

- [Claude Code](https://docs.anthropic.com/claude/docs/claude-code)
- [Vertex AI Model Garden](https://console.cloud.google.com/vertex-ai/model-garden)
- [Anthropic Vertex AI Docs](https://docs.anthropic.com/en/api/claude-on-vertex-ai)
- [Google Cloud SDK](https://cloud.google.com/sdk/docs)
- [Gemini CLI](https://ai.google.dev/gemini-api/docs/cli)

---

## Acknowledgments

Originally developed for internal use and open-sourced to benefit the broader community.

---

**Version:** 1.0.0  
**Last Updated:** 2026-04-26
# cli-vertex-ia
