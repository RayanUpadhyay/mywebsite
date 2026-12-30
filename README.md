# rayanupadhyay.com

My personal website, live at **[rayanupadhyay.com](https://rayanupadhyay.com)**.

Instead of a normal portfolio page, the site is a 3D room you can walk around in. The desk, laptop, bookshelf and music corner are how you find my research, projects and music, and the room opens out into a whole world of side stories and mini-games.

## What's inside

- **The room:** a first-person 3D bedroom built with Three.js. Walk with WASD or the on-screen joystick, look around, and click objects to open them. There's a guided tour for first-time visitors.
- **Research:** my two published papers, *[Fairness and Dependency Preservation in Synthetic Credit Data](https://nhsjs.com/2026/fairness-and-dependency-preservation-in-synthetic-credit-data/)* (NHSJS, 2026) and *[Emotion-associated representations in the feed forward gates of a language model](https://doi.org/10.64336/001c.175619)* (Journal of High School Science, 10(4), 2026). Both have interactive versions on [research.rayanupadhyay.com](https://research.rayanupadhyay.com).
- **Second paper:** *[Emotion-associated representations in the feed forward gates of a language model](https://jhss.scholasticahq.com/article/175619-emotion-associated-representations-in-the-feed-forward-gates-of-a-language-model)*, Journal of High School Science, 10(4), 2026 ([doi:10.64336/001c.175619](https://doi.org/10.64336/001c.175619)).
- **Projects:** [Mandalink](https://mandalink.org), my app for learning Chinese from the 214 radicals up to 5,000 characters; AgriBridge, an Android app for farmers in India, which I presented online at the 64th UN Commission for Social Development (New York) as a 1M1B Changemaker (the APK is in `downloads/`); and [MEDCON 2026](https://medcon.tisb.org).
- **Little sites:** small side projects on their own subdomains, linked from the Sites button, the laptop and the simple view: [tools](https://tools.rayanupadhyay.com), [study](https://study.rayanupadhyay.com), [links](https://links.rayanupadhyay.com), [agribridge](https://agribridge.rayanupadhyay.com), [mandalink](https://mandalink.rayanupadhyay.com) and [research](https://research.rayanupadhyay.com).
- **Music:** some of my vinyl, album covers on the wall and speakers that play lo-fi.
- **News pill:** a short announcement driven by `news.json`, plus a news feed pulled from Mandalink's announcement board.
- **The city:** step out of the room into an island version of Bangalore, ringed by shallows, deep water and the Far Range mountains. You can walk, drive, wade out to the buoys, or take the ferry or swim to the Far Range and climb it: from base camp past scree, a rockfall gully, a windy ledge, ice, a whiteout and a snow bridge, with three checkpoints and the cold to watch, to the summit, where Bangalore is behind you and the patchwork ahead (after your first climb a rope line makes it quick). Cross the ridge and you come down into a small kingdom that Rayan's character rules, with a throne, a bell the townsfolk copy, a build plaza, a race round the castle, hide and seek and his missing crown. Beyond it the land is one open world with no gates: walk on from the kingdom to the Mapmakers' Town, the hub where the borders meet, where six mapmakers argue over their maps of the patchwork; settle their arguments with what you've really seen, and pin up your own map. North-east of the town is the Iron Reach, a factory that runs itself: fight its robots through the slag yard and the foundry, then the Foreman at the core, and the whole place shuts down. Your tower has an underground garage with about ten vehicles to take out.
- **My games:** *Paid in Full* and its sequel *Past Due*, two first-person games for the web, coming soon (delayed, no date yet; see below).
- **Mandalink story and mini-games:** a Mandalink world of radical islands, side quests and a growing list of arcade games.
- **Private channel:** the walkie-talkie on the desk (or `/#chat`) opens an end-to-end encrypted, password-protected chat. See below.
- **Simple view** for anyone who just wants the information without the 3D.

## My games

Two first-person games I made for the web, drawn in the same 3D style as the room. They've been delayed and have no date yet; the site shows them as Coming soon in Latest and won't put them live by itself. Each has a project page (add `?preview` to the address to see them, and the Out now card).

- **[Paid in Full](https://paidinfull.rayanupadhyay.com):** Leo's father signed for a loan the family can't pay, and Leo flies to Dubai to work it off, but the debt only goes up. A prologue, eight chapters and an epilogue, then free roam. Download: `downloads/paid-in-full.html` (one file, plays offline), or the Android app, `downloads/paid-in-full-1.0.apk`.
- **[Past Due](https://pastdue.rayanupadhyay.com):** the sequel. Leo paid off a debt that was never meant to be paid, and the Registry comes to Bangalore to close his file. A prologue and five chapters. Download: `downloads/past-due.html`, or the Android app, `downloads/past-due-1.0.apk`.

The games are built in their own repo; the files here are copies of its builds.

## Tech

The whole site is a single self-contained **`index.html`**: vanilla JavaScript, CSS, and [Three.js r128](https://threejs.org/) from cdnjs. There's no build step and no framework. It's hosted on GitHub Pages with a custom domain (`CNAME`).

| File | Purpose |
|---|---|
| `index.html` | The entire site |
| `news.json` | The current news-pill message, link and expiry date |
| `og-card.jpg` | Link preview image (Open Graph and Twitter cards), 1200x630 |
| `downloads/` | Files offered for download (the AgriBridge, Mandalink and game APKs, and the games as single files) |
| `CNAME` | Custom domain for GitHub Pages |
| `CHAT_SETUP.md` | How to set up the private chat |
| `CLAUDE.md` | Notes on how the code fits together |

## Running locally

Any static file server works:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

Opening `index.html` directly mostly works too, but some features (like loading `news.json`) need it served over HTTP.

## Updating the news pill

Edit `news.json`:

```json
{
  "id": "open-house-2026",
  "message": "🚪 Free Open House badge on Mandalink, celebrating the launch of rayanupadhyay.com",
  "link": "https://mandalink.org",
  "linkText": "Claim it",
  "until": "2026-12-07"
}
```

Give each new message a new `id`. The pill stops showing after the `until` date.

## Private chat

Messages are encrypted in the browser with AES-GCM using a key derived from the room password (PBKDF2, 250,000 rounds), then stored in Supabase as ciphertext. Nobody without the password can read them, including Supabase. A wrong password just opens a different, empty room. Setup takes about five minutes and is described in [`CHAT_SETUP.md`](CHAT_SETUP.md); use a long password, since the ciphertext is publicly readable.

## Author

Rayan Upadhyay · [LinkedIn](https://www.linkedin.com/in/rayan-upadhyay-91b73b37b/) · [GitHub](https://github.com/RayanUpadhyay)

## Secrets

You found the repo, so you deserve a gift for checking it out. A few cheat codes:

1. Open the laptop in the bedroom and go to the Terminal.
2. Type `sudo wardrobe --all` (or `iddqd`) to unlock every weapon skin.
3. Type `sudo unlock --forever` (or `kaleidoscope`) to unlock every weapon skin for good.
4. Type `sudo money --infinite` (or `motherlode`) for infinite cash. Run it again to turn it off.
5. Type `sudo travel --secret` (or `xyzzy`) to visit Lanternfall, a city that isn't on any map. Walk back through the glowing gate to get home.

None of them show up in `help`. Keep it between us.
