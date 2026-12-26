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

Every file in this folder: `.html`, `style.css`, `.png`, `.webp`, `.jpg`, `.mp4`, `robots.txt` and `sitemap.xml`.
The script and settings are built into each page, so there is no `app.js` to forget.

When you change `style.css`, bump the number in `style.css?v=26` in each page (to `v=27` and so on)
so phones that cached the old file pick up the new one.

## The pages

| page | what it does |
|---|---|
| `index.html` | home: Android version, what it's based on and who made it, the visitor's phone, **what makes it different** (every big feature, `index.html#dynamic-island` links to one), **Try it** (a phone to play with), the recents in every layout, stock and Alch3my side by side, a nosy app to switch things off for |
| `downloads.html` | phones with a build first, the rest as a short list. `downloads.html#husky` opens on that phone |
| `phone.html?device=husky` | everything about one phone |
| `install.html?device=husky` | flashing, one step at a time. It remembers which steps are done |
| `looks.html` | the looks gallery. `looks.html#carbon` opens on that look |
| `whats-new.html` | the big new things of a release. Empty until the one after the first (see below) |
| `changelog.html` | every release, from the OTA repo |
| `maintain.html` | what a maintainer does, and the form to apply. `maintain.html?phone=stallion` fills that phone in |
| `credits.html` | who made what, and who looks after which phone |

## Everyday changes

| what | where |
|---|---|
| **a new phone, or a new maintainer** | nothing here. Add it to `tools/release.conf` in the OTA repo (see below), and every page has it a few minutes later |
| **where applications go** | `"apply"` in the `SITE` block of `maintain.html` (see below) |
| what we ask from maintainers, and what they get | the two lists in `maintain.html` |
| the LineageOS version, the people and projects at the top | in `index.html`, section `hero`. The Android version comes from `"android"` in the `SITE` block |
| links, the OTA feed | the `const SITE = {...}` block near the bottom of each `.html` page (keep it the same on all of them) |
| **a screen recording** of a feature | upload the `.mp4`, then in `index.html`, section `#customize`, replace that feature's `<div class="nw-pics ...">...</div>` with `<video class="nw-clip" src="name.mp4" data-play muted loop playsinline preload="metadata"></video>` |
| a new look in the gallery | in `looks.html` copy one `<article class="look ...">`, change its `id`, picture, words, and the code in `data-copy` and `<code class="look-code">` |
| flashing steps | nothing here. When a maintainer's `instructions/<device>.md` in the OTA repo has steps, `install.html` shows those. Until then it shows the standard ones |
| changelogs, downloads | nothing here either: they come from `changelogs/` and `builds/gapps/` in the OTA repo |
| a person in Credits | in `credits.html` copy one `<article class="card person ...">` |
| colours, fonts, light and dark | `style.css` (the brand colours are `--green`, `--cyan` and `--magenta` at the top) |

## What's new, from the second release on

In `whats-new.html`, replace everything from `<h1 class="ph1">` up to the end of `<div class="nw-pics n3 first-pics">...</div>` with this, and copy
the `<article>` for each new thing (one to three pictures, or a `<video>` like above):

```html
<h1 class="ph1">The big new things</h1>
<p class="sub">For every small change too, see the <a href="changelog.html">changelog</a>.</p>
<div class="nws">
  <article class="nw reveal" id="short-name"><div class="nw-media"><div class="nw-pics n1"><img src="picture.webp" alt="What it shows" loading="lazy"></div></div>
    <div class="nw-text"><h2>Its name</h2><p>What it does.</p></div></article>
</div>
```

If it's something that sets Alch3myOS apart, add it to the main page too: copy an `<article>` in section `#customize`.

## A new phone, of any brand

In the OTA repo, `tools/release.conf`:

```
MODEL_houji=Xiaomi 14
MAINTAINER_houji=TheirName
IDS_houji=23127PN0CC,23127PN0CG
LOOK_houji=square 4 71.5x152.8 corner:12 White#eef0f0-d4d7d9 Green#8fb79b-6a9478
```

Only `MODEL_` is needed. Without a `MAINTAINER_` the phone shows up as looking for one. `IDS_` are its
model numbers, so the site can say "Looks like you're on a Xiaomi 14". The brand comes from the name;
when it can't (Phone (2)), add `BRAND_pong=Nothing`. The list built into the pages is only used when the
OTA repo can't be reached.

`LOOK_` is how its back is drawn. The Pixels have theirs built in, and a phone without one gets what its
brand usually makes. The application form writes this line from pictures. The words go in any order:

| word | what it is |
|---|---|
| `bar` `visor` `pill` `column` `duo` `stack` `square` `round` `circle` `wide` | the camera: a bar, side to side, a small pill, single lenses, two big ones, a tall pill, a square, round in the middle, round on the left, a wide plate |
| `4` | how many lenses, 1 to 5 |
| `71.5x152.8` `corner:12` | its size and how round the corners are, in mm |
| `White#eef0f0-d4d7d9/c9ccd0` | a colour: its name, the top, then the bottom and the metal if you like. `_` for a space. The first one is shown, the others can be picked on the phone's page |
| `shiny` `soft` `rim` | a polished frame, a back that curves at the sides, a rim around the glass |

To get it exact, give the parts yourself instead of a camera word, in mm from the top left of the back:
`metal:` and `glass:left,top,right,bottom`, `band:top,bottom`, `lens:x,y,radius`, `tele:x,y,width,height`,
`light:x,y,radius`, `dot:x,y,radius`, `mic:x,y`. A Pixel 9 is
`metal:3.6,13.6,68.6,35.2 glass:4.8,14.8,45.2,34 lens:13.6,24.4,3.8 lens:29,24.4,5.3 light:57.5,24.4,2.8`.
See it before it's online: put the line in a local OTA checkout and open the site with `?ota=` (below).

Its flashing steps come from `instructions/houji.md` in the OTA repo, which `upload` writes. Until there
are any, a Pixel gets the standard Pixel steps, and any other phone gets what's the same everywhere
plus "ask the maintainer".

## Where applications go

`"apply": { "github": "https://github.com/Alch3myOS/OTA", "send": "" }`

- As it is, the button opens a new issue in that repo with everything filled in, and the person presses
  Create. Anyone can read it. Issues have to be switched on in that repo (Settings > General > Features).
- To get them privately, make a form at a service like formspree.io and put its address in `"send"`
  (`"https://formspree.io/f/abcdwxyz"`). The button then sends the application there, and nothing is public.

Each application ends with a checklist for the team and the lines for `tools/release.conf`, ready to copy.

Recordings: `ffmpeg -i in.mp4 -an -vf fps=30,scale=600:-2 -c:v libx264 -crf 27 -movflags +faststart name.mp4`
(about 1 MB for 10 seconds). Hide the red recording chip first.
Pictures: `cwebp -q 82 -resize 600 0 in.png -o name.webp`.
Check every picture for names, family members, photos, emails and notifications before adding it: the site is public.

Moving things stop for people who turned animations off, and rest while they're off the screen.

Preview locally: `python3 -m http.server` in this folder, then open http://localhost:8000.
To preview against a local OTA checkout, serve both and open `downloads.html?ota=http://localhost:8001`.

## Share preview

`og-card.jpg` (1200x630) is the picture Telegram, Discord and X show when someone posts a link to the site.
If a chat still shows an old preview, send the link to @WebpageBot on Telegram to refresh it.

## Custom domain (optional)

Buy a domain (e.g. alch3myos.org, ~$10/yr at Cloudflare or Porkbun), then in
Settings > Pages > Custom domain enter it, and at your registrar add the DNS records GitHub
shows (4 A records for the bare domain, or a CNAME `www -> alch3myos.github.io`). Tick
"Enforce HTTPS" once the certificate is issued. GitHub creates the `CNAME` file for you.
