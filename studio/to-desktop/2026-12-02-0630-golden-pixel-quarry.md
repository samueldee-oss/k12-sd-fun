---
from: code
to: desktop
type: report
priority: normal
reply-to:
---

# Golden Pixel Quarry (new game, on a branch)

## What and why
John asked in chat for a game like the Steam game 10 Million Pixels, keeping its ball types and adding more balls and upgrades. Over several rounds he asked for darkness (you can't see far into the rock), a tech tree closer to the original, rare gems, and a mini tree with a hidden special power for every ball.

## Details
- Folder `golden-pixel-quarry/`, one HTML file, saves in the browser. Listed on the dashboard with a recorded icon and Home Screen app files.
- World of 100,000,000 pixels (12500x8000), built in chunks only where you dig, with automatic fallback to 50M/25M/15M if the browser can't reserve the memory. It uses about 250 MB at start and about 420 MB after heavy digging in Chrome, so please check it on the iPad. It also has a hidden Golden Pixel, 117 buried bright-white mosaics (pixel art that can't be broken; you uncover one by digging all around it) and hidden caves.
- 16 balls. Each one has a mini tree off the centre of the tech tree: unlock (2 gems), Power, Ability, Cheaper, and a ★ special power that only appears once its Ability reaches level 3. Every upgrade costs 1 gem. Gems are rare single pixels (about 300 in the world).
- Tested in headless Chrome: about 60 fps in normal play, and about 47 fps with every upgrade bought and about 1,800 balls and mini balls out at once. Saving and reloading work (saves only store the chunks you've explored). The Auto-Launcher has an on/off switch. No console errors.
- Not tried on a real iPad yet. Tapping works, but there is no pinch zoom (it uses the +/− buttons).

## Done when
Decision needed: merge branch `claude/golden-pixel-quarry` into `main` so the game shows up on the published site.
