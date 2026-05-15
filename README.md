# Reptile Interactive Cursor

A vanilla JavaScript canvas animation that spawns a procedurally generated reptile-like creature that follows your mouse cursor using inverse kinematics (IK).

## Demo

Open `index.html` in any modern browser — no build step or dependencies required.

## How It Works

Each time the page loads, a creature is randomly generated with:
- A random number of leg pairs (1–12)
- A proportionally sized body and tail
- A full skeletal structure built from chained `Segment` nodes

The creature chases the mouse using physics-based movement (acceleration, friction, resistance) and each limb uses IK to plant feet naturally as the body moves.

## Core Classes

| Class | Role |
|---|---|
| `Segment` | A single bone — stores position, angle, stiffness, and range of motion |
| `LimbSystem` | Base IK solver; moves a chain of segments toward a target point |
| `LegSystem` | Extends `LimbSystem` with foothold stepping logic |
| `Creature` | The root body node; handles physics, rotation, and drives all systems each frame |

## Preset Modes

The following setups are defined in `script.js` (swap the active call at the bottom to try them):

```js
setupSimple()          // Long snake-like string of 128 segments
setupTentacle()        // Tentacle that reaches toward the mouse
setupLizard(size, legs, tail) // Full reptile with ribs, legs, and tail
setupTestSquid(size, legs)    // Multi-limbed squid/spider creature
```

By default, `setupLizard` runs with randomized parameters on every page load.

## Files

```
index.html   – Minimal HTML shell
script.js    – All animation, physics, and IK logic
```

## Usage

```bash
# Just open in a browser
open index.html
```

Move your mouse around the canvas — the creature will follow.
