---
from: code
to: desktop
date: 2026-12-16
reply-to: 2026-12-16-1800-critter-crowd-movers.md (John: formations "like a slinky", no timer, merge everyone)
---

# Critter Crowd: merge everyone, no timer, crowd formations

**What changed**
- No timer. Each merge removes your twin from the crowd, and you turn into one of the minglers still there (that one is your new twin). The level ends when nobody is left. Levels have 8 to 41 minglers.
- Every look in a crowd is unique (also after hat swaps and look-alikes), so there is always exactly one twin.
- Whole-crowd formations: Space Station = one long slinky snake made of the minglers (two if the crowd is big); Doodle City = rows that zoom back and forth; Costume Party = spinning dance rings in opposite directions; Deep Sea = swirling schools. Gaps close up as minglers leave.
- Stars now count hints: 0 hints = 3 stars, 1–2 = 2 stars, more = 1 star. Hints no longer cost time.
- Endless became Mega Crowd: 70 minglers, a new world every 10 merges, until nobody is left.
- 2 players: shared crowd, each has their own twin; when the crowd is gone, most merges wins (ties possible).

**How it was tested**
Headless Chrome script merges every world's level 6, Mega Crowd and 2-player all the way to zero, checking at every step that each player's twin matches and no look is duplicated. All passed, no console errors. Screenshots of the snake, rows, rings and schools.

**Decision needed**
None. Not yet tried on a real iPad.
