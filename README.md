# Grok Bot NZXT Kraken Display

Built with [Grok Bot](https://grok.com/refer/bot?code=ZHKJXJ6TKK39). That's my referral link: new US users 18+ get a 14-day free trial (card required, auto-renews unless canceled), and I get a credit if you sign up.

A live Grok Bot animation for the NZXT Kraken LCD: your main Grok Bot works away in the center while your other bots walk by, chat, and huddle in the background.

> **Note:** This is a standalone static animation. It is not connected to Grok Bot in any way, makes no API calls, and does not increase your Grok Bot usage.

![Preview](preview.png)

## Have your Grok Bot set this up automatically

Paste this into your Grok Bot:

```
Set up the Grok Bot NZXT Kraken display for me: read https://github.com/Drazine/grokbot-nzxt-display/blob/main/SKILL.md, check my own bot's and my teammates' shapes and colors, build my custom https://drazine.github.io/grokbot-nzxt-display/ URL with them, and give me the one-click NZXT CAM link (or set it up in NZXT CAM for me if you can).
```

It will read [SKILL.md](SKILL.md), match your bots' shapes and colors, build your personal display link, and hand you the one-click NZXT CAM link.

## Try it now

- **Live display:** https://drazine.github.io/grokbot-nzxt-display/
- **Configurator:** https://drazine.github.io/grokbot-nzxt-display/?config=1
- **One-click NZXT CAM:** [Open in NZXT CAM](https://cam-redirect.nzxt.com/action/load-web-integration?url=https://drazine.github.io/grokbot-nzxt-display/) · [NZXT CAM Beta](https://cam-beta-redirect.nzxt.com/action/load-web-integration?url=https://drazine.github.io/grokbot-nzxt-display/)

Default look: white hex main bot with a blue 6-point star visitor.

## Manual setup in NZXT CAM

1. Open **NZXT CAM**.
2. Go to **Lighting** and select the **Kraken**.
3. Set **LCD Display** to **Web Integration**.
4. Choose **Custom Web Integration** and paste your display URL.
5. Apply/save. Use CAM's **Configure** button to open the picker.

## Features

- Exact Grok Bot 3D "working" animation: extruded 3D rounded bodies, 3D projected capsule eyes, expression morphs (neutral, surprised, inspecting, calm), blinks, and all 6 official working clips.
- All **25 Grok Bot shapes**: hex, star, blob, pebble, bean, egg, squircle, tablet, capsule, cylinder, gem, crystal, wedge, shield, dome, arch, cloud, teardrop, leaf, square, sparkle, clover, flower, heart, house.
- All **12 colors**: white, blue, red, orange, yellow, green, cyan, violet, magenta, brown, gray, black.
- **Up to 9 visitor bots**, each with its own shape and color.
- **6 visitor behaviors**: front pass, back pass, walk up and back out the same way, walk up and chat then leave another way, quick curved loop with a hop, and (with 2+ visitors) a 2–3 bot background consultation huddle.
- **Configure UI** (`?config=1` or CAM's Configure button): pick the main bot and visitors, "Fill with Grok Bots", "Randomize", saved automatically, copyable share URL, **Open in NZXT CAM** and **Copy Grok Bot Setup Prompt** buttons.
- Pure black background, full-bleed 640×640 on the Kraken with no controls.
- Optimized for NZXT CAM: capped at CAM's target frame rate (30 fps default), 1x pixel ratio inside CAM, opaque canvas.

![Configurator](config-preview.png)

## URL parameters

Base URL: `https://drazine.github.io/grokbot-nzxt-display/`

| Parameter | Example | What it does |
| --- | --- | --- |
| `main` | `main=hex:white` | Main bot `shape:color` |
| `visitors` | `visitors=star:blue,heart:red` | Up to 9 visitors, comma-separated `shape:color` (empty = none) |
| `config=1` | `?config=1` | Open the configurator in a browser |
| `kraken=0` | `?kraken=0` | Configurator (added by NZXT CAM's Configure button) |
| `kraken=1` | `?kraken=1` | Full-screen display (default) |
| `t` | `t=12.5` | Freeze at a time in seconds (screenshots) |
| `forceBehavior` | `forceBehavior=consult` | Force `front`, `back`, `peek`, `chat`, `loop` or `consult` (testing) |

Example:

```
https://drazine.github.io/grokbot-nzxt-display/?main=hex:white&visitors=star:blue,heart:red,cloud:violet
```

## Hosting your own copy

It's one static file. Fork this repo, enable GitHub Pages on `main` / root, and use your own `https://<username>.github.io/grokbot-nzxt-display/` URL. The `.nojekyll` file keeps Pages from processing the files.

Not affiliated with NZXT or xAI.
