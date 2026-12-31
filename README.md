# Whispers in the Hollow — 3D Horror Story (Three.js)

A self-contained, ~4-minute animated 3D horror story built with Three.js.

## Run
Open `index.html` in a modern browser (Chrome/Edge/Firefox). Click anywhere to start. The animation runs ~230 seconds with cinematic camera moves, fog, flickering lights, and a chase sequence. A "Skip" control jumps to the end.

## Record as video
Clicking to start also begins a MediaRecorder capture of the canvas; when you click "Skip to end" (or the story finishes) the browser downloads `horror-story.webm`. For a 3-4 minute MP4, convert with ffmpeg: `ffmpeg -i horror-story.webm -c:v libx264 horror-story.mp4`.

## Scenes
1. Title / silent forest
2. Approach to the abandoned house
3. Entering — flickering light
4. The doll
5. Close encounter
6. Chase
7. Escape / dawn
8. End title