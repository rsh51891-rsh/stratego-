# Stratego

Classic 40-piece Stratego against a computer opponent, in a single static web page.

- Play: https://rsh51891-rsh.github.io/stratego-/
- iPhone: open the link in Safari, tap Share, then Add to Home Screen. It runs full screen and works offline.

Features: Easy/Medium/Hard AI, a Learning computer player (see below), 1970s-style piece art, ranks numbered 1 (Field Marshal) to 9 (Scout), selectable army colors, optional scout-strike and hidden-winner rules, and three saved setups.

Files: `index.html` (the game), `manifest.webmanifest`, `sw.js` (offline cache), `icon-*.png`.

## Game log and Learning player

- Every game is logged on the device (both setups, every move, result, difficulty, date). Settings → Game log & learning → **Export log** saves it as JSON (share sheet on iPhone).
- Once a day (on launch), finished games from previous days are replayed and folded into a model of your play: rank frequencies per setup square, how often each rank moves, how reliable your "approach a known piece" signals are, and which enemy squares you attack. Older days are weighted down (×0.97 per day). **Analyze now** includes today's games.
- Settings → **Computer player**: *Classic* is the original Easy/Medium/Hard engine, unchanged. *Learning* uses Hard-level search plus the model to infer your hidden pieces, hunt your likely flag squares, and place its own flag away from where you usually attack.
- Data lives in this browser's localStorage (keys `stratego.games`, `stratego.model`); up to 400 games are kept.
