# Still Chess

Still Chess is a static, local-first chess game published with GitHub Pages. It uses a bundled chess.js rules engine (see `vendor/CHESS_JS_LICENSE.txt`) and needs no install step.

## Playable features

- Legal chess with castling, en passant, check, checkmate, draws and all four promotion choices.
- Play a small minimax bot at three selectable strengths or pass the device between two local players.
- Four real clock presets (1, 3+2, 10+5 and 30 minutes), move history, undo and board orientation.
- Daily mate-in-one puzzle, validated by the chess engine. Completed matches are recorded locally.
- Anime duel with the same once-per-game +20 second clock skill available to each side. Board rules stay classic.
- Create a local profile. XP, coins, stats, character unlocks, equipped looks and board colors persist in local storage.
- Six starting character looks plus six unlockable original vector portraits. Looks change the matching piece accent and can be equipped by piece type.

## Run locally

Open `index.html` from a local static server. For example:

```powershell
python -m http.server 4173
```

Then visit `http://localhost:4173`.

## Publish

The `main` branch deploys automatically through `.github/workflows/pages.yml` to [stillpotatos.github.io/StillChess](https://stillpotatos.github.io/StillChess/).

## Current limits

GitHub Pages serves static files. This edition has no accounts, online matchmaking, multiplayer rooms, server-verified games or synced inventory. Saves are local to the current browser and device. The bot, clock and anime clock skill run client-side.



