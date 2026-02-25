# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only** repository (区块链钱包技术指南 / Blockchain Wallet Technology Guide). It contains only Markdown files and images — no executable application code, no build system, no automated tests, and no dependency manifests (`package.json`, `requirements.txt`, etc.).

### Available dev tools

| Tool | Command | Purpose |
|------|---------|---------|
| Markdown lint | `markdownlint-cli2 "**/*.md"` | Lint all Markdown files (installed globally via npm) |
| Documentation preview | `grip /workspace 0.0.0.0:8080` | Serve GitHub-flavored Markdown preview on port 8080 (requires `pip install grip`) |

### Notes

- **No application to build or run.** The repo is purely educational content.
- **No automated tests exist.** Linting Markdown is the only automated check available.
- `grip` uses the GitHub API for rendering and may hit rate limits without a GitHub token. For heavy use, set `GITHUB_TOKEN` or use `--pass` flag.
- All content is in Chinese (Simplified). Chapter Markdown files are in subdirectories (`Ethereum/README.md`, `Bitcoin/README.md`, etc.).
