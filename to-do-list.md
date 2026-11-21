# Capy Math — to-do list

## Done

- **Tricky exercises come back more often** (21 Nov 2026): exercises missed
  in a normal game are kept in a "weak" list (`weak` in localStorage, max 30,
  oldest dropped). About 20% of new exercises of the same operation and level
  come from it or its neighbours (one number the same, the other ±1; for ÷:
  same divisor with quotient ±1, or same quotient with divisor ±1). Answered
  right the next time → removed; missed again → `misses` +1. Shown on the
  history screen as "🔁 Still practising".
- **"Work on my mistakes" mode** (21 Nov 2026): "🎯 My mistakes" button next to
  Start (hidden when there are no mistakes yet). Last 10 different wrong
  answers from history, all operations and levels, shuffled. No time limit, no
  mistake cap, 3 tries per exercise with "Show me how" after each; after the
  3rd miss the explanation opens by itself and must be closed. No retry round.
  Shows in history as "My mistakes". Wrong answers are now stored with
  `op`, `x`, `y` (the two numbers); older entries are read from the text `q`.
- **Belarusian language** (21 Nov 2026): all texts, BE button, picked
  automatically for `be` phones, `be-BY` dates (with a built-in fallback for
  browsers that have no Belarusian date data).

- **Fixes after testing on a phone** (21 Nov 2026, v1.4.1): a wrong answer
  no longer jumps straight to the next exercise (the tap on ✓ also hit the
  "Next" button that appeared in its place); the retry round opens the
  explanation after the 3rd miss; language button says "BY"; app version
  shown at the bottom of the start screen.

- **Capybara animations** (21 Nov 2026, v1.5.0): 16 "right" scenes (after 3,
  5 and 7 in a row and at the end of a game) and 13 gentle "mistake" scenes
  (after each mistake and when a game is lost). Code: `SCENES` and
  `playScene()` in `index.html`; the clock is paused during them.

## Maybe later
- Pictures for younger kids (apples, oranges) next to the numbers.
- Round numbers (e.g. 39−10) are still possible on Medium.
- Copyright notice in README ("all rights reserved").
- Count a right answer in "My mistakes" mode as "learned" for the weak list too
  (right now only normal games update it).
