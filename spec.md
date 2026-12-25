# Capy Math: features

The whole app is `index.html`. Version: `VERSION` in `index.html`, shown in
small grey text at the bottom of the start screen (raise it with every change).
Tapping the version checks for an update: it loads `index.html?fresh=…` from
the network (the service worker skips its cache for `?fresh`), compares
`VERSION`, and if it differs puts the new page into the cache and reloads.
Otherwise it shows "Latest version ✓" or "No internet" for 2.5 s.

## Practice settings

The start screen ("quick start") shows, under the streak cards, one summary
card of the chosen settings (operation, level, mistakes ❤️, time ⏱) with
"✎ Change", then the big **Let's go! 🚀** button and a row of tiles: 🛍️ Shop
(🍊 N; hidden when the shop is off), 🎯 My mistakes (N ✗; only when there are
some) and 📒 My results (last result). Everything fits a 390 × 844 phone
without scrolling. Tapping the summary card opens the settings in a bottom
sheet ("Done ✓", a tap outside or the phone's Back button closes it).
Settings are remembered between visits. Options a parent has switched off are
greyed out and cannot be picked.

- **Operation:** a mix of all four (first in the row and the default for new
  players), addition, subtraction, multiplication, or division.
- **Level** (5 levels; harder levels leave out too-easy exercises such as round
  numbers and ±1–2):
  - 🐣 Beginner: + − with numbers up to 30; × ÷ tables of 2, 3, 4, 5 and 10
  - 🌱 Easy: + − up to 50, never crossing a ten (23 + 14, 48 − 25); × ÷ all
    tables with answers up to 50, plus ×0 (about 1 in 10) and ×10
  - 🌿 Medium: + − up to 100, about 7 of 10 cross a ten (47 + 38, 63 − 29);
    × ÷ one-digit tables plus ×10, answers 20 to 100 (no 13 × 6)
  - 🔥 Difficult: + − above 100 and up to 200; the tens may carry into the
    hundreds but the ones never carry or borrow (74 + 72, 148 − 75 yes;
    75 + 76, 143 − 28 no); × ÷ two-digit × one-digit up to 200 with any
    carrying (26 × 4, 168 ÷ 7)
  - 🌋 Hardcore: + − from 200 up to 999, the ones always carry or borrow
    (467 + 285, 803 − 359); × ÷ always by 5, 10, 20, 30 … 90 or 100 with a
    three-digit result (125 × 5, 47 × 20, 7 × 100, 840 ÷ 20)
  - The caption under the levels describes the chosen level for the chosen
    operation (both lines for "Everything mixed").
- **Mistakes allowed:** unlimited (∞), 3 (❤️ 3), or none (⚡ 0). In the game
  the lives are red hearts (oranges are only the shop money).
- **Time for the whole game:** unlimited, 30, 60, 90 or 120 seconds (before
  1.18.0: 30 to 150 every 15 s; an old choice moves to the next longer one,
  e.g. 45 → 60, 150 → 120). One clock for
  the game, paused while a mistake is explained or a capybara scene plays.
- A live sample exercise on the start screen shows what the level looks like.

Every game has 10 exercises.

## Parent controls

- **Grown-ups menu (1.19.0):** the ⚙️ gear opens the grown-ups check, then a
  bottom sheet with ⚙️ Parent settings, ✉️ Contact us and ℹ️ About the app
  (a tap outside or Back closes it).
- **ℹ️ About the app:** capybara, "Capy Math", version and platform, a short
  description, capymathapp@gmail.com, and a
  "✉️ Contact us" button.
- **✉️ Contact us:** reason (🐞 Bug / 💡 Idea / 💬 Other), a message (required),
  up to 4 pictures (thumbnails with ✕; warning "Make sure the pictures show no
  names or faces"), and "Add system info" (off by default; the exact text is
  shown: `Capy Math <version> (<platform>)`, screen size and pixel ratio,
  OS and browser; no ids, no game data). **Send** builds an email to
  capymathapp@gmail.com, subject "Capy Math: Bug/Idea/Other": with pictures
  on a device that can share files it opens the share sheet (address in the
  text), otherwise a `mailto:` link opens the email app and the note asks to
  attach pictures there. Nothing is sent by the app itself and nothing is
  stored; pictures stay in memory only.

- **⚙️ gear** in the top right corner of the start screen (and of the rest
  screen). It opens a "For grown-ups" check: a random sum that is easy for an
  adult but too hard for a young child, for example `(5 × 5 + 2) × 10 − 250`,
  `14 × 6 − 7 × 8` or `(17 + 25) × 4 − 139`, or squares of 2 to 5 such as `4² + 4` or `3² + 5²`. A wrong answer gives a new sum.
- **Allowed options:** the parent switches on or off each operation, level,
  mistake limit and time limit. At least one option of each stays on. The
  child can only pick from what is on; if the child's current choice is
  switched off, the first allowed option is picked instead.
- **Rest after 3 wrong answers in a row:** Off, 10 min, 30 min, 1 h, 3 h, 6 h,
  12 h or 24 h (default 30 min). Wrong answers are counted across the normal
  game, the retry round and "My mistakes", and across games; a right answer
  resets the count. Running out of time does not count. After the 3rd wrong
  answer the child sees the explanation for about 3 seconds, then the app
  shows the rest screen: the capybara sits in the lotus pose, "It's probably
  time to take some rest", and a countdown. The lock is saved, so reloading
  or reopening the app does not end it. The game is saved in history as
  "🧘 rest". A parent can end the rest early with **Unlock now** in the
  parent settings.
- "🎯 My mistakes" is always available (it is not limited by these settings).

## Oranges and the capybara shop

- **Oranges 🍊** are the app's money. The child gets 1 orange for every
  finished lesson (all exercises done), with or without mistakes, in a normal
  game and in "My mistakes". A lesson lost on mistakes or time, or quit,
  gives nothing; the retry round gives nothing extra. With the shop on, the
  result screen shows a reward card "🍊 +1 · You have 🍊 N now" right under
  the stars.
- **Shop tile** (🛍️ Shop 🍊 N) under the Let's go button on the start screen.
  Hidden when the parent switches the shop off.
- **Shop screen:** the capybara's room (tall: 360 × 540, about 1.8 times the
  first version) with a window, a pool, the things she bought and a big
  capybara wearing her clothes; the balance 🍊 and (with a time limit) the
  time left ⏳ m:ss in the header. Three tabs, with group headings:
  - 👕 Clothes, worn in layers (one thing per layer, all layers at once):
    underwear (briefs 1, vest 1); tops and dresses (T-shirt 1, shirt 2,
    sweater 2, dress 3); trousers and skirts (shorts 1, trousers 2, jeans 2,
    skirt 2); jackets (jacket 3, blazer 3, raincoat 3, superhero cape 4);
    socks 1 and shoes (sneakers 2, boots 3). Drawing order: underwear, vest,
    trousers, top, jacket, socks, shoes, so for example briefs + vest +
    shirt + jeans + cap can all be worn together.
  - 🎀 Extras: head (bow 1, party hat 1, cap 2, flower wreath 2, beanie 2,
    top hat 4), glasses (round 1, hearts 2, stars 3), neck (bow tie 1, bead
    necklace 2, scarf 2, medal 4).
  - 🏠 Home: rubber duck 1, ball 1, plant 2, picture 2, rug 2,
    flag garland 3, floor lamp 3, bed 5.
- **Colours:** every piece of clothing, plus the cap, beanie, scarf and bow
  tie, can be any of 14 calm colours: white, cream, beige, camel, brown, sage,
  olive, forest green, sky blue, navy, terracotta, mustard, dusty rose,
  charcoal. They come in families that go together (for example beige, olive,
  forest green and brown). Each thing remembers its colour.
- **Buying and wearing (item sheet, 1.18.0):** tapping a thing that is not
  bought opens a bottom sheet: a big picture of it, its group name and price,
  the capybara trying it on, all 14 colours (tapping one changes the picture
  and the try-on) and "Buy for 🍊 N" (with too few oranges the button is grey
  and "You need N more 🍊" is shown). "✕" or a tap outside closes it without
  buying. Tapping a bought thing that is not worn puts it on (replacing the
  thing in the same layer) and opens the sheet with the colours, "✕ Take off"
  and "Done ✓". **Tapping a worn thing again takes it off.** Home things open
  the sheet to buy; bought ones are put in the room or taken away with a tap.
  The child does not set goals: oranges are just collected and spent later.
  Tapping the capybara makes her hop.
- **Clothes in the game:** the capybara in the game screen wears what was
  chosen in the shop. Her own head and eye things win over the streak extras
  (🍊 on the head, glasses, hat, crown); empty slots still get them. In the
  short scenes she keeps her clothes and neck thing. On the result screen she
  wears them too; after a perfect game the crown stays on her head.
- **Front paws:** since 1.17.0 the capybara has two small front paws resting
  on her tummy, drawn over the clothes and neck things. A scene that shows
  its own paws (thumbs up, confetti, …) hides them; in the pool (start
  screen, hot-spring scene) they rest on the water.
- **Time limit:** counted only while the shop screen is open and the app is
  visible, per calendar day. When it runs out the room gets dark, the
  capybara sleeps ("The capybara is tired 😴 · It wants to take a nap. The
  shop opens again tomorrow!") and nothing can be bought until tomorrow.
- **Parent settings → 🛍️ Capybara shop:** On / Off (default On); time in the
  shop per day: 5, 10, 15 (default), 30 min or ∞; the number of oranges with
  − / + buttons. With the shop off, the capybara wears nothing from it, but
  oranges are still collected.
- Oranges, bought things, what she wears and today's shop time are saved with
  the rest of the progress (also moved along by the "Capy Math has moved" link).

## Daily streak and magic watermelon

- A day counts when at least one exercise is answered right (any mode).
- The start screen shows two separate cards side by side:
  - **Streak card** (🔥, wider, with a › arrow): days in a row (today counts
    once done; until then the fire is grey and it says "Solve an exercise
    today!"). Tapping it opens the **My streak** screen.
  - **Watermelon card** (🍉): the number of magic watermelons and the
    progress towards the next one (⭐⭐⭐ n/3, or "🍉 got today"). Tapping it
    shows a tip below the cards explaining the watermelon.
- **My streak** screen (back arrow returns to the start screen): a big 🔥
  with the number of days (grey if today is not done yet), "days in a row!",
  a green "✓ Done today" or orange "Solve an exercise today!" badge, the
  calendar (same marks as on the streak screen after a lesson) with ‹ ›
  buttons to look at earlier months (not before the month of the first
  practice, not after the current month), and how many watermelons are left.
- **Magic watermelon:** 3 perfect normal lessons (10/10, ⭐⭐⭐) in a row give
  one watermelon, at most once a day. A lesson that is not perfect resets the
  count.
- **Watermelons are eaten automatically.** Each day that has passed is checked
  once (when the app is opened or comes back to the screen). A missed day
  right after a practised (or already saved) day uses one watermelon and
  counts as saved. With no watermelon left the streak goes back to 0, and
  later missed days do not use watermelons. When the capybara has eaten, the
  start screen says so and plays the watermelon scene.
- Parents can set how many watermelons the child has (0–99) in the parent
  settings.

## Screens after a lesson

1. **Result** screen: only the lesson result (stars, stats, mistakes).
2. **Magic watermelon** screen, after the 3rd perfect lesson in a row:
   a big watermelon, confetti, what it is for, and how many the child has now.
3. **Streak** screen, after the first finished lesson of the day (perfect or
   not): "🔥 N days in a row!" and a calendar of the current month. Practised
   days show a happy capybara face, missed days saved by a watermelon show 🍉,
   missed days without one show a grey ✕ (days before the first practice and
   future days just show their number). Below: a reminder to come back
   tomorrow and how many watermelons are left.

Result screen layout (1.18.0): capybara, title, stars, the orange reward
card, then 4 numbers in one row (right, mistakes, time, per exercise), "🔥
Best streak: N" (from 3), the mistakes list, and "↻ Play again" next to
"Menu". While more screens follow, it shows **Next** instead; the last screen
has "Play again" and "Menu".

## Help with mistakes

- After a wrong answer the wrong reply is shown in red and the keypad is
  replaced by a short explanation of the likely slip (forgot to carry,
  borrowed but kept the tens, subtracted the digits the wrong way round,
  swapped digits, wrong sign, a neighbouring times-table fact, ...). The game
  waits for **Next**.
- **Show me how** opens a step-by-step solution: splitting through a ten,
  tens + ones, ×5 split, division by parts, with a check line. + and − are
  also shown in a column with carries and borrows; × and ÷ show the
  multiplication table with the row and cell highlighted.
- **Retry round:** at the end of a game the missed exercises come back, with
  3 tries each and "Show me how" after every wrong retry. After the 3rd miss
  the explanation opens by itself.
- **Tricky exercises come back more often:** every exercise missed in a
  normal game is remembered (up to 30, `weak` in storage). In new games of the
  same operation and level, about 2 of the 10 exercises come from that list or
  are close neighbours of it (7×8 → 6×8, 7×7; 38+7 → 38+6, 39+7). Answering
  one right the next time it shows up takes it off the list.
- **🎯 My mistakes:** a separate game from the start screen with the last 10
  different exercises answered wrong (any operation and level), in random
  order. No time limit and no mistake limit; 3 tries per exercise with "Show
  me how" after each wrong one. After the 3rd miss the explanation opens by
  itself and has to be closed before the next exercise. No retry round.

## Capybara animations

- **Right answers:** after 3, 5 and 7 in a row, and at the end of a game, the
  capybara plays one of 16 short scenes (jump with a dust puff, a yuzu lands
  on its head, hot spring, wiggle dance, a bird, confetti, sunglasses,
  watermelon, roll with a star, baby capybaras, thumbs up, dance, bottom
  shake, football goal, basketball, yoga).
- **Mistakes:** after every wrong answer, and at the end of a lost game, one
  of 13 gentle scenes (never mocking): head tilt with "?", head scratch, the
  yuzu rolls away, reading glasses, sinks into the water, a rain cloud passes,
  shrug and thumbs up, notebook, a bird shakes "no", deep breath, facepalm,
  chin scratch, eyebrows up.
- After every answer a short word ("Great job!", "Almost!") pops up as text
  centred just above the capybara's head; on a streak (3, 5, 7, 10, 15 … in a
  row) it says "🔥 N in a row!" instead.
- Scenes are picked at random; every one plays once before any repeats. ✓ can
  skip a streak scene after 1.5 seconds. Code: `SCENES` and `playScene()`.

## Results and history

- Result screen with stars, accuracy, time, average time per answer, best
  streak, and a list of the mistakes with the right answers.
- Game screen: a row of 10 segments instead of a progress bar (green = right,
  red = wrong, orange outline = now; in the retry round and "My mistakes"
  one segment per exercise), a bigger exercise, a bigger capybara.
- History screen: games played, exercises solved, perfect games, accuracy per
  operation, the most-missed exercises ("🧠 Tricky ones"), the exercises still
  being practised more often ("🔁 Still practising"), and the last 60 games.
  "Clear history" keeps the streak, watermelons and parent settings.

## Other

- Languages: Belarusian (BY), German (DE), English (EN), Spanish (ES), French
  (FR), Polish (PL), Portuguese (PT, Brazilian), Russian (RU), Ukrainian (UA)
  and Chinese (ZH, simplified). DE, ES, FR, PT, UA and ZH are machine
  translations. New players start in English; the 🌐 button in the top left
  corner opens a list sorted by these codes, and the choice is remembered.
- Level names that do not fit on their buttons (e.g. Belarusian "Складана" on
  a narrow phone) get a slightly smaller font, the same for the whole row,
  instead of being cut off.
- Sound effects with an on/off button, capybara facts (tap the capybara).
- Moving from the old address: on `*.github.io` a "Capy Math has moved" card
  covers the app; its button opens `https://capy-math.stasleo1987.workers.dev/`
  with the saved data in the link (`#move=…`, not sent to any server). The new
  address saves it unless it already has more games, removes it from the
  address bar and shows "Progress moved ✓" for 4 seconds.
- **Copy progress for the app (1.21.0):** Parent settings → 📲 Capy Math for
  Android → "Copy progress for the app" copies
  `https://capy-math.stasleo1987.workers.dev/#move=z.<data>` (all saved data as
  JSON, gzip, base64url) and shows "Copied ✓" for 3 seconds. Browsers without
  `CompressionStream` copy the longer `#move=<encoded JSON>`. If copying is
  blocked, a window shows the text to copy by hand. Code: `copyProgress(btn)`,
  usable for any button. The web version itself ignores a `z.` link.
- Works offline (service worker `sw.js`) and installs as an app (`manifest.webmanifest`).
  The installed web app is called **Capy Math (Web)** (manifest name, page
  title, iOS home-screen title), so it is easy to tell apart from the Google
  Play app "Capy Math" on the same phone.
- Everything is kept on the device only (localStorage key `capymath.v1`:
  settings, history, weak list, `parent`, `daily` (days, filled, food, perfRow, checked, streakShown), `wrongRow`, `lockUntil`).
- Anonymous visit counts with [GoatCounter](https://www.goatcounter.com/):
  app launches, installs, game starts and results, parent settings opened,
  rest locks, watermelons earned and used. No cookies, no personal data, no
  scores are sent.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole app (also works on its own if opened as a file) |
| `manifest.webmanifest` | App name, colours, icons |
| `sw.js` | Offline support (service worker) |
| `wrangler.jsonc`, `.assetsignore` | Cloudflare hosting: every push to `main` deploys the app; `.md` files and git files are not uploaded |
| `icon-*.png`, `apple-touch-icon.png` | App icons |
