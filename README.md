# Scattergories (private web version)

A phone-first version of the category word game for playing with friends. Everything is one file: `public/index.html`.

## What works today (v0.3)
- **With friends, same room:** everyone types the same game code and gets the same letter and categories each round. Each phone keeps its own score.
- **Solo vs computer:** 1–3 bots at Easy / Normal / Sharp. Matching answers cancel out, with spelling-tolerant matching.
- **Your own cards:** paste categories from your own box, 12 per list.
- Built-in categories and bot word banks are original.

## Run it locally
```
npm run serve      # http://localhost:8000
```

## Put it online (hosting only, same features)
1. Create a Firebase project. Copy `.firebaserc.example` to `.firebaserc` and put your project ID in it.
2. `npm i -g firebase-tools && firebase login && firebase deploy`

## Make it a real online game
Open this folder in Claude Code on your Mac and paste the prompt from `CLAUDE-CODE-PROMPT.md`.
