# TikTok Streak Saver: Chrome extension

Sends one TikTok direct message a day to a username you choose, using the TikTok login already in your Chrome. It runs once when Chrome starts and does nothing more that day.

Automating TikTok may break its terms of service, and your account could be restricted. Use it at your own risk.

## Install

1. Get the files: either the latest `tiktok-extension-vX.Y.Z.zip` from the repo's Releases page (unzip it), or this folder from a clone.
2. Open `chrome://extensions/` and turn on **Developer mode**.
3. Click **Load unpacked** and pick the `tiktok-extension` folder.
4. Make sure you're logged in at tiktok.com in the same Chrome profile.

## Set it up

Open the extension's **Options** page and set:

- **TikTok Username**: who to message, without the @. You need an existing chat with them; the extension looks for it in your message list and doesn't start new ones.
- **Enable automatic daily messages** and **Run automatically when Chrome starts**: both on by default.
- **Messages Configuration (JSON)**: a list of messages for each day of the week. One is picked at random. The defaults come from `messages.json`.

Then click **Send Message Now** in the popup once to check it works.

## How it works

- `background.js` runs on Chrome startup. If no message has gone out today (it stores `lastRunDate` in `chrome.storage.local`), it opens or reuses a tiktok.com tab, goes to `/messages`, and hands over to the content script. It retries up to twice and shows a notification with the result.
- `content.js` finds the chat with your target user in the message list, opens it, and types and sends the message.
- `popup.html` shows whether today's message has gone, the target user and the last run, and has the **Send Message Now** button.
- Settings and messages live in `chrome.storage.local`. Nothing is sent anywhere except TikTok.

## When it stops working

TikTok changes its page layout from time to time, and the selectors in `content.js` then need updating. Check the console on the tiktok.com/messages tab and the extension's service worker console (from `chrome://extensions/`) for errors.

## Releases

Pushing a tag like `v1.0.1` runs `.github/workflows/release.yml`, which checks the tag matches the version in `manifest.json`, zips this folder and attaches it to a GitHub release.

## License

MIT. See [LICENSE](../LICENSE).
