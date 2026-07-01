# OpenCode Video Input Fork

This release is a minimal CLI/TUI build of OpenCode with native video input support.

## Highlights

- Adds video attachments to the existing media input pipeline.
- Sends OpenAI-compatible video inputs as `video_url` parts.
- Sends Anthropic Messages video inputs as native `video` blocks.
- Keeps `opencode run -f path/to/video.mp4` from treating video files as text.
- Keeps the command name and TUI behavior the same as upstream OpenCode.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/soren-labs/opencode-video/main/install | bash
```

See `VIDEO_INPUT.md` for the `opencode-go` Kimi K2.7 Code setup.
