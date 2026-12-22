# Chat Viewer

View exported or copied chats as proper chat bubbles, right in your browser. One HTML file, no install, no server, no account.

**GitHub:** [github.com/HitZax/ChatViewer](https://github.com/HitZax/ChatViewer)
**Live app:** [hitzax.github.io/ChatViewer](https://hitzax.github.io/ChatViewer/) (once GitHub Pages is enabled, see [Publish your own copy](#publish-your-own-copy))

## Privacy

Your chats never leave your device. The page is static, so parsing and display happen entirely in your browser. Nothing is uploaded, tracked or sent anywhere.

## Features

- **One simple start screen**: paste your chat into the big box, tap **Paste from clipboard**, choose a file, or drop a file anywhere on the page.
- **Chat bubbles**: your messages on the right, everyone else's on the left, with day separators, timestamps and system messages. Group chats show sender names.
- **Swap sides**: an export never says who you are, so the viewer makes a guess. Tap **⇄ Swap** to flip it, or pick yourself under **⋯ → I am** in group chats.
- **Clean top bar**: just back (**‹ Home**), the chat name, **⇄ Swap**, **🔍** search and a **⋯** menu. On a phone, the back swipe also returns to the start screen, so there is no need to refresh.
- **⋯ menu**: rename the chat, save it, switch fast mode, and download the chat.
- **Phone friendly**: large tap targets, no zoom-on-tap, and it respects the notch and bottom bar.
- **Fast mode**: for long chats (over 5,000 items) only the messages near your scroll position are drawn, so a year of chat stays smooth. It switches on automatically for big chats and can be toggled in the ⋯ menu.
- **Search**: tap 🔍 to search the whole chat, with match count and previous/next buttons (Enter and Shift+Enter also work). In fast mode, Ctrl+F opens this search instead of the browser's find, because messages that aren't drawn can't be found by the browser.
- **Saved chats**: saved chats show as cards on the start screen. Tap one to open it, ✎ to rename it, 🗑 to delete it. Your "which side is me" choice is remembered.
- **Downloads**: **original text (.txt)** gives back what you pasted so you can reload it later, and **web page (.html)** saves the bubbles as a standalone page that opens anywhere.
- **Dark mode**: follows your system setting.

### Pasting on iPhone

Some apps put each copied message into the clipboard separately, and Safari's normal paste can keep only the first one. This app reads every clipboard item when you paste, and the **Paste from clipboard** button reads them all as well. The page shows "✓ N messages detected" so you can check the whole chat came through.

## Supported formats

| Source | Format |
| --- | --- |
| WhatsApp | `.txt` export (Android and iPhone), or copied messages like `[28/09/2025, 2:00:02 PM] Name: message` |
| Telegram | JSON export (`result.json`) |
| Other | A JSON list of messages with a sender and text field, or plain `Name: message` lines |

## How to use

1. Open the live app (or `index.html` on your computer).
2. Paste your chat in the box and tap **Show chat**, or choose or drop a chat file.
3. If the sides are the wrong way round, tap **⇄ Swap**.
4. Optional: open **⋯** to rename, save or download it. Tap **‹ Home** to start another chat.

## Saved chats: things to know

Saved chats use your browser's built-in storage (IndexedDB), so:

- They only exist in that browser on that device. They don't sync.
- Clearing site data, or using a private/incognito window, removes them.
- They are stored unencrypted in your browser profile, so avoid saving sensitive chats on a shared computer.
- If you run the file locally, moving or renaming `index.html` can make saved chats seem to vanish in some browsers. Keep it in one place.

## Publish your own copy

1. Create a GitHub repository and upload `index.html` (and this README).
2. Go to **Settings → Pages**, choose **Deploy from a branch**, pick `main` and the root folder, then save.
3. After a minute or two it is live at `https://<your-username>.github.io/<repo-name>/`.

Never commit real chat exports to a public repository. Anything in it is public.

## FAQ

**How does it know which person is me?**
It doesn't, because exports don't say. It guesses the second person to speak, and you correct it with Swap or the **I am** dropdown.

**Why use 🔍 instead of Ctrl+F in fast mode?**
To stay fast, it removes far-away messages from the page. The browser can only find what is on the page, so the built-in search looks through the whole chat instead.

**Does it work offline?**
Yes. It is a single file with no external dependencies, so you can also just download `index.html` and open it.

## License

Use it, change it, share it.
