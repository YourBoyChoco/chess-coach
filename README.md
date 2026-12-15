# Post-Game Chess Coach

A browser app that reviews finished chess.com games with Stockfish. It runs entirely in your browser, so no server is needed.

## Features

- Import recent games from chess.com by username, or paste a PGN.
- Step through the game on a board with best-move arrows.
- "Why is X better?" shows the engine's best line next to the line after your move, with the material balance.
- Practice mode: find the engine's move in your past mistakes.
- Clock stats and opening names, when the PGN includes them.
- Plain-English explanations from an AI service, using your own API key.
- Past reviews saved in your browser.

## Install on your phone

1. Open the GitHub Pages address for this repo in Chrome or Safari.
2. Chrome: menu, then Add to Home screen (or Install app). Safari: Share, then Add to Home Screen.

## AI explanations

Open "AI explanation settings" in the app and paste your API key. The default service is Groq's free tier, with the model `openai/gpt-oss-120b`. Check the provider's current model names and limits, since they change. Your key is saved only in your browser and never goes into this repo.

## Privacy

- Your games and key stay on your device. The only outside calls are to load Stockfish from jsDelivr, to read public games from chess.com, and to the AI service you choose when you ask for an explanation.
- Do not commit an API key to this repo.

## Running locally

Open `index.html` through a local web server (for example, `python3 -m http.server`), since the service worker needs http://localhost or https.
