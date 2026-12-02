<div align="center">
<img src="ic_launcher.png" width="120" alt="xiv mascot">

 
**A small archer fetching ugoira & wallpapers from Pixiv.**
 
A minimalist, black-and-white Android app for personal use.
 
[Download](https://github.com/vaujx/xiv/releases/latest) · [Website](https://vaujx.github.io/xiv/) · [Policy of use](POLICY.md)
 
<img src="screenshot1.png" width="260" alt="xiv screenshot">
</div>
---
 
## Features
 
- **Ugoira**: saves the original ZIP and can also make an animated GIF.
- **Wallpapers & illustrations**: every page of a work at original quality.
- **In-app Pixiv login**: log in once, no copying cookies by hand.
- **Your folder**: pick any save location, or use the default (`Pictures/xiv`, ZIPs in `Downloads/xiv`).
- **Easy input**: paste a link or ID, or use *Share → xiv* from the Pixiv app. A copied Pixiv link is picked up automatically.
- **Gentle by design**: one work at a time, no bulk crawling.
- **Tiny**: plain Java, no third-party libraries, and a cute chibi archer who shoots arrows while it works.
## Install
 
1. Download `xiv.apk` from the [latest release](https://github.com/vaujx/xiv/releases/latest) onto your phone.
2. Allow **Install unknown apps** for your browser or file manager when asked.
3. Open xiv, accept the policy of use, and log in to Pixiv (optional, see below).
**Requires Android 10 (API 29) or newer.**
 
## Usage
 
1. Copy a Pixiv artwork link (for example `https://www.pixiv.net/en/artworks/12345678`) or just the ID.
2. Open xiv and press **Paste** (or share the link to xiv from the Pixiv app).
3. Tick **Ugoira ZIP** and/or **Ugoira GIF**, then press **Download**.
xiv detects the type of work itself: ugoira become ZIP/GIF, everything else is saved page by page.
 
### Do I need to log in?
 
Public works download without an account. R-18 and restricted works need a logged-in session, so use **Log in to Pixiv** inside the app.
 
- Use your Pixiv email/ID and password. Google, Apple and similar logins are usually refused inside embedded browsers.
- If login is blocked, **long-press** the login button and paste your `PHPSESSID` manually (from your own browser's cookies for `pixiv.net`).
 
xiv talks to the same web endpoints the Pixiv site uses, with your own session:
 
| Step | Endpoint |
| --- | --- |
| Work info & type | `/ajax/illust/{id}` |
| Image pages | `/ajax/illust/{id}/pages` |
| Ugoira frames & ZIP | `/ajax/illust/{id}/ugoira_meta` |
 
Files are written through Android's storage APIs (MediaStore, or the folder you chose via the system picker). The GIF is encoded on-device: a built-in encoder with a fixed 256-colour palette, scaled to a maximum of 540 px wide, so it is lighter but rougher than the original. The ZIP is lossless.

 
## Known limitations
 
- Pixiv can change its endpoints at any time, which may break downloading until the app is updated.
- One artwork at a time; there is no queue, search or user/tag batch mode.
- GIFs are 256-colour and capped at 540 px wide; keep the ZIP for the original quality.
## Policy of use
 
xiv is **for personal, private use only.** In short:
 
- Do not redistribute, re-upload, sell, or use downloaded works for AI training.
- Artworks belong to their creators. Keep them for private viewing and support the artists.
- You are responsible for following [Pixiv's Terms of Service](https://policies.pixiv.net/en/terms.html) and the laws where you live. Automated downloading may be restricted.
- Use only your own account.
Full text in [POLICY.md](POLICY.md). The app asks you to accept it on first launch.
 
## Credits
 
Inspired by [PixivBatchDownloader](https://github.com/xuejianxianzun/PixivBatchDownloader) by xuejianxianzun. xiv shares no code with it.
 
xiv is not affiliated with or endorsed by pixiv Inc.
 
## License
 
No license is granted for redistribution of this project or of anything downloaded with it. Add a license file if you decide to open-source it.
 
