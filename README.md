# Capy Math 🦫🍊

A small math practice game for kids, with a capybara who cheers you on.
It is one HTML file that runs in any browser and installs as an app on
Android (and iPhone via "Add to Home Screen"). It works offline after the
first visit.

## What it does

**Practice settings** (chosen on the start screen, remembered between visits)

- **Operation:** addition, subtraction, multiplication, division, or a mix of all four.
- **Level:**
  - 🌱 Simple: numbers up to 30
  - 🌿 Medium: up to 50; + and − always step over a ten
  - 🔥 Difficult: up to 100, no easy exercises (round numbers, ±1–2, answers ending in 0, ×2, ×10, ×11)
  - 🌋 Hardcore: up to 200, and × / ÷ always has a two-digit factor
- **Mistakes allowed:** unlimited (∞), 3 (🍊 3), or none (⚡ 0).
- **Time for the whole game:** unlimited, or 30 to 150 seconds. One clock for
  the game, paused while a mistake is being explained.
- A live sample exercise on the start screen shows what the level looks like.

Every game has 10 exercises.

**Help with mistakes**

- After a wrong answer the wrong reply is shown in red and the keypad is replaced by a short explanation of the
  likely slip (forgot to carry, borrowed but kept the tens, subtracted the
  digits the wrong way round, swapped digits, wrong sign, a neighbouring
  times-table fact, ...). The game waits for **Next**.
- **Show me how** opens a step-by-step solution: splitting through a ten,
  tens + ones, ×5 split, division by parts, with a check line. + and − are
  also shown in a column with carries and borrows; × and ÷ show the
  multiplication table with the row and cell highlighted.
- **Retry round:** at the end of a game the missed exercises come back,
  with 3 tries each and "Show me how" after every wrong retry. After the 3rd
  miss the explanation opens by itself.
- **Tricky exercises come back more often:** every exercise missed in a
  normal game is remembered (up to 30). In new games of the same operation
  and level, about 2 of the 10 exercises come from that list or are close
  neighbours of it (7×8 → 6×8, 7×7; 38+7 → 38+6, 39+7). Answering one right
  the next time it shows up takes it off the list.
- **🎯 My mistakes:** a separate game from the start screen with the last 10
  different exercises answered wrong (any operation and level, learned or
  not), in random order. No time limit and no mistake limit; 3 tries per
  exercise with "Show me how" after each wrong one. After the 3rd miss the
  explanation opens by itself and has to be closed before the next exercise.
  No retry round. Its mistakes are saved like any other.

**Capybara animations**

- **Right answers:** after 3, 5 and 7 in a row, and at the end of a game, the
  capybara plays one of 16 short scenes: jumps with a dust puff, a yuzu lands
  on its head, slips into a hot spring, wiggle dance with a twitching tail, a
  bird lands and chirps, throws confetti, puts on sunglasses with a proud nod,
  munches watermelon with hearts, rolls over and gets a star, baby capybaras
  cheer, thumbs up, dances with paws in the air, shakes its bottom, scores a
  football goal, scores in basketball, sits still in yoga.
- **Mistakes:** after every wrong answer, and at the end of a lost game, one
  of 13 gentle scenes (never mocking): tilts its head with a "?", scratches
  its head, its yuzu rolls away and it fetches it, reading glasses, sinks into
  the water up to its eyes, a rain cloud passes and the sun comes out, shrug and
  thumbs up, writes in a notebook, a bird on its head shakes "no", a deep
  breath with puffed cheeks, facepalm, scratches its chin, eyebrows up and a
  head shake. The red answer, explanation, "Show me how" and **Next** work as before.
- Scenes are picked at random; every one plays once before any repeats.
- The game clock is paused while a scene plays (and while the child reads a
  mistake), so animations never eat into the time limit. ✓ can skip a streak
  scene after 1.5 seconds.

**Results and history**

- Result screen with stars, accuracy, time, average time per answer,
  best streak, and a list of the mistakes with the right answers.
- History screen: games played, exercises solved, perfect games,
  accuracy per operation, the most-missed exercises ("🧠 Tricky ones"),
  the exercises still being practised more often ("🔁 Still practising"),
  and the last 60 games. History is kept on the device only (localStorage).

**Other**

- Languages: English, Russian, Polish, Belarusian (button "BY"; picked from the phone language, can be switched).
- The app version is shown in small grey text at the bottom of the start screen
  (`VERSION` in `index.html`; raise it with every change, so it is easy to see
  whether the phone already has the new version).
- Sound effects with an on/off button, animations, capybara facts.
- Anonymous visit counts with [GoatCounter](https://www.goatcounter.com/):
  app launches, installs, game starts and results. No cookies, no
  personal data, no scores are sent.

## Plans

See [to-do-list.md](to-do-list.md).

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app (also works on its own if opened as a file) |
| `manifest.webmanifest` | App name, colours, icons |
| `sw.js` | Offline support (service worker) |
| `icon-*.png`, `apple-touch-icon.png` | App icons |

## Run it

Open `index.html` in a browser. That's it, there is no build step.

To install it as an app, it has to be served from an `https://` address.
GitHub Pages works well:

1. In the repository: **Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, `/ (root)` → Save**.
2. After 1–2 minutes the app is at `https://YOUR-GITHUB-NAME.github.io/capy-math/`.
3. On the phone, open that address in Chrome and tap the purple **Install**
   button in the app (or Chrome menu → "Add to Home screen" / "Install app").
   After that it opens from its own icon and works without internet.

**Updating:** push a new `index.html` to `main`. The installed app picks it
up in the background and shows it on the next launch.
