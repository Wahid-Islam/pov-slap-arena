# POV Slap Arena

A first-person-style 3D slap game built with Three.js and your supplied character model.

## Run locally
Keep `index.html` and `colored_bust.glb` in the same folder, then run:

```bash
python -m http.server 8000
```

Open http://localhost:8000. The game uses the Three.js modules from jsDelivr, so an internet connection is required.

## Controls
- Left Slap and Right Slap: slap the opponent and increase the score/combo.
- Restart: reset the counters.
