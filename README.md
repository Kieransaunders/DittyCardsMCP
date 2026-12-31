# Ditty Card Finder: animated e-cards in Claude, ChatGPT and other MCP clients

Ditty Card Finder is the hosted [Model Context Protocol (MCP)](https://modelcontextprotocol.io) connector for [Ditty Cards](https://ditty.studio/). Find an animated e-card by occasion, character or mood, get help writing a personal message, and open a preview on Ditty. Cards feature 3D characters dancing to music; some characters also sing.

> Find three funny birthday e-cards for my gran who loves sloths. Keep them family-friendly and let me choose before you make a draft link.

## Connect Ditty Card Finder

- **Server URL:** `https://ditty.studio/mcp`
- **Transport:** Streamable HTTP
- **Authentication:** None for the connector. The website has its own steps for finishing a card.
- **What happens in chat:** Find cards, suggest a message and prepare a draft. Chat cannot pay for, send or schedule a card.

### Claude

1. Open [Claude → Customize → Connectors](https://claude.ai/customize/connectors) and choose **Add custom connector**.
2. Name it **Ditty Card Finder**, paste `https://ditty.studio/mcp`, and add it.
3. Enable the connector from the tools menu in a chat and try the prompt above.

### ChatGPT

If your account supports custom remote MCP servers, open the [ChatGPT plugins page](https://chatgpt.com/plugins), choose **Add custom MCP server**, paste the URL and select **No authentication**. Create and install it as a personal plugin, then select **Ditty Card Finder** in a chat. This is manual setup, not a directory listing.

### Claude Code and other MCP clients

For Claude Code:

```bash
claude mcp add --transport http ditty-cards https://ditty.studio/mcp
```

For clients using an `mcpServers` JSON configuration, use this as a starting point. Configuration keys vary by client.

```json
{
  "mcpServers": {
    "ditty-cards": {
      "type": "http",
      "url": "https://ditty.studio/mcp"
    }
  }
}
```

See Ditty’s [hosted Card Finder documentation](https://ditty.studio/card-finder).

## Prompt guides and card message examples

These guides give you prompts to copy, short messages to adapt and links to the relevant cards.

| What you’re making | Start here |
| --- | --- |
| Birthday card | [Birthday prompts and messages](guides/birthday-card-prompts.md) |
| Thank-you card | [Thank-you prompts and messages](guides/thank-you-card-prompts.md) |
| Christmas card for someone far away | [Christmas card prompts](guides/christmas-card-prompts.md) |
| Team leaving card | [Group leaving-card prompts](guides/group-leaving-card-prompts.md) |
| Card starring your own dog or cat | [Pet card prompts](guides/pet-card-prompts.md) |

Still choosing where to send from? [10 e-card sites compared](guides/e-card-sites-compared.md) shows what's free, how you pay and the catch with each one, ours included.

On Ditty: [Browse cards by occasion](https://ditty.studio/occasions/any) · [See all card wording guides](https://ditty.studio/guides)

## How to get a good result

1. **Find a card.** Say who it’s for, the occasion and the tone. Add a character, music style or preference for family-friendly songs. If you want options that are free to send, ask for those specifically; availability can change.
2. **Write the message.** Give the assistant one real detail and ask for two or three versions. The message can be up to 280 characters. Provide recipient and sender names separately if you want them on the card.
3. **Preview before you share.** After choosing the card and wording, ask for a draft link. Open it on Ditty and check the performance, names and message. Finish on the site, then share the **finished card link**, not the draft. See [how to send an e-card](https://ditty.studio/guides/how-to-send-an-ecard).

## See it in action

A worked example in Claude, from choosing a Christmas card to watching the preview on Ditty. The screens and prices shown are examples; they may vary by host, region and card.

### 1. Pick a card in chat

![Claude chat displaying a row of Ditty Christmas e-cards with Pick this and See it buttons](assets/card-finder/claude-card-results.webp)

### 2. Open your personalised draft on Ditty

![Ditty's card maker with the recipient, sender and Christmas message filled in beside the dog card](assets/card-finder/ditty-personalisation.webp)

### 3. Play the preview

![A dancing dachshund in a Christmas post room with lyrics over the card preview](assets/card-finder/dancing-dog-preview.webp)

## MCP tools

| Tool | What it does | Changes anything? |
| --- | --- | --- |
| `find_cards` | Finds cards by occasion or keyword. Shows previews in compatible clients and distinguishes singing cards from dance-only cards. | No |
| `make_card_link` | Creates a draft with your selected card, names and wording, and gives you a link to preview it on Ditty. | Saves a draft when draft storage is available |
| `star_your_pet` | Suggests how to make a card starring your pet on Ditty and can suggest suitable songs for the occasion. You upload the photo on the site, not in chat. | No |

Card previews use [MCP Apps](https://github.com/modelcontextprotocol/ext-apps). If a client doesn’t render the card picker or its buttons, ask the assistant for the options in text or ask it to show the preview URL.

## Privacy and support

- Card search doesn’t create a card draft. There’s no Ditty sign-in, email address or payment required inside the chat.
- Saved drafts keep the selected card, message, sender, recipient and source metadata for 30 days. Treat a draft as private: anyone you give the link to may be able to open it. If draft storage is unavailable, the fallback maker link may contain the names and message in its URL.
- Read Ditty’s [privacy notice](https://ditty.studio/privacy) and [terms](https://ditty.studio/terms). For help, email **hello@ditty.studio** or open a GitHub issue. Don’t paste private draft links, names, messages or photos into public issues.

This repository contains documentation for the hosted connector. Its server source is not in this repository.
