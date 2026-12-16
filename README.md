# K12 SD Fun — Multi-Level Systems Thinking Games

A repository of interactive games and teaching materials designed to help K-12 students learn **systems thinking** through hands-on game creation and play.

## 🎯 Overview

This project builds a **multi-level game experience** where each level introduces a core systems-thinking concept using financial metaphors (stocks, flows, feedback loops, delays). The flagship game is **Bank Game**, a Pygame simulation where students manage a bank account, earn interest, and balance spending against income.

**Level progression (planned):**
| Level | Systems Concept | Game / Activity | Unlock Goal |
|-------|-----------------|-----------------|-------------|
| 1 | Stock & Flow | Simple clicker / Pong warm-up | Buy a car |
| 2 | Balancing Loops | Bank Game — saving, spending, interest basics | Buy a sports car |
| 3 | Reinforcing Loops | Bank Game — interest snowball, compound growth | Stabilize account (interest ≥ expenses for 12 months) |
| 4 | Delays & Trade-offs | Bank Game — negotiated rates, garage assets, liquidity split | Achieve self-sustaining liquidity equilibrium |
| 🏁 | Capstone | Combine all concepts | Fill garage without losing liquidity equilibrium |

## 📁 Repository Structure

```
k12-sd-fun/
├── README.md                 # This file
├── LESSONS.md                # Student narrative + teacher lesson plans
├── CLAUDE.md                 # Notes for Claude Code (studio routine)
├── studio/                   # Shared desk for Claude Desktop + Claude Code: status, roadmap, tester feedback, inbox/outbox
├── .gitignore
├── bank_game.py              # Flagship game (Levels 2–4)
├── bank_game_assessment.py   # Stock-flow failure assessment (100% mastery gate)
├── pong/                     # Level 1 warm-up (browser-native)
├── whisker-dash/             # Pixel cat platformer (browser-native, 1–2 players)
├── rulebound/                # Word-rule puzzle game: push words to change the rules (browser-native)
├── capybara-rumble/ sprout-siege/ kitty-and-lotl/ endless-crucible/
│   sensory-overload/ mothwicks-lantern/ prism-sprint/ thistle-king/ rooftop-flow/
│   poirot-pigeon/ banana-slug-arena/ ships-and-villagers/
│   tiny-realms/ bounce-pit/ blade-mosaic/ mochi-star-quest/ slice-flip-3d/
│   blips-climb/ dropper-3d/ ionuts-climb/ spark-burst/ supernova-run/
│   underglow/ cosmic-patty-co/ pal-island/ hypernova-3d/ wanderleaf/ chameleon-hide-seek/
│   brainy-owl/ golden-pixel-quarry/ critter-crowd/
│                             # More browser-native games (one index.html each)
├── experiments/              # Side projects, not part of the curriculum
│   └── snake-blender-mode/
├── K12 sd/                   # System dynamics models (.stmx)
├── dashboard/                # Web dashboard to launch & compare builds
│   ├── index.html
│   ├── styles.css
│   └── web_builds/
├── web_sources/              # Staging area for Pygbag builds
├── tools/
│   ├── build_web_games.ps1   # Build Pygame → Web via Pygbag
│   └── serve_dashboard.ps1   # Local HTTP server for dashboard
└── docs/
    ├── provenance/           # How the games were made: AI session transcripts, code snapshots, timeline
    ├── templates/            # Reusable prompts (SD model to game)
    ├── games/                # Game archive: design + reproduction spec for every browser game
    ├── student/              # (to be added)
    └── teacher/              # (to be added)
```

## 🔗 Play the games (copy these links)

Links assume GitHub Pages is enabled for this repo (Settings → Pages → deploy from `main`, root folder).

**Played a game? Tell me about it:** [feedback form](https://tally.so/r/6DkZQA). No account needed. On the dashboard, the **★** button next to **↗** on each game opens the form with that game already filled in; the **★ Feedback** button at the top opens it blank.

| Game | Link |
|------|------|
| Dashboard (all games, notes) | `https://samueldee-oss.github.io/k12-sd-fun/dashboard/` |
| Pong | `https://samueldee-oss.github.io/k12-sd-fun/pong/index.html` |
| Whisker Dash | `https://samueldee-oss.github.io/k12-sd-fun/whisker-dash/index.html` |
| Rulebound | `https://samueldee-oss.github.io/k12-sd-fun/rulebound/index.html` |
| Capybara Rumble | `https://samueldee-oss.github.io/k12-sd-fun/capybara-rumble/index.html` |
| Sprout Siege | `https://samueldee-oss.github.io/k12-sd-fun/sprout-siege/index.html` |
| Kitty & Lotl | `https://samueldee-oss.github.io/k12-sd-fun/kitty-and-lotl/index.html` |
| Endless Crucible | `https://samueldee-oss.github.io/k12-sd-fun/endless-crucible/index.html` |
| Sensory Overload | `https://samueldee-oss.github.io/k12-sd-fun/sensory-overload/index.html` |
| Mothwick's Lantern | `https://samueldee-oss.github.io/k12-sd-fun/mothwicks-lantern/index.html` |
| Prism Sprint | `https://samueldee-oss.github.io/k12-sd-fun/prism-sprint/index.html` |
| Thistle King | `https://samueldee-oss.github.io/k12-sd-fun/thistle-king/index.html` |
| Rooftop Flow | `https://samueldee-oss.github.io/k12-sd-fun/rooftop-flow/index.html` |
| Poirot the Pigeon | `https://samueldee-oss.github.io/k12-sd-fun/poirot-pigeon/index.html` |
| Banana Slug Arena | `https://samueldee-oss.github.io/k12-sd-fun/banana-slug-arena/index.html` |
| Ships & Villagers | `https://samueldee-oss.github.io/k12-sd-fun/ships-and-villagers/index.html` |
| Tiny Realms | `https://samueldee-oss.github.io/k12-sd-fun/tiny-realms/index.html` |
| Bounce Pit: Skyward | `https://samueldee-oss.github.io/k12-sd-fun/bounce-pit/index.html` |
| Blade Mosaic | `https://samueldee-oss.github.io/k12-sd-fun/blade-mosaic/index.html` |
| Mochi's Star Quest | `https://samueldee-oss.github.io/k12-sd-fun/mochi-star-quest/index.html` |
| Brainy Owl (CogAT Level 7 practice) | `https://samueldee-oss.github.io/k12-sd-fun/brainy-owl/index.html` |
| Golden Pixel Quarry | `https://samueldee-oss.github.io/k12-sd-fun/golden-pixel-quarry/index.html` |
| Critter Crowd | `https://samueldee-oss.github.io/k12-sd-fun/critter-crowd/index.html` |
| Slice Flip 3D | `https://samueldee-oss.github.io/k12-sd-fun/slice-flip-3d/index.html` |
| Only Up: Blip's Climb Home | `https://samueldee-oss.github.io/k12-sd-fun/blips-climb/index.html` |
| Dropper 3D | `https://samueldee-oss.github.io/k12-sd-fun/dropper-3d/index.html` |
| Ionuț's Climb: Through Romania | `https://samueldee-oss.github.io/k12-sd-fun/ionuts-climb/index.html` |
| Spark Burst | `https://samueldee-oss.github.io/k12-sd-fun/spark-burst/index.html` |
| Supernova Run | `https://samueldee-oss.github.io/k12-sd-fun/supernova-run/index.html` |
| Underglow: A Fungal Network Game | `https://samueldee-oss.github.io/k12-sd-fun/underglow/index.html` |
| The Cosmic Patty Co. | `https://samueldee-oss.github.io/k12-sd-fun/cosmic-patty-co/index.html` |
| Pal Island 3D | `https://samueldee-oss.github.io/k12-sd-fun/pal-island/index.html` |
| Hypernova 3D | `https://samueldee-oss.github.io/k12-sd-fun/hypernova-3d/index.html` |
| Wanderleaf | `https://samueldee-oss.github.io/k12-sd-fun/wanderleaf/index.html` |
| Chameleon Hide & Seek | `https://samueldee-oss.github.io/k12-sd-fun/chameleon-hide-seek/index.html` |
| Snake (experiment) | `https://samueldee-oss.github.io/k12-sd-fun/experiments/snake-blender-mode/index.html` |
| Bank Game (Current) | `https://samueldee-oss.github.io/k12-sd-fun/bank-game/index.html` |
| Bank Dynamics | `https://samueldee-oss.github.io/k12-sd-fun/bank-dynamics/index.html` |

The Bank Game's Current version also has a browser version in `bank-game/` (a JavaScript port of `bank_game.py` with the same money model, plus Save, Sell and Pause buttons for touch). `bank-dynamics/` teaches the same model in levels (1 Work: one inflow; 2 Spend: one outflow; 3 Both, easy; 4 Hard Times, low pay; 5 Wheels: the car doubles pay but random repairs add surprise outflows), each with a review sentence from an earlier level, a predict quiz, a month timer and a debrief with the player's own inflow, outflow and balance graphs. Its Free play is the original game. The older copies are Pygame programs whose web builds are not committed (see `.gitignore`), so they only play from the PC server.

### Put a game on the iPad Home Screen

Every browser game above (and the dashboard) can be added to an iPad or iPhone Home Screen as its own app, with its own icon. It opens full screen, without the Safari address bar.

1. Open the game's link in **Safari** (it must be the GitHub Pages link, not a file or `localhost`).
2. Tap **Share** (the square with an arrow), then **Add to Home Screen**, then **Add**.
3. Play it once while online. After that it also opens with no Wi-Fi.

Note: a Home Screen app keeps its own saves, separate from Safari, so progress made in Safari does not carry over.

### Play on an airplane (offline)

1. Add the **dashboard** to the Home Screen (steps above) and open it from there.
2. On Wi-Fi, tap **⬇ Save for airplane**. When it says **✓ Ready for airplane**, every game is saved on the iPad.
3. With no internet, open the dashboard app and play. Bank Game needs internet; Endless Crucible offline uses its recipe book only.

If a game changes, the button says **Update offline games**; tap it on Wi-Fi.

### Icons and adding a game

The dashboard icons are short recordings of each game's real first level, made by `tools/capture_icons.py` (it opens every game in a hidden browser, plays a few seconds, and crops around the action). It writes `dashboard/app-icons/<game>.gif` plus a still `<game>.png` that becomes the Home Screen icon. Whisker Dash, Endless Crucible and Bank Game keep drawn icons from `tools/game_icons.py`. The Poirot icon shows the real Grand Hall search with John's pigeon from Banana Slug Arena, drawn by that game's own code.

To add a game: add a recipe to `tools/capture_icons.py` (how to start level 1 and what to press), a line to `GAMES` in `tools/make_home_screen_apps.py`, and a line to `GAMES` in `dashboard/app.js`. Then run `python tools/capture_icons.py <game>` (needs Playwright: `pip install playwright` then `playwright install chromium`) and `python tools/make_home_screen_apps.py` (needs Pillow). The second script makes each game's `icons/`, `manifest.webmanifest` and `sw.js`, adds the Home Screen tags to its `index.html`, and refreshes `dashboard/offline-files.json` (the list the airplane button downloads).

## 🚀 Quick Start (Desktop)

```bash
# Install dependencies
pip install pygame-ce

# Run the flagship game
python bank_game.py
```

**Controls in Bank Game:**
- **Left-click / Space** — Work (instant deposit)
- **S** — Save (temporarily reduces spending)
- **P** — Pause & open Bank / Dealership
- **I** — Apply current bank offer (while paused)
- **B** — Buy selected car (while paused)
- **Tab** — Cycle car selection (while paused)
- **R** — Reset game
- **Esc** — Quit

## 🌐 Web Deployment (Pygbag)

```powershell
# Build all Pygame games to static web bundles
.\tools\build_web_games.ps1 -InstallPygbag

# Serve the dashboard
.\tools\serve_dashboard.ps1
# Then open http://localhost:8000/dashboard/
```

## 📚 Documentation

- **`LESSONS.md`** — Combined student-friendly narrative ("How this game was built") and structured teacher lesson plans with objectives, discussion prompts, and assessment rubrics.
- **`docs/provenance/`** — The record of how the games were built (start with its `README.md` for the timeline)
- **`docs/games/`** — Design archive: catalog of what makes each game fun, a spec per game (rules, numbers, code map, re-prompt spec) and [how to reproduce them](docs/games/REPRODUCING.md)
- **`docs/templates/sd-model-to-game-prompt.md`** — The prompt that started the Bank Game, for reuse with other models
- **`docs/student/`** — Student-facing guides (to be added)
- **`docs/teacher/`** — Teacher-facing guides, slide decks, answer keys (to be added)

## 🎓 Pedagogical Foundations

The assessment (`bank_game_assessment.py`) is grounded in **stock-flow failure research** (Sterman, Weinhardt, et al.). It presents multiple-choice questions that deliberately trigger the **correlation heuristic** (e.g., "balance drops because deposit-rate graph slopes down, even though deposits > spending"). Students must achieve **100% mastery** to unlock the next level—wrong answers reset the test with an explicit explanation of the misconception.

## 🤝 Contributing

This is an educational research project. Issues and PRs welcome for:
- New levels or game mechanics
- Improved explanations in the assessment
- Teacher resources (slides, worksheets, rubrics)
- Web build stability (Pygbag / iframe integration)

## 📄 License

© 2026 samueldee-oss. **All rights reserved.** You are welcome to play the games through the links above. Please do not copy them, put them on another site, sell them or publish changed versions without permission; to ask, open an issue on this repository. Details, and the parts that belong to other people (three.js, the `.stmx` models in `K12 sd/`), are in [`LICENSE`](LICENSE).

---

*Built with ❤️ for K-12 systems thinking education.*