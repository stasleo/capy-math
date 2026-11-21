# Capy Math: release notes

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
