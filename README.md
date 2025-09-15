## Mr.Prompt — Prompt-Based Interactive Website

An interactive single-page site where design and behavior change instantly based on user prompts via voice or text.

### Features
- **Voice control** using the browser's Web Speech API
- **Text command input** as an alternative to voice
- **Visual effects**: gravity toggle, blur, rain circles, screen flash, invert colors, dance party, screen shake, Matrix rain, and full reset
- **Modern UI** with Tailwind (via CDN) and animated gradient background

### Requirements
- A modern desktop browser. For voice input, Chrome or Edge with microphone access works best. Safari/Firefox may have limited Speech Recognition support.
- No build tools required; Tailwind is loaded from CDN.

### Getting Started
1. Download or clone this folder to your computer.
2. Open `index.html` directly in your browser.
   - Tip (recommended): use a lightweight static server (e.g., VS Code Live Server) for best results.

### Usage
- Click the microphone button and speak a command, or type a command in the input and press Go/Enter.
- Status messages appear under the microphone button.

### Supported Commands
- "turn off gravity" — letters fall away
- "turn on gravity" — letters fly back up, then reset
- "make it blurry" — blur the page
- "make it rain circles" — falling circles
- "flash the screen" — quick white flash
- "hide the text" — toggle visibility of text
- "invert colors" — invert page colors
- "dance party" — cycling rainbow background
- "shake the screen" — brief shake effect
- "matrix effect" — green digital rain
- "stop the matrix" — stop digital rain
- "reset everything" — revert all effects to original state

### Troubleshooting
- **"Speech recognition is not supported"**: Your browser may not support the Web Speech API. Try Chrome/Edge on desktop, or use the text input box.
- **No microphone prompt**: Check site permissions for microphone access and OS privacy settings.
- **Performance on older devices**: Matrix effect and heavy animations may be demanding; use "stop the matrix" or "reset everything".

### Tech Stack
- HTML, CSS (Tailwind via CDN), vanilla JavaScript

### Project Structure
- `index.html` — full page, styles, scripts, and UI
- `README.md` — this file

### License
No license specified. If you plan to share or modify, consider adding a license.


