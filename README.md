# install-mcp-skill

A [ZCode](https://zcode.z.ai) / [Claude Code](https://claude.com/claude-code) skill that installs, lists, and removes [MCP servers](https://modelcontextprotocol.io) (Model Context Protocol).

## Why

Installing an MCP server looks simple — add a few lines to a config file. But in practice people hit the same walls every time:

- **ZCode vs Claude Code use different config formats** (`mcp.servers` vs `mcpServers`). Copy-pasting from one tool to the other silently breaks.
- **Editing the config doesn't update the running session.** You need a *new* session, not a restart — and "resume" doesn't count. This trips up almost everyone.
- **JSON gets corrupted** by manual text editing that overwrites other config.

This skill knows all three pitfalls and the correct formats for both tools. Describe what MCP you want; it writes the right config and tells you exactly how to verify.

## Install

Copy the `skill/` directory into your skills folder:

**ZCode** (user-level, all projects):
```bash
cp -r skill ~/.agents/skills/install-mcp
```

**Claude Code** (user-level):
```bash
cp -r skill ~/.claude/skills/install-mcp
```

ZCode/Claude Code will discover it on the next session.

## Use

Just say what you want — the skill triggers on natural language:

- "帮我装个 playwright MCP"
- "install the context7 MCP"
- "我想用浏览器自动化但调不到工具"
- "MCP 配了但显示未连接"

The skill will:
1. Detect which tool you're running (ZCode or Claude Code)
2. Read your existing config (merge, never overwrite)
3. Write the correct format for your tool
4. Tell you how to verify (the "new session" step everyone misses)

## Supported MCP servers

The skill ships with config snippets for common MCPs: Playwright, Context7, Sequential Thinking, Filesystem, GitHub. Adding others is a one-line PR.

## Requirements

- Node.js 18+ (for `npx`-launched MCPs)
- ZCode or Claude Code

## License

MIT
