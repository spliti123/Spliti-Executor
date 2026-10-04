# Quietly

A Chrome extension that drafts replies on WhatsApp Web and Gmail, and quiets your YouTube feed. It uses your own [OpenRouter](https://openrouter.ai) key. It only suggests: you always press send yourself.

## What it does

**Replies (WhatsApp Web, Gmail)**
- Press ✨ or `Alt+Shift+S` (`Ctrl+Shift+S` on Mac) to get 3 reply suggestions in your own style. Refine them, then insert one into the message box. Nothing is ever sent for you.
- Remembers each contact: your notes, plus facts learned from 1:1 chats, each linked to the message it came from. You can switch off learning per chat.
- Learns your writing style from your own messages, separately for chat and email.
- An On/Off switch in the popup hides ✨ on WhatsApp Web.

**YouTube**
- Hides Shorts, games (YouTube Playables, gaming topic chips) and videos that aren't informational or productive, on Home, search results and the watch-page sidebar.
- Each video is judged once and the verdict is remembered. New videos stay hidden until judged, so nothing flashes, and kept videos fade in.
- One On/Off switch in the popup.

![YouTube home feed before and after Quietly: Shorts, the Gaming chip and off-topic videos are gone](docs/before-after.png)

## Install

1. Clone or download this repo.
2. Open `chrome://extensions`, turn on **Developer mode**, click **Load unpacked** and pick the folder. Needs Chrome 140 or later.
3. Click the toolbar icon, paste an OpenRouter API key and press **Test key**. Use a dedicated key with a credit limit.

## Models and cost

| Use | Default | Notes |
|---|---|---|
| Replies | `anthropic/claude-haiku-4.5` | Falls back to `mistralai/mistral-small-2603` if the model fails. The list shows OpenRouter models with strict JSON output where thinking can be turned off. |
| YouTube sorting | `~typesafe/jev-latest` | [Jev](https://openrouter.ai/docs/guides/community/jev) is a decision model: one yes/no question per video, about $0.0002 per 40 videos. Any chat model works too (Haiku: about $0.002 per 40 videos). |

You pick each model separately in the popup. Spending shows under **This week**, and the YouTube card shows which model answered the last batch.

## Privacy

- **What leaves your browser.** When you press ✨, the chat's recent messages (or the email thread) are sent to OpenRouter and the model provider. So are that contact's notes and facts, your style guide, your draft or instruction, and a few of your own short messages as style examples. With YouTube cleaning on, video titles and channel names are sent too.
- **What stays.** Everything else stays in this Chrome profile. There is no server and no analytics.
- **Your key.** It is stored in `chrome.storage.local`, locked to the extension's own pages, and left out of exports.

**Permissions:** `storage`, plus network access to `openrouter.ai` only. It runs on `web.whatsapp.com`, `mail.google.com` and `www.youtube.com`.

## Development

Plain JavaScript, Manifest V3, no build step and no dependencies.

| File | Role |
|---|---|
| `background.js` | Service worker: holds the key, calls OpenRouter, writes memory |
| `core.js` | Pure logic: prompts, schemas, parsing (tested) |
| `ui.js` | Shared ✨ card for WhatsApp and Gmail |
| `wa.js`, `bridge.js`, `gmail.js` | Site adapters |
| `yt.js`, `yt.css` | YouTube feed cleaning |
| `options.html`, `options.js` | Settings popup |

Run the tests with:

```sh
node --test
```

## Disclaimer

Not affiliated with or endorsed by WhatsApp, Meta, Google, Gmail, YouTube, OpenRouter or TypeSafe. It reads those sites' pages, so it can break when they change.

## License

[MIT](LICENSE)
