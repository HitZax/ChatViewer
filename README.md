# Chat Viewer

View exported or copied chats as proper chat bubbles, right in your browser. One HTML file, no install, no server, no account.

**GitHub:** [github.com/HitZax/ChatViewer](https://github.com/HitZax/ChatViewer)
**Live app:** [hitzax.github.io/ChatViewer](https://hitzax.github.io/ChatViewer/) (once GitHub Pages is enabled, see [Publish your own copy](#publish-your-own-copy))

## Privacy

Your chats never leave your device. The page is static, so parsing and display happen entirely in your browser. Nothing is uploaded, tracked or sent anywhere.

## Features

- **Chat bubbles**: your messages on the right, everyone else's on the left, with day separators, timestamps and system messages. Group chats show sender names.
- **Swap sides**: an export never says who you are, so the viewer makes a guess. Use the **⇄ Swap sides** button or the **I am** dropdown to fix it in one click.
- **Paste or upload**: drag a file onto the page, click **Open chat file**, click **Paste chat**, or just press Ctrl+V / Cmd+V anywhere on the page.
- **Fast mode**: for long chats (over 5,000 items) only the messages near your scroll position are drawn, so a year of chat stays smooth. It switches on automatically for big chats and can be toggled manually.
- **Search**: a built-in search box with match count and previous/next buttons (Enter and Shift+Enter also work). In fast mode, Ctrl+F opens this box instead of the browser's find, because messages that aren't drawn can't be found by the browser.
- **Saved chats**: keep chats in your browser and reopen them later, including which side is you.
- **Downloads**:
  - **⬇ .txt** saves your original text (handy if you pasted it), so you can reload it later.
  - **⬇ .html** saves the bubbles as a standalone web page that opens anywhere, without this tool.
- **Dark mode**: follows your system setting.

## Supported formats

| Source | Format |
| --- | --- |
| WhatsApp | `.txt` export (Android and iPhone), or copied messages like `[28/09/2025, 2:00:02 PM] Name: message` |
| Telegram | JSON export (`result.json`) |
| Other | A JSON list of messages with a sender and text field, or plain `Name: message` lines |

## How to use

1. Open the live app (or `index.html` on your computer).
2. Drop in a chat file, or paste copied messages.
3. If the sides are the wrong way round, click **⇄ Swap sides**.
4. Optional: **Save** it to reopen later, or download it as `.txt` or `.html`.

## Saved chats: things to know

Saved chats use your browser's built-in storage (IndexedDB), so:

- They only exist in that browser on that device. They don't sync.
- Clearing site data, or using a private/incognito window, removes them.
- They are stored unencrypted in your browser profile, so avoid saving sensitive chats on a shared computer.
- If you run the file locally, moving or renaming `index.html` can make saved chats seem to vanish in some browsers. Keep it in one place.

## FAQ

**How does it know which person is me?**
It doesn't, because exports don't say. It guesses the second person to speak, and you correct it with Swap sides or the dropdown.

**Why does fast mode say to use the search box instead of Ctrl+F?**
To stay fast, it removes far-away messages from the page. The browser can only find what is on the page, so the built-in search looks through the whole chat instead.

**Does it work offline?**
Yes. It is a single file with no external dependencies, so you can also just download `index.html` and open it.

## License

Use it, change it, share it.
