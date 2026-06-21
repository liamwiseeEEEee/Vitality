# Prompt — Add the Vitality Design Lab to a dashboard

This folder (Episode 4) contains a standalone **Vitality Design Lab** — a living style-guide page
(`index.html`) plus its `README.md`. Use the prompt below to drop it into a personal dashboard
like mine.

**How to use:** open your AI coding tool inside your dashboard project, attach the two files in
this folder (`index.html` and `README.md`), then paste everything under the line.

---

I'm adding a **Design Lab** page to my existing personal dashboard. I've attached two files:
`index.html` (the design lab) and `README.md` (what it is + what's held back for Patreon).

**About my dashboard**
- Static HTML / CSS / JS, no framework. Deployed on Vercel. Each section is its own `.html`
  page, linked from a hub/home page and a top bar.
- Dark, editorial theme with a single mint accent, driven entirely by CSS custom properties
  (design tokens) declared in `:root`.

**What I want you to do**
1. Add the design lab as a new page `design-lab.html` (adapt `index.html`). Keep it
   self-contained so it still works when opened directly.
2. Make it read from my dashboard's existing design tokens. If my dashboard already defines
   tokens like `--accent`, `--bg`, `--font-serif`, etc., have the lab use those so it stays in
   visual sync. Where a token is missing, fall back to the value already in the lab's `:root`.
3. Add an entry point: a tile on the hub/bento **and** a link in the top-bar nav, labelled
   **Design Lab**, that opens `design-lab.html`. Match how my other tiles/links are built.
4. Add a "← Back to dashboard" link in the lab's top bar that returns to the hub.
5. Keep the DEMO split exactly as described in the README — the public version shows
   **Color, Type (with the serif toggle), Backgrounds, Components, Posters**; the **copy
   buttons, the Animations tab, and the Tokens reference stay held back** (Patreon). Keep the
   small **DEMO** badge.
6. Keep the signature backdrop, the four fonts (Inter, Newsreader, Instrument Serif, JetBrains
   Mono), the mint accent, and `prefers-reduced-motion` support.
7. Don't break any existing pages, and match my project's existing file naming and structure
   conventions.

**When you're done, tell me:** the new file(s) you created, anything you wired into existing
files, and exactly how to open the Design Lab from the dashboard.
