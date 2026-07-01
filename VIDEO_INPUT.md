# Native Video Input Quickstart

This repository is a fork of OpenCode that keeps the normal `opencode` CLI and TUI experience, while adding native video attachments for models that support video input.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/soren-labs/opencode-video/main/install | bash
```

After installation, restart your shell or ensure `~/.opencode/bin` is in `PATH`.

```bash
opencode --version
```

## Configure OpenCode Go

Create or edit `~/.config/opencode/opencode.json`:

```json
{
  "model": "opencode-go/kimi-k2.7-code",
  "provider": {
    "opencode-go": {
      "name": "OpenCode Go",
      "npm": "@ai-sdk/openai-compatible",
      "options": {
        "baseURL": "https://opencode.ai/zen/go/v1",
        "apiKey": "{env:OPENCODE_GO_API_KEY}"
      },
      "models": {
        "kimi-k2.7-code": {
          "name": "Kimi K2.7 Code",
          "attachment": true,
          "tool_call": true,
          "modalities": {
            "input": ["text", "image", "video"],
            "output": ["text"]
          },
          "limit": {
            "context": 100000,
            "output": 32000
          },
          "cost": {
            "input": 0,
            "output": 0
          }
        }
      }
    }
  }
}
```

Set your key in the shell environment:

```bash
export OPENCODE_GO_API_KEY="your-key"
```

Do not commit API keys into a project repository.

## Run With Video

```bash
opencode run -m opencode-go/kimi-k2.7-code -f ./video.mp4 -- Describe the attached video.
```

Supported video extensions in the CLI/TUI attachment flow include `.mp4`, `.webm`, `.mov`, and `.m4v`.

## Notes

- This fork does not extract frames or call a separate video understanding tool.
- Video files use the same attachment path as images and PDFs.
- Models must declare video input support in config, otherwise OpenCode will intentionally block the attachment before provider dispatch.
