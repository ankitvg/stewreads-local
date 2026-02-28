# stewreads

![StewReads Pixel Art](assets/stewreads-text-pixel.png)

StewReads is a local MCP server that transforms AI conversations into clean, well-formatted ebooks. Everything runs on your machine, with no account and no cloud backend required. Generate EPUB files from your chats and send them directly to Kindle or any email address. Works with Claude Desktop and other MCP-compatible clients.

## Features
- Local-first MCP server with no login or cloud backend
- Local stdio MCP server (no backend calls)
- EPUB generation from markdown
- Save generated ebooks to a configured local directory
- Send generated EPUB files by email via built-in Gmail SMTP (App Password)

## Use Cases
- Learn a new topic with Claude and turn the discussion into a polished ebook for later reading.
- Generate a focused ebook before a flight and read offline on your e-reader.
- Turn long planning or research chats into one clean document you can revisit anytime.
- Create Kindle-ready study notes from tutoring or interview-prep conversations.
- Save and share AI-generated explainers with friends or teammates over email.

## Requirements
- Python 3.10+
- uv

macOS install:
```bash
brew install uv
```

## Install (Recommended)
Install as a local tool:

```bash
uv tool install stewreads-mcp
```

This includes pandoc via `pypandoc-binary`, so no separate pandoc install is required.

## Install (Repo Development)
```bash
uv sync
```

## Configuration
Create `~/.config/stewreads/config.toml`:

```toml
[paths]
output_dir = "/Users/you/Projects/generated_books"

[email]
from_email = "you@gmail.com"
default_to_email = "kindle-or-reader@example.com"
```

> **Important (Kindle Users):** For Kindle delivery to work, you MUST add your `from_email` to your [Approved Personal Document E-mail List](https://www.amazon.com/gp/help/customer/display.html?nodeId=GX9XLEVV8G4DB28H) in your Amazon account settings. Otherwise, Amazon will block the incoming ebook for security.

Optional environment overrides:
- `STEWREADS_CONFIG_PATH` (path to config file)
- `STEWREADS_OUTPUT_DIR` (overrides configured output dir)
- `STEWREADS_FROM_EMAIL` (overrides sender email)
- `STEWREADS_DEFAULT_TO_EMAIL` (overrides default recipient email)

Required secret for email sending:
- `STEWREADS_GMAIL_APP_PASSWORD` (Gmail App Password)

## Run MCP Server (Tool Install)
```bash
stewreads-mcp
```

## Run MCP Server (Repo Development)
```bash
uv run stewreads-mcp
```

## Claude Desktop (Mac) Example
Add to Claude Desktop MCP config:

```json
{
  "mcpServers": {
    "stewreads": {
      "command": "/Users/you/.local/bin/stewreads-mcp",
      "env": {
        "STEWREADS_CONFIG_PATH": "/Users/you/.config/stewreads/config.toml"
      }
    }
  }
}
```

To use `email_ebook`, also set:

```json
"STEWREADS_GMAIL_APP_PASSWORD": "your-16-char-app-password"
```

## Exposed MCP Tools
- `get_stew_prompt()`
- `get_stew_config()`
- `get_email_status()`
- `save_stew_config(output_dir)`
- `save_ebook(markdown, title, filename?, original_prompt?)`
- `email_ebook(to_email?, ebook_path?, subject?, body?)`

## First-Time Claude Flow
1. Call `get_stew_config()`.
2. If `configured` is `false`, ask the user for their preferred output directory and call `save_stew_config(output_dir=...)`.
3. Call `save_ebook(...)` after config is set.
4. Call `get_email_status()` before sending.
5. Call `email_ebook(...)` to send the latest EPUB (or specify `ebook_path`).

## Testing (Local Development)
Run tests:

```bash
uv run --with pytest python -m pytest -q tests
```

Optional lint check:

```bash
uv run --with ruff ruff check src tests
```

## Dev Shell Safety
When running multi-step shell commands, you may see `set -euo pipefail`:
- `-e`: stop on command failure.
- `-u`: fail on unset variables.
- `-o pipefail`: fail if any command in a pipeline fails.
