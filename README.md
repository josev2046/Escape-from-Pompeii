# 🌋 Escape from Pompeii (8-Bit Arcade Prototype)

A self-contained, retro 8-bit HTML5 Canvas arcade runner set during the catastrophic eruption of Mount Vesuvius in AD 79, as fathomed by my amazing 9yo son.

---

## 📜 The Story

**Pompeii, AD 79.**

After centuries of dormancy, Mount Vesuvius has violently awakened. A towering column of ash, pumice, and volcanic lightning blocks out the sky over the Bay of Naples, while rivers of molten magma tear down the mountainside towards the city walls.

As a Roman citizen caught on the *Via Marina*, your only hope of survival lies at the harbour. Sprint past crumbling villas, aqueduct arches, and burning street braziers, dodge falling basalt boulders and magma fireballs, leap over bubbling lava fissures, and gather golden *denarii* before boarding the waiting Roman trireme galley to sail to safety.

---

## 🎮 How to Play

### Objective
Survive the 360-metre dash from the foot of Mount Vesuvius to the harbour pier and board the Roman trireme before running out of hearts.

### Controls

| Action | Keyboard | Touch / On-Screen |
| :--- | :--- | :--- |
| **Sprint Left** | `Left Arrow` (`◄`) or `A` | Hold `◄` button |
| **Sprint Right** | `Right Arrow` (`►`) or `D` | Hold `►` button |
| **Jump** | `Spacebar`, `Up Arrow`, or `W` | Tap `JUMP ▲` button |
| **Start / Retry** | `Spacebar` or `Enter` | Tap the screen or `JUMP ▲` |

### Gameplay Mechanics & Tips
* **Watch the Ground Shadows:** Incoming basalt rocks and magma fireballs cast a pulsing red target shadow on the cobblestones where they are about to strike. Use `◄` and `►` to weave out of the impact zone.
* **Mind Your Step:** Jump over rolling volcanic boulders and bubbling lava fissures along the road.
* **Collect Golden Denarii:** Grabbing spinning gold coins awards **+100 points** each.
* **Survive with Hearts Intact:** You start with **3 hearts**. Every surviving heart at the harbour grants a **+250-point** survival bonus.
* **Responsive Platforming:** Includes *coyote time* (allowing jumps a fraction of a second after stepping off a ledge), jump input buffering, and variable jump height depending on how long you hold the `Spacebar`.

---

## ✨ Features

* **Zero Dependencies & Single-File Architecture:** Entirely self-contained in `escape_from_pompeii.html` with no external scripts, asset folders, or build steps required.
* **Authentic 8-Bit Aesthetics:** Low-resolution (`480 × 270`) pixel-art canvas scaled crisply using `image-rendering: pixelated`, custom pixel-matrix sprite animations, dithered sky gradients, and a toggleable **CRT scanline filter** (`📺 CRT: ON/OFF`).
* **Synthesised Chiptune Audio:** Procedural Web Audio API soundtrack and sound effects (jump sweeps, coin chimes, volcanic rumbles, and victory fanfares) with an instant mute toggle (`🔊 SFX: ON/OFF`).

---

## 🚀 Getting Started

1. **Clone or download** this repository to your local machine.
2. Open `escape_from_pompeii.html` directly in any modern web browser (Chrome, Firefox, Edge, or Safari).
3. Press **Spacebar** (or tap the screen) to start running!

*(Optional)* To serve it locally via a simple HTTP server:
```bash
python3 -m http.server 8000
```
Then visit `http://localhost:8000/escape_from_pompeii.html` in your browser.
