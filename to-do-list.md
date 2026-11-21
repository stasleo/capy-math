# Capy Math — to-do list

## Next: remember difficult exercises and repeat them more often

Idea (keep it simple, no over-engineering):

1. **Remember** every exercise the child gets wrong in a normal game
   (not in the retry round). Store it in localStorage next to the history,
   e.g. `weak: { "7×8": { op, a, b, misses: 2 } }`.
2. **Repeat more often**: when a new game of 10 exercises is generated,
   each remembered exercise from the same operation and difficulty gets
   about **+20% more chance** to appear (roughly 2 of 10 exercises come
   from the "weak" list, the rest stay random).
3. **Similar exercises too**: also boost neighbours of a weak exercise,
   e.g. for 7×8 → 7×9, 6×8; for 38+7 → 28+7, 38+6 (same carry pattern).
   Easy rule: same operation and one of the numbers is the same or ±1.
4. **Mastered = forgotten**: when the child answers a weak exercise
   correctly **the next time it appears, without a mistake**, remove it
   from the weak list and stop boosting it (and its neighbours).
   If they miss it again, it stays (misses +1).
5. Cap the weak list (e.g. 30 items, oldest dropped) so it never grows forever.
6. Optional later: show the weak list on the history screen ("🧠 Tricky ones"
   already exists and could use it).

## Planned: "Work on my mistakes" mode

A separate mode, next to the normal game, for practising the child's
**last 10 mistakes**, whether or not they have been learned since.

1. **Where:** a new button on the start screen (e.g. "🎯 My mistakes"),
   next to Start. Hidden or disabled when there are no mistakes yet.
2. **Which exercises:** the 10 most recent wrong answers from the history,
   newest first, across all operations and levels (the current
   operation/level settings are ignored). Duplicates count once, so the
   same exercise missed twice doesn't take two places.
   Fewer than 10 mistakes in total → the game is just shorter.
3. **Regardless of "learned":** this mode does not look at the weak list
   from the section above. An exercise stays in "my last 10 mistakes"
   until 10 newer mistakes push it out, even if it was later answered right.
4. **How it plays:** same keypad and "why it's wrong" panel as a normal
   game, order shuffled, but:
   - **no time limit** (the time and mistakes-allowed settings are ignored);
   - **3 attempts per exercise**, so it never becomes endless; "Show me how"
     is offered after each wrong attempt;
   - **after 3 failed attempts the explanation is shown automatically and
     must be looked through** (it opens on its own, the child closes it),
     then the game moves on to the next exercise.
   No separate retry round at the end, since each exercise already gets its retries.
5. **Mistakes made in this mode** are saved like any other (they become
   the newest mistakes). Games show up in history with their own label
   (e.g. "My mistakes").
6. **Data:** history entries currently keep only the text of a wrong
   exercise (`wrongs: [{ q: "7 × 8", a: 56, g: 54 }]`). Also store
   `op`, `a`, `b` so the exercise can be rebuilt without parsing the text;
   for older entries, parse `q`.
7. Texts in EN / RU / PL.

## Planned: Belarusian language

Add Belarusian (BE) next to EN / RU / PL:
- all texts, including the mistake explanations, "Show me how" steps and capybara facts;
- a language button on the start screen;
- pick it automatically when the phone language is Belarusian (`be`);
- date format in history (`be-BY`).

## Maybe later
- Pictures for younger kids (apples, oranges) next to the numbers.
- Round numbers (e.g. 39−10) are still possible on Medium.
- Copyright notice in README ("all rights reserved").
