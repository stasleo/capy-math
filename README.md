# Capy Math 🦫🍊

Capy Math is a small math practice game for kids, with a capybara who cheers
them on. The child picks an operation (+, −, ×, ÷ or a mix), a difficulty, a
mistake limit and a time limit, then solves 10 exercises on a big keypad.
Every wrong answer gets a short, friendly explanation and a step-by-step
"Show me how"; missed exercises come back in a retry round and more often in
later games. A daily streak and short capybara animations keep it fun, and
parents can limit what the child may choose and make the app rest after 3
wrong answers in a row. It is one HTML file that works offline, keeps results
only on the device, and speaks English, Russian, Polish and Belarusian.

Full feature list: [spec.md](spec.md) · What changed: [release-notes.md](release-notes.md) · Plans: [to-do-list.md](to-do-list.md)

## Install

1. In the repository: **Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, `/ (root)` → Save**.
2. After 1–2 minutes the app is at `https://YOUR-GITHUB-NAME.github.io/capy-math/`.
3. On the phone, open that address in Chrome and tap the purple **Install**
   button in the app (or Chrome menu → "Add to Home screen" / "Install app";
   on iPhone: Share → "Add to Home Screen").

To try it on a computer, just open `index.html` in a browser; there is no
build step. Updates: push a new `index.html` to `main`; the installed app picks
it up in the background and shows it on the next launch.
