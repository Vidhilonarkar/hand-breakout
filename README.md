# Hand Breakout

A Breakout game you control with your hand. No keyboard, no mouse: move your index finger to steer the paddle and pinch to launch. Real-time hand tracking runs entirely in your browser.

**Live demo:** https://hand-breakout-ud53.vercel.app

![Demo](demo.gif)

## How to play

| Action | Gesture |
|---|---|
| Move paddle | Move your index fingertip left and right |
| Launch ball | Pinch thumb and index finger together |
| Restart after game over or win | Pinch |

No camera? Click **Play with mouse instead** on the loading screen.

## Tech stack

- **TensorFlow.js** for running the model in the browser
- **MediaPipe Hands** (via `@tensorflow-models/hand-pose-detection`) for 21-point hand landmark detection
- **HTML5 Canvas** for rendering and the game loop
- **WebRTC `getUserMedia`** for webcam access
- **Vercel** for HTTPS hosting (required for camera access)

## How it works

1. **Capture:** the webcam stream feeds the MediaPipe Hands `lite` model, which returns 21 landmarks per frame.
2. **Position control:** landmark 8 (index fingertip) gives the horizontal position. `flipHorizontal: true` mirrors it so movement feels natural.
3. **Calibration:** only the central 70% of the camera frame maps to the full game width, so you never have to reach to the edge of the frame.
4. **Smoothing:** raw landmark data is noisy, so an exponential moving average (`pos = pos * 0.7 + new * 0.3`) removes jitter without adding much lag.
5. **Pinch detection:** the distance between landmarks 4 (thumb tip) and 8 (index tip) is divided by the palm size (landmark 0 to 9). Dividing by palm size makes it work at any distance from the camera. A rising-edge check and cooldown stop it from firing repeatedly.
6. **Decoupled loops:** hand detection and the game loop run separately. Detection only updates a shared `input` object, so rendering stays smooth even when inference is slow.

## Game features

- 40 bricks, 3 lives, scoring
- Ball angle depends on where it hits the paddle
- Speed increases as your score rises
- Loading screen, camera permission error handling, and mouse fallback
- Live skeleton overlay so you can see what the model sees

## Run locally

The camera only works on `localhost` or HTTPS, so serve the file instead of double-clicking it:

```bash
npx serve
```

Then open the URL it prints and allow camera access.

## Design decisions and trade-offs

- **Client-side only:** video never leaves your machine, there are no server costs, and latency is low.
- **`lite` model over `full`:** lower accuracy, but it holds 30+ FPS on laptops without a dedicated GPU.
- **Pinch ratio instead of fixed pixel distance:** stays reliable as the hand moves closer to or further from the camera.

## Known limitations

- Tracking degrades in dim or backlit rooms.
- Tracks one hand only.
- Fast hand movement can briefly lose tracking.

## Roadmap

- [ ] Sound effects
- [ ] Persistent high score
- [ ] Open-palm gesture to pause
- [ ] Split into modules (`main.js`, `tracking.js`, `game.js`) with a Vite build
- [ ] Two-hand multiplayer mode
- [ ] Custom gesture classifier trained on landmark data
- [ ] Fruit Ninja and space shooter modes

## License

MIT
