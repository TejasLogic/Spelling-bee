# Spelling Bee

A lightweight browser-based spelling practice game. Players can generate a word, listen to its pronunciation, type the spelling, and submit their answer.

## Features
- Random word selection from a built-in vocabulary list.
- Text-to-speech pronunciation using the browser's speech synthesis capability.
- Text input for spelling practice.
- Submit control for checking an answer.
- Simple, focused interface with a bee illustration.

## Tech stack
- HTML
- CSS
- Vanilla JavaScript
- Web Speech API (browser support required)

## Run locally
No installation or build tools are required.

```bash
git clone https://github.com/TejasLogic/Spelling-bee.git
cd Spelling-bee
python -m http.server 8000
```

Open http://localhost:8000/bee.html.

## Files
- `bee.html` — game interface, vocabulary, and game logic.
- `bee.png` — illustration used by the page.

## Browser compatibility
Use a modern browser with JavaScript enabled. Speech output depends on the browser and available system voices.

---
Created by [TejasLogic](https://github.com/TejasLogic).
