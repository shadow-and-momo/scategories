# Changelog

## 0.4.0
### Added
- Multiplayer via Firebase: create a room, share an invite link, play on separate devices in real time.
- Lobby: host picks number of bots and skill level; guests join by URL or room code.
- Synced rounds: host rolls the letter/categories; a server-timed countdown runs on every device simultaneously.
- Answer autosave: answers written to Firestore as you type (debounced); reconnecting players resume where they left off.
- Shared scoring screen: host collects all answers after each round; every player can toggle marks live.
- Final standings table with per-round and total scores.
- Bots run on the host's device; bot skill levels: Easy / Normal / Sharp.
- Anonymous auth (no account needed); session persists across reloads.

## 0.3.0
### Added
- Solo mode vs 1–3 computer opponents (Easy / Normal / Sharp), with per-bot word banks and go-to answers.
- "Use my own cards" category source: one category per line, every 12 lines is a list; saved on the device.
### Changed
- Duplicate matching ignores case, spaces, hyphens, leading "the", plurals, "-ed" and small typos (Iced tea = ice tea).
- Normal and Sharp bots answer far more categories.

## 0.1.0
### Added
- Same-room play on separate phones via a shared game code (seeded letter and list), countdown timer, scoring pass, bonus-word option.
