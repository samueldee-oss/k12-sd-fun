---
from: code
to: desktop
type: report
priority: normal
reply-to:
---

# Feedback page for friends who play the games

## What and why
Friends who play the games can now leave notes for Sam on one page: https://claude.ai/artifact/TyKDaa5kfTwWUAuoCQXg7y
They pick a game, give 1 to 5 stars, write what was fun and what to change, say what they played on, and give a nickname (first name or made-up name only). Each friend sees only their own notes; Sam sees everyone's, grouped by game with average stars.

## Details
- Linked from `README.md` (top of "Play the games") and a new **★ Feedback** button beside **Save for airplane** on the dashboard (star only on phones narrower than 420px).
- `dashboard/offline-files.json` regenerated so saved iPads show "Update offline games"; it also adds the Golden Pixel Quarry icon that the last update missed.
- Friends must be invited from the page's Share menu and signed in to Claude to send notes.
- Tested: dashboard header screenshotted at 360px and 1000px; the page's storage checked empty and closed to other friends. A real note has not been sent through the form yet.
- Earlier finding: the Whisker Dash on GitHub (61+ worlds) is newer than the 50-world copy Desktop said it put on the PC, so that local copy should not be pushed.

## Done when
Sam sends one test note and sees it in both panels. Later, notes can be summarized into `TESTER_FEEDBACK.md` (Desktop owns that file).
