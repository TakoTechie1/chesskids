# ♚ ChessKids — სახალისო ჭადრაკი

A free, fun chess web app for kids — built with vanilla HTML/CSS/JS, no dependencies, fully responsive (mobile + desktop), installable as a PWA, and works offline.

🌐 **Live demo:** https://chesskids-sepia.vercel.app

## ✨ Features

- 🌈 Bright, animated home screen with floating chess pieces and clouds
- 👤 Optional name + 14 avatars (no signup, all local)
- 🌍 Bilingual: 🇬🇪 ქართული + 🇬🇧 English (instant toggle)
- 🎯 4 difficulty levels: Beginner (random) → Easy (greedy) → Medium (minimax d=2) → Hard (alpha-beta d=3)
- ♟️ Full chess rules: castling, en passant, promotion, check, checkmate, stalemate
- 🎓 **Tutor mode**: tap a piece to see what it is and how it moves
- ⚠️ **Blunder warnings**: the app asks "are you sure?" before you hang a piece
- 🧩 **5 puzzles**: mate-in-1, back-rank mate, knight fork, two-rook mate, win-the-queen
- 🏅 **12 achievements** + ⭐ stars per level + 🔥 daily streak
- 🔊 Web Audio sound effects (no audio files)
- 🎆 Canvas fireworks on captures, castling, and wins
- 📲 PWA — installable on home screen, works offline (service worker)
- 🎨 Classic black/white chess board with golden frame

## 🚀 Run locally

```bash
# Just open index.html in any browser, or:
npx serve .
```

No build step. No dependencies. One HTML file.

## 📦 Deploy

Drop the folder on Vercel / Netlify / GitHub Pages — done. Already configured for Vercel via `vercel.json`.

```bash
vercel --prod
```

## 📁 Files

- `index.html` — the entire app
- `manifest.json` — PWA manifest
- `sw.js` — service worker (offline cache)
- `icon.svg` — app icon
- `vercel.json` — Vercel routing/headers

## 📝 License

Free for everyone — built with ❤️ for kids learning chess.
