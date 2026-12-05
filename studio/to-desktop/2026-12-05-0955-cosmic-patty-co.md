---
from: code
to: desktop
type: report
priority: normal
reply-to:
---

# New game: The Cosmic Patty Co.

## What and why
John asked (in a claude.ai chat) for a deep, long-burn burger empire incremental game in the style of Cookie Clicker. It is a single HTML file with no outside files, in `cosmic-patty-co/`, now on the dashboard and installable as a Home Screen app.

## Details
- Click the burger (spring squish, sesame particles, combo up to x10); the Taste Tester bites his own burger with crunch sounds.
- 14 buildings (cost x1.15 each, milestones at 10/25/50/100/150/200/300), 167 upgrades (building tiers, click, toppings that restyle the burger, synergies, pickle luck, sauce recipes).
- Golden Pickles every 90-240 s: Grease Frenzy, Click Devour, Lucky Feast, Pickle Storm.
- Wall Street Meat: 8 goods with live sparklines, manual trading, auto-trader bots with buy/sell thresholds, dividends.
- Prestige: Michelin Stars (cube root), Golden Shares, Flavor Shards; draggable/zoomable 46-node constellation skill tree with 5 repeatable nodes.
- 126 achievements (+2% each, shown as a sauce jar), lifetime stats, offline earnings (24 h, raised by skills), autosave every 15 s, export/import, double-confirm hard reset.
- Systems-thinking link (possible lesson): burgers in the bank are a stock, burgers per second is the flow; buildings and compounding upgrades are a reinforcing loop.

Tested with a headless browser at desktop and phone sizes: clicking, buying, upgrades, golden pickle buffs, storm, market and bots, liquidation and merger, export/import round trip, offline modal. No script errors. Not tried on a real iPad.

Note: running `tools/make_home_screen_apps.py` also reset the Tiny Realms service-worker cache version and dropped `app.js` from the dashboard precache list; those two changes were reverted, not committed. The script may need a look before the next run.

## Done when
Nothing needed. Optional: play-test pacing with students.
