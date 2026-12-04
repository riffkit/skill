# Riffkit plugin for Cursor and the Grok Build desktop app

Connects the agent in Cursor (the Grok Build desktop app) to [Riffkit](https://riffkit.ai/?utm_source=cursor-plugin) through Riffkit's hosted [Model Context Protocol](https://modelcontextprotocol.io/) server.

Change the outfit, the person, the place or the product in your video and keep every shot, or turn a short video that already works into your own. Start from a video of your own or one you have the right to use, from a template in Riffkit's library, or from one written idea.

## Install

1. Open **Customize** in the sidebar and find **Riffkit**.
2. Click **Install** and choose whether it is for this project or for every project.
3. The first time the agent uses Riffkit, a riffkit.ai page opens: sign in and approve the connection there.

### From source

Put this folder into the local plugin folder, then run **Developer: Reload Window**:

```bash
git clone --depth 1 https://github.com/riffkit/skill.git riffkit-skill
mkdir -p ~/.cursor/plugins/local
rsync -a --delete riffkit-skill/plugins/cursor/ ~/.cursor/plugins/local/riffkit/
```

A version in `~/.cursor/plugins/local` and an install from the marketplace both load, so you would see Riffkit twice. Remove `~/.cursor/plugins/local/riffkit` once you install it from the marketplace.

## MCP

```json
{
  "mcpServers": {
    "riffkit": {
      "type": "http",
      "url": "https://mcp.riffkit.ai/mcp"
    }
  }
}
```

## Before you connect

You need a Riffkit account. Videos use Riffkit credits: before a video starts, the agent tells you the price in credits and waits for your go-ahead. The approval page on riffkit.ai shows what the agent will be able to do. To disconnect, remove the plugin, or choose **Sign out other devices** in your Riffkit settings.

## What the agent can do

| Area | What it does |
| --- | --- |
| Swap | Keep a video's shots and timing and change the person, the outfit, the place or a product |
| Adapt | Keep what made a video work and tell a new story for your product |
| Create | Make an original short video from one idea |
| Files | Give you an upload link for a video or a picture from your phone or computer |
| Library | Use your Riffkit characters, products, reference images and templates |
| Finishing | Add aspect ratios to a finished video and edit its captions |
| Delivery | Report progress and give you a link to the finished video |
| Account | Show your credit balance |

The hosted server is the source of truth for tool names and parameters.

## Links

- Setup and support: https://riffkit.ai/mcp?utm_source=cursor-plugin#cursor
- Privacy: https://riffkit.ai/privacy
- Terms: https://riffkit.ai/terms
- Contact: team@riffkit.ai

## License

MIT
