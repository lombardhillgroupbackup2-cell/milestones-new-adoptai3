# Artificial Intelligence Milestones Website Documentation

## Overview
This project presents a visual website about AI milestones. It includes:
- a sidebar with reference items
- an animated timeline of AI events
- an audio soundtrack control
- a responsive layout for desktop and mobile

## Files
- `index.html`: main website page with embedded CSS and JavaScript.
- `soundtrack3.mp3`: local audio file used by the soundtrack player.
- `README.md`: existing project readme.
- `vercel.json`: deployment configuration file.

## Running the Website Locally
1. Open a terminal in the project folder.
2. Start a simple HTTP server, for example:
   ```powershell
   python -m http.server 8000
   ```
3. Open the browser and visit:
   ```text
   http://127.0.0.1:8000/index.html
   ```

## Key Behaviors
- The page starts with an intro overlay and counter animation.
- Timeline cards move forward in 3D space to create an animated journey.
- The sidebar lists references and allows click highlighting.
- The soundtrack player loads the audio source and plays the track on button press.

## Notes for Developers
- The entire site is self-contained inside `index.html`.
- The CSS uses fixed positioning for the audio control bar.
- `toggleMusic()` handles audio loading, playback, and button state.
- Timeline data is defined in JavaScript and generates cards dynamically.
