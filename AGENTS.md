# Molduo — notes for agents and contributors

Molduo （墨多） is a personal blog and molecular modeling workbench.
The whole site is one file: `index.html` (HTML/CSS/JS inline).
Live site: https://molduo.rehella.qzz.io

## Run it
Open `index.html` in a browser, or `python3 -m http.server 8000`.
No build step.

## Pages
- 文章 Articles
- 分子工坊 Molecular workshop: hand-drawing molecules, force-field info, MD+DFT pipeline tools
- 对比 Text diff, with browser-local autosave
- 编辑 Markdown real-time editor (KaTeX), with browser-local autosave

## Design rules — keep these
- Pure-white background, serif headlines, lots of whitespace.
- Minimal copy. No filler, no self-narrating demo text, nothing internal-facing:
  every word on the site is written for a visitor.
- No personal name anywhere on the site.
- Limitation notes go behind a circled-? marker, not in body text.
- One element wins per screen; everything else steps back through size,
  weight and spacing.
- View switching is by button, not hash anchors.
- Molecular viewer: front view by default, no +/- zoom marks, reset is an icon.
  Element selector stays minimal; toolbox and force-field info dock below
  the viewer.
- Article covers use four-character idioms or short phrases.

## Before you finish
- Check desktop and mobile widths; no horizontal overflow on mobile.
- Click through every page and tool, not just the home page.
- Keep features intact unless a change was explicitly asked for.
- Do not add server paths, ports, host details or credentials to this repo.
