# bun-fun

Simple local stdio MCP server example compiled with Bun

## Install dependencies

```
bun install
```

## Build executable

```
bun run build
```

## Add to Claude Desktop

Executable:
```json
{
  ...
  "mcpServers": {
    "example-mcp-server": {
      "command": "<path-to-executable>"
    }
  }
}
```

Development:
```json
{
  ...
  "mcpServers": {
    "example-mcp-server-dev": {
      "command": "bun",
      "args": ["run", "<path-to-index.ts>"]
    }
  }
}
```

### Windows

- Config: `%APPDATA%\Claude\claude_desktop_config.json`
- Executable: `C:\\path\\to\\bun-fun\\mcp-server.exe`
- Development: `C:\\path\\to\\bun-fun\\index.ts`

### macOS

- Config: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Executable: `/path/to/bun-fun/mcp-server`
- Development: `/path/to/bun-fun/index.ts`

## Add to Claude Code

### CLI

Executable:
```bash
claude mcp add example-mcp-server "<path-to-executable>"
```

Development:
```bash
claude mcp add example-mcp-server-dev "bun" --args "run" "<path-to-index.ts>"
```

#### Windows
- Executable: `C:\\path\\to\\bun-fun\\mcp-server.exe`
- Development: `C:\\path\\to\\bun-fun\\index.ts`

#### macOS/Linux
- Executable: `/path/to/bun-fun/mcp-server`
- Development: `/path/to/bun-fun/index.ts`

### From Claude Desktop
> [!NOTE]
> macOS and WSL only.

```
claude mcp add-from-claude-desktop
```

## To-do

- [ ] IDE examples
