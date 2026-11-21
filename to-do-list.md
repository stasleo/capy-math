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

## Maybe later
- Pictures for younger kids (apples, oranges) next to the numbers.
- Round numbers (e.g. 39−10) are still possible on Medium.
- Copyright notice in README ("all rights reserved").
