# Twistavo MCP server

Ask your assistant what an AI video, an image or a person replacement would cost, before you spend anything.

[Twistavo](https://twistavo.com) is an AI video studio. Its Scene Recast tool replaces one to four people in a video you upload, from photos. This hosted MCP server lets Claude, ChatGPT, Cursor or any MCP client read the public catalogue and the price list.

- **Endpoint:** `https://twistavo.com/api/mcp` (Streamable HTTP)
- **Sign-in:** none
- **Tools:** 8, all read-only. The server starts no generation, takes no file and spends no credits.
- **Official MCP Registry:** `com.twistavo/creative`
- **Setup page:** <https://twistavo.com/mcp>

## Connect

**Claude Code**

```bash
claude mcp add --transport http twistavo https://twistavo.com/api/mcp
```

**Cursor** (`~/.cursor/mcp.json`)

```json
{ "mcpServers": { "twistavo": { "url": "https://twistavo.com/api/mcp" } } }
```

**Cline** (`cline_mcp_settings.json`)

```json
{ "mcpServers": { "twistavo": { "type": "streamableHttp", "url": "https://twistavo.com/api/mcp" } } }
```

**Claude and ChatGPT on the web:** add a custom connector with the address above and no sign-in. The [setup page](https://twistavo.com/mcp) shows each step.

## Tools

| Tool | What it returns |
|---|---|
| `list_capabilities` | What Twistavo makes, with starting prices in credits |
| `quote_replace_person` | Price of replacing people in a video, for a clip length in seconds |
| `quote_video` | Starting price of one video model |
| `quote_image` | Starting price of one image model |
| `list_models` | Every model, editing tool and workflow, with settings and accepted files |
| `get_model` | The full settings of one model |
| `list_presets` | Preset galleries and scene templates, with price and preview |
| `quote_preset` | Price of one preset with the options you choose |

## Try it

- "With Twistavo, how much does it cost to replace a person in a 30-second video?"
- "Which Twistavo video models accept a start image and an end image?"
- "Find a Twistavo preset for a product video and quote it."

## About this repository

It holds the documentation and the registry manifest of a hosted service. The server code is not published here. Quotes are free; making images or videos in the studio is paid, and the exact price is shown before you confirm.

Operated by AZERIA IT. Questions: support@twistavo.com
