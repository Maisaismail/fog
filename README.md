# FOG MIRROR

A fogged-up bathroom mirror that runs in your browser. Your webcam is the mirror. Breathe at your laptop and fog blooms where your breath lands. Pinch your thumb and index finger together to draw on the fog and show your face through it.

Everything runs locally. No video, audio, or data ever leaves your machine.

## Run it

The camera only works on `https` or `localhost`, so double-clicking `fog.html` won't work.

1. Open this folder in VS Code and install the **Live Server** extension.
2. Right-click `fog.html` → **Open with Live Server**.
3. Click **Start** and allow camera and microphone access.

Or from a terminal in this folder: `python -m http.server 8000`, then open `http://localhost:8000/fog.html` in Chrome.

Use Chrome or Edge. The blur effect doesn't work in Safari. You need an internet connection the first time, because the hand and face tracking models load from a CDN.

## How to use it

| Action | What happens |
| --- | --- |
| Blow at the mic | Fog blooms around your mouth |
| Hold **Space** | Fog up without breathing (good for silent demos) |
| Pinch thumb + index | Draw on the fog; the pen is the glowing star |
| **C** | Reset the fog |
| **D** | Show the debug readout (mic level, noise floor, pinch value) |
| **Esc** | Back to the start screen |

## How it works

Three layers are drawn every frame:

1. **Camera**, mirrored horizontally like a real mirror.
2. **Fog**, a hidden canvas that stores how much fog is at each pixel.
3. **Frost**, the camera frame blurred, brightened and tinted, then masked by the fog canvas with `destination-in`.

Erasing subtracts from the fog canvas with `destination-out`, so it never paints a white smear.

- **Breath detection** listens to the mic with the browser's noise suppression turned off, and compares the level to a slowly adapting noise floor.
- **Mouth tracking** uses MediaPipe Face Detection.
- **Pinch drawing** uses MediaPipe Hands. Pinch distance is divided by hand size, so it works near or far from the camera.

## Tuning

Constants near the top of each section in `fog.html`:

- `BREATH_TRIGGER`, `BREATH_FULL`: lower means more sensitive to breath
- `PINCH_DOWN`, `PINCH_UP`: when the pen goes down and lifts
- `RELEASE_MS`: how long the pinch must stay open before the pen lifts
- `brushRadius`: pen size in pixels

## Built with

Plain HTML, CSS and JavaScript, with no build step and no framework. MediaPipe Hands (`0.4.1675469240`) and Face Detection (`0.4.1646425229`) are pinned to exact versions, because unpinned builds can break.

## Still to do

- Fist wipe to clear a wide area
- Brush size slider
- Save as PNG (**S** key and a shutter button)
