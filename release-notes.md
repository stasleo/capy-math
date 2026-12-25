# Capy Math: release notes

## 1.21.0 (25 Dec 2026)

- **Copy progress for the app:** a new button at the bottom of Parent
  settings copies the games, streak, watermelons, oranges and settings as one
  link. In the Google Play app the parent pastes it under Parent settings →
  Restore progress. If the browser blocks copying, the text is shown to copy
  by hand.
- The link is compressed (about 7,000 characters for 200 games), and nothing
  is sent to a server.
- New texts in all 10 languages.

## 1.20.0 (25 Dec 2026)

- **Mixed exercises first:** "Everything mixed" (+ − × ÷ together) is now the
  first button in the operation row and the choice new players start with
  (before: addition). It is also first in Parent settings.
- Players who already have settings on their device keep their operation.

## 1.19.0 (13 Dec 2026)

- **Grown-ups menu:** the ⚙️ gear (start screen and rest screen) still asks
  the grown-ups sum first, then opens a menu: ⚙️ Parent settings, ✉️ Contact
  us, ℹ️ About the app.
- **About the app:** capybara, name, version and "Web", a short
  description, the contact address capymathapp@gmail.com and a
  "Contact us" button.
- **Contact us:** reason (🐞 Bug, 💡 Idea, 💬 Other), message, up to 4
  pictures with a "no names or faces" warning, and a box "Add system info"
  (off by default; shows exactly what is added: app version and platform,
  screen size, system and browser). "Send" opens the parent's own email app
  with everything filled in; where the device can share files (Chrome on
  Android, Safari on iPhone) the pictures go through the share sheet,
  otherwise the parent attaches them in the email app. The app itself sends
  nothing, so nothing changes for privacy.
- New texts in all 10 languages.

## 1.18.2 (13 Dec 2026)

- **Parent check ("For grown-ups"):** a new kind of sum with squares of 2 to
  5, for example `4² + 4 = 20` or `3² + 5² = 34`, next to the three old kinds.

## 1.18.1 (13 Dec 2026)

- The web app is now called **Capy Math (Web)** on the phone (home screen
  icon, app switcher, browser tab), so it is easy to tell apart from the
  Google Play app. An icon that is already installed may keep the old name
  until it is added to the home screen again.

## 1.18.0 (13 Dec 2026)

UX update after a review of the whole app (mock-ups approved by Stanislav).

- **Quick start:** the start screen fits a phone without scrolling: a summary
  card of the settings with "✎ Change", a big "Let's go!" button and tiles
  for Shop, My mistakes and My results. The settings open in a bottom sheet.
- **Time limits:** 5 choices (∞, 30, 60, 90, 120 s) instead of 10. Old
  choices move to the next longer one (also in the parent settings).
- **Lives are hearts ❤️** (in the game, the settings and the history), so
  they are not mixed up with the oranges you spend in the shop.
- **Game:** progress as 10 segments (green right, red wrong), a bigger
  exercise and capybara.
- **Result:** the orange reward comes first ("🍊 +1 · You have 🍊 N now"),
  4 numbers in one row, "Play again" next to "Menu".
- **Shop:** tapping a thing opens a sheet with a big picture, the capybara
  trying it on, all 14 colours and one button "Buy for 🍊 N". Tapping a worn
  thing again takes it off.
- **Easier to read:** darker grey text and darker green/teal buttons.
- New texts in all 10 languages.

## 1.17.0 (12 Dec 2026)

- **Oranges 🍊:** 1 orange for every finished lesson (10 exercises), with or
  without mistakes ("🍊 +1" on the result screen).
- **Capybara shop 🛍️:** a new screen with a big picture of the capybara's
  room and pool. Clothes come in layers (underwear and vest, tops and
  dresses, trousers and skirts, jackets, socks, shoes) and can all be worn
  together; every piece comes in 14 calm colours that match in families
  (e.g. beige, green and brown). Also hats, glasses and neck things, and 8
  things for the room. Everything costs 1 to 5 oranges.
- **The capybara wears the chosen clothes during the game** (and on the
  result screen; a perfect game still gives the crown).
- **The capybara now has front paws** everywhere: on her tummy (over the
  clothes), and on the water when she sits in the pool. Scenes where she uses her paws hide them.
- **Parent settings:** shop on/off, time in the shop per day (5, 10, 15, 30
  min or no limit; default 15 min), and the number of oranges. When the time
  is up, the capybara is tired and sleeps until tomorrow.
- Texts in all 10 languages. Version jumps to 1.17.0 because 1.16 is used on
  the Google Play version.

## 1.15.0 (28 Nov 2026)

- **Moving progress to the new address.** The old address (github.io) now
  shows a "Capy Math has moved" card. Its button opens the new Cloudflare
  address and carries the saved progress along in the link (history, streak,
  watermelons, settings and parent limits). The new address saves it and says
  "Progress moved ✓". If the new address already has more games, it keeps its
  own. Texts in all 10 languages.
- Version jumps to 1.15.0 because 1.14 is used on the Google Play branch.

## 1.13.2 (28 Nov 2026)

- Wrangler's temporary files are no longer uploaded to Cloudflare.

## 1.13.1 (28 Nov 2026)

- **Hosting moves to Cloudflare.** The app is now deployed from `main` to
  Cloudflare automatically (`wrangler.jsonc`, `.assetsignore`). The app itself
  does not change.

## 1.13.0 (22 Nov 2026)

- **Streak and watermelons are now two separate cards** on the start screen:
  🔥 days in a row on the left, 🍉 magic watermelons and progress on the right.
- **New "My streak" screen:** tap the 🔥 card to see the streak, whether today
  is done, and a calendar of practised days (😊 practised, 🍉 saved, ✕ missed).
  ‹ › buttons show earlier months. Tapping the 🍉 card still shows the
  watermelon tip. New title text in all 10 languages.
- Version jumps from 1.10.0 to 1.13.0 because 1.11 and 1.12 are used on the
  Google Play branch.

## 1.10.0 (22 Nov 2026)

- **Update button:** tap the version at the bottom of the start screen
  ("Capy Math v1.10.0 ↻") to check for a new version. If there is one, the
  app downloads it and restarts; otherwise it says "Latest version ✓" (or
  "No internet" when offline). Texts in all 10 languages.

## 1.9.0 (22 Nov 2026)

- **Six new languages:** German, Spanish, French, Portuguese (Brazilian),
  Ukrainian and Chinese (simplified). These are machine translations.
- The four language buttons are replaced by one 🌐 button that opens a list
  of all 10 languages, sorted by their codes (BY, DE, EN, ES, FR, PL, PT, RU,
  UA, ZH).
- New players start in English (before, the app guessed from the phone
  language). Players who already picked a language keep it.
- Level names no longer get cut off ("Склада…" in Belarusian): if a name does
  not fit, the whole row of level buttons uses a slightly smaller font.

## 1.8.0 (22 Nov 2026)

- **Five difficulty levels** instead of four: 🐣 Beginner (the old Simple),
  🌱 Easy (up to 50, no crossing a ten), 🌿 Medium (up to 100, crossing a
  ten), 🔥 Difficult (up to 200, only the tens carry) and 🌋 Hardcore (up to
  999, any carrying). × and ÷ have their own rules per level; Easy adds ×0,
  Hardcore uses big numbers only with 5, 10, 20 … 100. See spec.md.
- The caption under the levels now explains the level for the chosen
  operation.
- "Show me how" explains ×0, ×100, × and ÷ by 20, 30 … 90, and ÷10 / ÷100.
- Saved settings move over: Simple becomes Beginner; if a parent allowed all
  old levels, all five are allowed.

## 1.7.1 (21 Nov 2026)

- The praise and "oops" words no longer sit in a speech bubble that could be
  cut off at the screen edge; they now pop up as text centred just above the
  capybara's head. On a streak (3, 5, 7, 10 … in a row) the same place shows
  "🔥 N in a row!" instead of the tilted badge, so the two never overlap.

## 1.7.0 (21 Nov 2026)

- **Watermelons are eaten automatically** for each missed day while the
  streak is alive; with none left the streak goes back to 0. The "Save your
  streak" button is gone. The start screen tells when the capybara has eaten.
- **New screens after a lesson:** the result screen now shows only the lesson
  result; then a magic watermelon screen (after 3 perfect lessons in a row)
  and a streak screen with a month calendar (after the first finished lesson
  of the day).
- **Parents can set the number of watermelons.**
- Fixed: text overlapping at the bottom of the parent settings; the
  watermelon tip now appears below the streak card.
- Added `CLAUDE.md` with the rule to share screenshots of new UI.

## 1.6.0 (21 Nov 2026)

- **Parent controls** behind a ⚙️ gear (top right), opened by solving a sum
  that is easy for a grown-up. Parents choose which operations, levels,
  mistake limits and time limits the child may pick.
- **Rest lock:** after 3 wrong answers in a row (the retry round and "My
  mistakes" count too) the app rests for a time the parent picks (Off, 10 min
  to 24 h, default 30 min). The capybara meditates in the lotus pose with a
  countdown. The lock survives reloading the app; a parent can unlock early.
- **Daily streak:** a day counts when at least one exercise is solved. 3
  perfect games in a row (once a day) give a 🍉 magic watermelon, which can be
  fed to the capybara to fill a missed day.
- README shortened; full feature list moved to `spec.md`, history to this file.

## 1.5.0 (21 Nov 2026)

- Capybara animations: 16 "right" scenes (after 3, 5 and 7 in a row and at
  the end of a game) and 13 gentle "mistake" scenes. The clock is paused
  while they play.

## 1.4.1 (21 Nov 2026)

- A wrong answer no longer jumps straight to the next exercise on phones (the
  tap on ✓ also hit the "Next" button that appeared in its place).
- The retry round opens the explanation after the 3rd miss.
- Language button says "BY"; app version shown at the bottom of the start screen.

## Before version numbers (21 Nov 2026)

- **"My mistakes" mode:** the last 10 different wrong answers, 3 tries each.
- **Tricky exercises come back more often** (the "weak" list, about 2 of 10).
- **Belarusian language.**
- **Retry round** for missed exercises at the end of a game; "Show me how"
  keeps the clock paused.
- **Help with mistakes:** explanation of the likely slip, step-by-step
  solution, column calculation and multiplication table.
- Difficulty split into separate settings: level, mistakes allowed, time.
- Anonymous visit counts (GoatCounter).
- First version: + − × ÷ practice with a capybara, history, offline app.
