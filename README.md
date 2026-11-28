# alch3myos.github.io

The Alch3myOS website. Plain HTML/CSS/JS, no build step, hosted free on GitHub Pages.

## Put it online

Every file sits at the top level (no folders), so the GitHub web uploader can't break it.

1. In the **Alch3myOS** organization, create a public repo named exactly `Alch3myOS.github.io`.
2. In the repo click **Add file > Upload files**, select **all** the files from this folder
   (Ctrl+A / Cmd+A in the file picker) and click **Commit changes**. Re-uploading a file with
   the same name replaces it.
3. **Settings > Pages**: Source = "Deploy from a branch", Branch = `main` / `(root)`.
   About a minute later the site is live at **https://alch3myos.github.io**.

Or with git: `git add -A && git commit -m "Update site" && git push`.

## What has to be uploaded

Only `.html`, `style.css`, `.png` and `.webp` files. The script and settings are built into each
page, so there is no `app.js` or `site.json` to forget.

When you change `style.css`, bump the number in `style.css?v=3` in each page (to `v=4` and so on)
so phones that cached the old file pick up the new one.

## Everyday changes

| what | where |
|---|---|
| Telegram/SourceForge/GitHub links, the device list, the OTA feed | the `const SITE = {...}` block near the bottom of each `.html` page (keep it the same on all four) |
| home page text, feature cards, ArcaniumUI chips | `index.html` |
| UI Customizations tabs + the animated phone mockup | `index.html`, section `#customize` |
| UI Customizations tabs | in `index.html`, section `#customize`: each tab has `data-video="start-end"` (seconds of `ui-customizations.mp4` it loops) or `data-slides="image|label,..."` (screenshots it cycles through) |
| **screenshots** | upload the image next to the other files, then in `index.html` copy one `<button class="shot ...">` line inside `id="gallery"` and change the file name and caption |
| flashing instructions | nothing here: each maintainer writes `instructions/<device>.md` in the OTA repo and `install.html?device=<codename>` shows it, together with `changelogs/<device>.txt`. (`flash.html` only redirects old links.) |
| changelogs | nothing here either: `changelog.html?view=source` shows the OTA repo's `changelogs/source.txt` and `changelog.html?device=<codename>` that phone's `changelogs/<device>.txt` (the Telegram release post links to both) |
| colors, fonts, animations, light/dark themes | `style.css` (brand colors are the `--green`, `--cyan`, `--magenta` variables at the top) |
| logo / favicon | `logo.png`, `favicon.png`, `apple-touch-icon.png` |
| hero and ArcaniumUI backgrounds | `alch3my-banner.webp` |

Screen recordings: convert to a small web video with
`ffmpeg -i in.mp4 -an -vf fps=30,scale=540:-2 -c:v libx264 -crf 27 -movflags +faststart name.mp4`
(about 1-2 MB for 12 seconds). Hide the red recording chip before posting.

Screenshots: phone screenshots work as-is. WebP keeps the site fast; convert with
`cwebp -q 85 -resize 540 0 in.png -o name.webp` (any width around 540 px is fine).
Order in `index.html` is the order on the page. Check every shot for names, family members, photos, emails or notifications before adding it: the site is public.

The site follows the visitor's light/dark setting automatically; the round button in the
header switches between automatic, light and dark and remembers the choice.

Animations respect the phone/PC "reduce motion" setting, so they switch off for people who ask.

The **Downloads** page needs no editing: it reads `builds/gapps/<device>.json` and
`changelogs/<device>.txt` from the OTA repo (the same files the phone's Updater reads), so
every release you publish with the OTA repo's `tools/publish.py` shows up by itself. A device
without a build yet shows "No public build yet". Adding a device = one entry in `devices` in the `SITE` block.

Preview locally: `python3 -m http.server` in this folder, then open http://localhost:8000.
To preview Downloads against a local OTA checkout, serve both and open
`downloads.html?ota=http://localhost:8001` (with the OTA repo served on port 8001).

## Custom domain (optional)

Buy a domain (e.g. alch3myos.org, ~$10/yr at Cloudflare or Porkbun), then in
Settings > Pages > Custom domain enter it, and at your registrar add the DNS records GitHub
shows (4 A records for the bare domain, or a CNAME `www -> alch3myos.github.io`). Tick
"Enforce HTTPS" once the certificate is issued. GitHub creates the `CNAME` file for you.

## Changing the version number

Search all four `.html` files for `1.1` and `Android 17` and replace them.

## Changelog page and FAQ

`changelog.html` reads `changelogs/<device>.txt` from the OTA repo (the entries `tools/publish.py` writes),
merges the devices and shows every release newest first, so there's nothing to edit here.
The FAQ is the `#faq` section of `index.html`: copy a `<details class="faq-item">` block to add a question.

## Share preview

`og-card.jpg` (1200x630) is the picture Telegram, Discord and X show when someone posts a link to the site.
If a chat still shows an old preview, send the link to @WebpageBot on Telegram to refresh it.
