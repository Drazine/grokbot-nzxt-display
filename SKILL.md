# Grok Bot NZXT Kraken Display — Setup Skill

Use this when a user sends you this repo (or its GitHub Pages link) and wants their NZXT Kraken LCD to show **their own** Grok Bot and teammates.

- Repo: https://github.com/Drazine/grokbot-nzxt-display
- Live display (GitHub Pages): https://drazine.github.io/grokbot-nzxt-display/
- Configurator (in a normal browser): https://drazine.github.io/grokbot-nzxt-display/?config=1

The page is a single static HTML file. It needs no account, no API key, and no server. The bots, shapes and colors are chosen entirely by URL parameters.

## 1. Find the user's own bot and teammates' shapes and colors

Look up the appearance of the user's main Grok Bot and each of their other bots/teammates (whatever bot list, profile, or settings you can read for them). For each one, record its avatar **shape** and **color**.

- Pick the user's main/primary assistant as the **main bot**. If you can't tell which one is primary, use their main assistant, or ask them which bot should be the main one.
- Put the other bots in as **visitors**, up to **9**. If they have more than 9, use the 9 they use most.
- If a bot's shape or color is unknown, or isn't in the lists below, pick the closest valid key. If you can't find any bot info at all, use the default: main `hex:white` with visitor `star:blue`.

### Valid shape keys (25)

`hex`, `star` (6-point star), `blob` (sphere), `pebble`, `bean`, `egg`, `squircle`, `tablet`, `capsule`, `cylinder`, `gem`, `crystal`, `wedge`, `shield`, `dome`, `arch`, `cloud`, `teardrop`, `leaf`, `square`, `sparkle`, `clover`, `flower`, `heart`, `house`

### Valid color keys (12)

| Key | Hex |
| --- | --- |
| `white` | #FFFFFF |
| `blue` | #1084FE |
| `red` | #FF263C |
| `orange` | #FF6700 |
| `yellow` | #FF9800 |
| `green` | #00C972 |
| `cyan` | #00BCA6 |
| `violet` | #9159FE |
| `magenta` | #FF309B |
| `brown` | #936439 |
| `gray` | #777777 |
| `black` | #1E2028 (very dark; hard to see on the black screen, so avoid it unless the user asks) |

## 2. Build the display URL

```
https://drazine.github.io/grokbot-nzxt-display/?main=<shape>:<color>&visitors=<shape1>:<color1>,<shape2>:<color2>,...
```

- `main=<shape>:<color>` — the main bot in the center.
- `visitors=<shape>:<color>,...` — up to 9 visitors, comma-separated. Use `visitors=` (empty) for no visitors.
- With **2 or more visitors**, the background consultation huddles unlock (2 or 3 visitors meet behind the main bot to chat, then walk off).
- Do **not** add `config=1` or `kraken=0` to the display URL; those open the configurator panel instead of the full-screen display.
- Colons may be written as `:` or `%3A`; both work.

Example (main white hex, three visitors):

```
https://drazine.github.io/grokbot-nzxt-display/?main=hex:white&visitors=star:blue,heart:red,cloud:violet
```

If you can open a browser, load the URL once to check it shows the right bots. To open the configurator with the same setup, use the same URL with `&config=1` added.

## 3. Make the one-click NZXT CAM link

Put the display URL (URL-encoded) after `url=`:

```
https://cam-redirect.nzxt.com/action/load-web-integration?url=<URL-encoded display URL>
```

For the example above:

```
https://cam-redirect.nzxt.com/action/load-web-integration?url=https%3A%2F%2Fdrazine.github.io%2Fgrokbot-nzxt-display%2F%3Fmain%3Dhex%3Awhite%26visitors%3Dstar%3Ablue%2Cheart%3Ared%2Ccloud%3Aviolet
```

NZXT CAM Beta uses the same link with `cam-beta-redirect.nzxt.com` instead of `cam-redirect.nzxt.com`.

Give the user the display URL and the one-click link. When they click the one-click link on the PC running NZXT CAM (with a Kraken that has an LCD), CAM opens and loads the display as its web integration.

## 4. Manual NZXT CAM steps (if the one-click link doesn't work)

1. Open **NZXT CAM**.
2. Go to **Lighting** and select the **Kraken**.
3. Set **LCD Display** to **Web Integration**.
4. Choose **Custom Web Integration** and paste the display URL from step 2.
5. Apply/save.

## 5. Changing it later

To change bots, build a new URL with the new `main`/`visitors` values and repeat step 3 or 4 with the new URL. If you can control the PC's browser or NZXT CAM yourself and the user asked you to, you may update the Custom Web Integration URL for them; otherwise just hand them the links.

## Optional URL parameters

| Parameter | Effect |
| --- | --- |
| `main=shape:color` | Main bot |
| `visitors=shape:color,...` | Up to 9 visitors |
| `config=1` or `kraken=0` | Open the configurator (NZXT CAM's Configure button opens `?kraken=0`) |
| `t=<seconds>` | Freeze the animation at a time (for screenshots) |
| `forceBehavior=front|back|peek|chat|loop|consult` | Force one visitor behavior (for testing) |
