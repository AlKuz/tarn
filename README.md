# tarn

> *A tarn is a small mountain lake formed in a glacial cirque. From Old Norse **tjörn**.*

Tarn is a Rust library and [MCP](https://modelcontextprotocol.io) server that gives AI agents access to a vault of
Markdown notes, including [Obsidian](https://obsidian.md) vaults. It indexes each **section** of a note separately, so
an agent receives the passage it asked for instead of the whole file.

- **Search** ranks sections by text and by tags, in eight languages, and filters with `tag:` and `folder:`.
- **Reading** works by address: every note, and every section under a heading, has its own `tarn://` URI.
- **Writing** covers creating, editing, renaming and deleting notes. Renaming also updates the wikilinks that point to
  the note.
- **Shared vaults are safe to edit.** A write fails if the note has changed since Tarn last saw it.
- **Everything stays local.** The index lives outside the vault, and no note leaves the machine unless the client sends
  it.

## Requirements

- A directory of Markdown files
- An MCP client, such as Claude Desktop
- A stable Rust toolchain, only to build from source

## Install

Download the binary for your platform from [GitHub Releases](https://github.com/AlKuz/tarn/releases/latest):

| Platform | Binary |
|---|---|
| macOS, Apple silicon | `tarn-mcp-darwin-arm64` |
| macOS, Intel | `tarn-mcp-darwin-x64` |
| Linux, x86_64 | `tarn-mcp-linux-x64` |
| Linux, ARM64 | `tarn-mcp-linux-arm64` |
| Windows, x86_64 | `tarn-mcp-windows-x64.exe` |

On macOS and Linux, make it executable and put it on your `PATH`:

```bash
chmod +x tarn-mcp-darwin-arm64
sudo mv tarn-mcp-darwin-arm64 /usr/local/bin/tarn-mcp
```

Or build it from a clone of this repository with `cargo install --path .`.

## Quick start

For Claude Desktop, add the server to `claude_desktop_config.json` and restart the app:

```json
{
  "mcpServers": {
    "tarn": {
      "command": "tarn-mcp",
      "args": ["--vault", "/path/to/your/vault"]
    }
  }
}
```

For a client that connects over HTTP, start the server yourself. It listens on `http://127.0.0.1:8000/mcp`:

```bash
tarn-mcp --transport http --vault /path/to/your/vault
```

The HTTP server has no authentication, so keep it on the local address. The first start indexes the whole vault before
answering, which takes minutes for thousands of notes. `tarn-mcp --help` lists every option.

## Status

Tarn is at version 0.x: the tools and the library API can still change between minor versions. Known defects are the
[`tech-debt` issues](https://github.com/AlKuz/tarn/issues?q=is%3Aissue+is%3Aopen+label%3Atech-debt).

## Documents

| Document | For |
|---|---|
| [ARCHITECTURE.md](ARCHITECTURE.md) | how the system is built and what must hold |
| [CONTRIBUTING.md](CONTRIBUTING.md) | branches, commits, checks, releases |
| [AGENTS.md](AGENTS.md) | instructions for coding agents, and the development commands |
| [scripts/bench/README.md](scripts/bench/README.md) | how retrieval quality is measured |

## License

[Mozilla Public License 2.0 (MPL-2.0)](LICENSE)
