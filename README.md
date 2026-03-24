<div align="center">

# Reddit Neon Cyberyadix Remix

**Check out the [website](https://theanonymouscrusher.github.io/neon-cyberyadix) for the full preview, install notes, and theme breakdown.**

**Install it from [UserStyles.world](https://userstyles.world/style/27268/reddit-neon-cyberyadix).**

### An extensive neon cyberpunk userstyle for `reddit.com`

Angular panels • token overrides • neon glows • cyber fonts • scanline ambience

<br>

![Version](https://img.shields.io/badge/Version-2026.03.24.1-ff0059?style=for-the-badge)
![Target](https://img.shields.io/badge/Target-reddit.com-08cef1?style=for-the-badge)
![Format](https://img.shields.io/badge/Format-UserCSS-4cffc1?style=for-the-badge)
![Vibe](https://img.shields.io/badge/Vibe-Neon%20Cyberpunk-ffd900?style=for-the-badge)

</div>

---

## Preview

<div align="center">
  <img src="screenshot1.png" width="95%" alt="Reddit Neon Cyberyadix Remix screenshot">
</div>

> Built around Reddit's current web UI.  
> This theme is aimed at `reddit.com` / the current interface, not `old.reddit.com`.

**Current Version:** `2026.03.24.1`

---

## Links

- **Website:** [https://theanonymouscrusher.github.io/neon-cyberyadix](https://theanonymouscrusher.github.io/neon-cyberyadix)
- **Userstyle page:** [https://userstyles.world/style/27268/reddit-neon-cyberyadix](https://userstyles.world/style/27268/reddit-neon-cyberyadix)

---

## Highlights

✔ Aggressive Reddit token overrides for a more complete full-site recolor  
✔ Neon cyberpunk palette with hot pink, cyan, gold, and deep violet surfaces  
✔ Angular clipped panels for cards, buttons, menus, and sidebars  
✔ Orbitron / Oxanium typography for a futuristic UI feel  
✔ Restyled posts, comments, search, tabs, inputs, flairs, dialogs, and tooltips  
✔ Stylized scrollbars, code blocks, tables, quotes, and media frames  
✔ Ambient scanline / glow layering for extra atmosphere  
✔ Quick-edit CSS variables at the top of the file for easy retuning  

---

## Installation

### Stylus / UserStyles.world

1. Install the **Stylus** browser extension.
2. Open the UserStyles.world page:
   - [https://userstyles.world/style/27268/reddit-neon-cyberyadix](https://userstyles.world/style/27268/reddit-neon-cyberyadix)
3. Click **Install**.
4. Reload Reddit if it was already open.

### Manual install

If you want to edit it first:

1. Copy the userstyle source into a new Stylus style.
2. Save it for the domain `reddit.com`.
3. Tweak the variables near the top of the file.
4. Reload Reddit.

---

## What it changes

The theme goes well beyond a simple dark recolor. It touches:

- global Reddit color tokens
- body / wallpaper ambience
- header / subreddit header / search
- sidebars and navigation
- post and comment cards
- buttons, tabs, menus, dialogs, and tooltips
- flairs / badges / voting controls
- text inputs, selects, and contenteditable fields
- code blocks, tables, quotes, and inline code
- media frames and footer surfaces

---

## Quick edit knobs

Most of the personality is controlled right near the top of the file.

```css
--font-ui: "Oxanium Neon", system-ui, "Segoe UI", Roboto, sans-serif;
--font-display: "Orbitron Neon", "Oxanium Neon", system-ui, "Segoe UI", Roboto, sans-serif;

--acc: #ff0059;
--acc2: #4cffc1;

--panel: rgba(30, 8, 33, 0.76);
--panel-strong: rgba(24, 6, 27, 0.90);
--panel-soft: rgba(42, 10, 48, 0.64);

--tx1: #ffb300;
--tx2: #08cef1;
--tx3: #7fa5ff;
--muted: #8f7aa3;

--es: 1.15em;
--es2: 0.65em;
```

If you want the fastest visual edit pass, start with:

- `--acc` for the main neon pink
- `--acc2` for the cyan secondary accent
- `--tx1` / `--tx2` / `--tx3` for text hierarchy
- `--panel` / `--panel-strong` for surface depth
- `--es` / `--es2` for how sharp the clipped corners feel

---

## Notes You Probably Actually Need

### Reddit changes fast

This style is built around Reddit’s current UI structure. If Reddit changes class names, components, or markup, some selectors may need maintenance.

### It is intentionally intense

This is a loud theme. The glow, clipped corners, and scanline treatment are part of the identity, not subtle seasoning.

### External assets exist

The style uses external fonts and image assets. If any of those URLs fail or get blocked, the theme still works, but some of the visual flavor will fall back or disappear.

### Performance can vary

Heavy glow, `clip-path`, `backdrop-filter`, and broad selector coverage can look great, but may hit performance a bit harder on long pages or weaker devices.

---

## Website

The repo website includes:

- a themed landing page
- the screenshot preview
- install instructions
- theme highlights
- customization notes
- a cleaner public-facing presentation for the project

Visit it here:

- [https://theanonymouscrusher.github.io/neon-cyberyadix](https://theanonymouscrusher.github.io/neon-cyberyadix)

---

## Inspiration

- YAD's Cyberyadix look / neon cyberpunk UI language
- [Catpuccin](https://github.com/catppuccin/userstyles/) for actually getting me into userstyles ;)

---

<div align="center">

**Made for people who like loud themes and clean edges**

</div>
