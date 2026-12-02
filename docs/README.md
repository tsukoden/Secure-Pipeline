# 🐿️🍪 The Cookie Heist

A squirrel sees a cookie get locked away in a box, in a room, in a house — behind a moat, a fence, and a very loyal dog. He is going to get that cookie.

**The Cookie Heist** is a little browser game that teaches **defense in depth** by *being* the attacker: work through 8 security layers, one playful mini-game at a time, from the outermost wall all the way to the crown jewels. No code, no timers — just a squirrel with 5 acorns and a grudge.

## Play it

Just open [index.html](index.html) in any browser — or play the hosted version (GitHub Pages link goes here).

**Controls:** arrow keys / WASD to move · mouse click for everything else · SPACE to advance screens

## The 8 layers

| # | In the game | In real security |
|---|------------|------------------|
| 1 | The Moat — hop the lily pads | Network perimeter / edge protection |
| 2 | The Fence — the watchful owl's spotlight | Detection & monitoring (IDS/SIEM) |
| 3 | The Dog — fetch while they nap | Access control & least privilege |
| 4 | The Cookie Room — read the map, pick the door | Network segmentation |
| 5 | The Box — puzzle-box flaps (2 free replays) | Endpoint / host protection |
| 6 | The Lock — star key **and** paw print | Authentication & multi-factor auth |
| 7 | The Foil — unscramble the cookie | Encryption |
| 8 | The Cookie — the final nibble | The crown jewels |

Each layer ends with a storybook debrief card that names the real concept in kid-friendly words.

## Scoring

- 100 base points per layer
- Speed bonus up to 300 (decays 10/sec — **no time limit**, failures just cost bonus)
- 5 acorn lives; a miss costs an acorn and resets the layer
- Final ranks: Snoopy Squirrel → Pantry Pro → Acorn Ace → Cookie Legend

## Tech

One self-contained `index.html` — plain HTML/JS/Canvas, no dependencies, no build step, no assets. Drawn shapes, synthesized sounds, ~1,100 lines of friendly JavaScript.
