# GooseDM for Claude Code

A Claude Code plugin that connects [GooseDM](https://goosedm.com)'s MCP server and teaches Claude how GooseDM works,
so you can set up Instagram comment-to-DM automations, read stats and fix failed DMs by asking.

```
/plugin marketplace add GooseDM/claude-plugin
/plugin install goosedm@goosedm
```

The first time Claude uses GooseDM, it opens "Sign in with GooseDM" in your browser. Prefer no plugin? Run
`claude mcp add --transport http goosedm https://goosedm.com/mcp`.

MIT licence. GooseDM is a trading name of Sneakspot Ltd and isn't part of Meta or Instagram.
