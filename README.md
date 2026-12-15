# Ditty Cards MCP: animated e-cards in Claude, ChatGPT and other AI assistants

**Ditty Card Finder** is the official [Model Context Protocol (MCP)](https://modelcontextprotocol.io) connector for [Ditty Cards](https://ditty.studio/?utm_source=github&utm_medium=readme&utm_campaign=card-finder), the animated e-card site where a 3D character dances (and on some cards sings) to a song, then opens to your message.

Ask your AI assistant for a card idea, pick one from the previews in the chat, write the message together, and get a link that opens the card on ditty.studio with everything filled in. You can preview it for free. Nothing is bought or sent from the chat.

📖 **Full docs:** https://ditty.studio/card-finder

## Add it

Server URL (Streamable HTTP, no sign-in):

```
https://ditty.studio/mcp
```

**Claude** (claude.ai, desktop, mobile)
1. Settings → Connectors → **Add custom connector**.
2. Paste `https://ditty.studio/mcp` and save.
3. In a chat, switch on **Ditty Card Finder** from the tools menu.

**ChatGPT**
1. Plugins → the **+** button → **Add custom MCP server**.
2. Paste `https://ditty.studio/mcp` and choose **No authentication**.
3. In a chat, type **@** and pick **Ditty Card Finder**.

**Claude Code / any MCP client**

```bash
claude mcp add --transport http ditty-cards https://ditty.studio/mcp
```

```json
{
  "mcpServers": {
    "ditty-cards": { "type": "http", "url": "https://ditty.studio/mcp" }
  }
}
```

## Try asking

- "Find me a funny birthday card for my gran who loves sloths."
- "A Christmas card for my team, something upbeat."
- "Turn my dog into a Christmas card."
- "Write a short thank-you message for my neighbour and give me the card link."

## Tools

| Tool | What it does | Writes? |
| --- | --- | --- |
| `find_cards` | Searches the Ditty shop by occasion or words ("cat", "rock") and shows card previews in the chat. Each card says whether the character sings and dances or just dances. Cards with sweary songs stay out unless you ask for them. | No |
| `make_card_link` | Saves the card you picked with the recipient's name, the message and the sender, and returns a short private link (`ditty.studio/d/…`) that opens it, filled in, on ditty.studio. | Saves a draft |
| `star_your_pet` | Explains how to turn your own pet into the card's star on ditty.studio/pet, suggests songs for the occasion, and returns links to start. You upload the photo on the site, never in the chat. | No |

Card previews render in the chat as an [MCP App](https://github.com/modelcontextprotocol/ext-apps) (`text/html;profile=mcp-app`) where the host supports it.

## Privacy

- Searching keeps nothing.
- A card link keeps three things: the recipient's name, the message and the sender's name. They're stored with the card and the chat app the link came from, behind a private code, and deleted after 30 days.
- There's no account, no email address and no payment in the chat.
- See the [privacy policy](https://ditty.studio/privacy) and the [terms](https://ditty.studio/terms).

## Support

Email **hello@ditty.studio**, or open an issue in this repo.

---

This repo holds the docs for the hosted connector. The server runs at ditty.studio and its source is not public.
