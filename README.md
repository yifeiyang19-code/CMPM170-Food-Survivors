# Food Survivors

**UCSC CMPM 170 · Team 24**  
Two two-minute experiments in a shared top-down survival arena.

## Play online

The project uses a self-contained HTML5 Canvas page at [index.html](index.html). After enabling GitHub Pages for `main` / root, play at: https://yifeiyang19-code.github.io/CMPM170-Food-Survivors/

To play locally, open `index.html` in a desktop browser. No dependencies or build step required.

Choose a trial on the home screen. The direct links are [P1](https://yifeiyang19-code.github.io/CMPM170-Food-Survivors/?mode=p1) and [P2](https://yifeiyang19-code.github.io/CMPM170-Food-Survivors/?mode=p2). In the current build, each trial ends after two minutes or when the chef runs out of health.

## Final Showcase · Kitchen Skills

[Open the showcase](https://yifeiyang19-code.github.io/CMPM170-Food-Survivors/?mode=final). The final iteration builds on P2. The selected skill card and its arena guide are highlighted together, and each guide shows that skill's own cooldown state. The test asks whether players read the guides and reposition to line up enemies. Move with WASD or arrows, aim with the mouse, press E or left-click to throw the fork, and press Q to use the cyclone. The knife sweeps automatically.

After each session, record which guide the player followed, a concrete example of whether they moved to line up a fork throw, and why they used the cyclone. Save the JSON beside those observations for the final playtest report.

Both Kitchen Skills modes use a 1.35-second Knife Sweep cooldown, a 3.5-second Flying Fork cooldown, and a 7.5-second Whisk Cyclone. The cyclone's 3-second telemetry sample falls during its active window.

## P1 · Aim or Auto-fire

### Controls

- **WASD / Arrow keys:** move
- **Mouse:** aim
- **Hold left mouse button / Space:** shoot in Manual mode
- **M / Tab:** toggle between Manual and Auto-fire
- **Start / Restart button:** begin a new two-minute playtest

Manual mode shoots faster and deals more damage but requires aiming. Auto-fire targets the nearest enemy without player input, but shoots slower and deals less damage.

### Research question

**When and why will players switch between precision aiming and movement-focused auto-fire?**

The modes intentionally differ in power and control. These are starting hypotheses for testing, **not established balance**. Record whether players switch naturally, and whether they can identify the mode and its cost/benefits.

### Playtesting procedure

1. Brief players on movement, shooting, and the toggle; do not prescribe a preferred strategy.
2. Have them play a session (up to two minutes).
3. Export JSON results at the end. Note mode time, switches, shots, hits, kills, and damage taken.
4. Ask when they switched and why, which mode seemed more useful, and whether the HUD was clear.
5. Summarize surprising results and changes for the next prototype.

## P2 · Kitchen Skills

**Research question:** How do skill shapes affect where players move, how they face, how they group enemies, and when they cast?

Move with WASD or the arrow keys. Move the mouse over the arena to aim independently while moving. Before the first mouse movement, the last movement direction supplies facing. The arrow, 120° sector, 500 × 26 px lane, and 55 px ring preview skill coverage. Hover over a skill card to highlight its targets when ready. All three skills start ready. Knife Sweep fires automatically when a living enemy is in the sector. Click inside the arena or use the listed keys or touch buttons to cast the other skills. Cooldowns begin on cast.

| Control | Skill | Effect | Cooldown |
| --- | --- | --- | --- |
| Auto | Knife Sweep | Deals 1 damage to each enemy whose center is inside the 120° forward sector with a 175 px radius. P2 enemies have 2 HP. | 1.35 s |
| E / Left click / Fork touch button | Flying Fork | Travels 500 px with a launch burst that eases to 620 px/s. The tip pierces enemy centers in its 26 px wide path, briefly slows on impact, and plays a flash and sound. | 3.5 s |
| Q / Whisk touch button | Whisk Cyclone | Moves with the chef for 7.5 s, expanding from a 55 px to a 135 px radius over the first 5 s. Clears enemies and grants contact immunity. Movement speed rises gradually by up to 30% and resets when the cyclone ends. | 15 s |

Both trials start at 50 HP. Regular enemy spawns speed up from about one every 0.95 seconds to one every 0.34 seconds. Additional waves of 3 to 14 enemies begin at 0:08 and arrive every 10 seconds. Up to 64 enemies can be active in P1 and 58 in P2. Enemy speed is 75% of the original, contact damage is 4/5/6 HP by enemy type, and damage grants 1.2 seconds of contact protection.

P2 uses skill-only combat. At the end, download the mode-labeled JSON for per-skill counts and each cast's position, facing, enemy count, kills, and follow-up pressure. P1 exports per-fire-mode statistics and switch events. New exports include the build version, starting HP, encounter settings, and P2 cast aim source to support comparisons across updates.

See the [playtest plan](docs/PLAYTEST_PLAN.md) for facilitator instructions and telemetry definitions. See the [playtest report](docs/PLAYTEST_REPORT.md) for the full-length QA results and source exports.

## Team

- Lijin Feng — Gameplay Programming; Level Design
- Enming Li — Gameplay Programming; Playtesting
- Yifei Yang — Visual / UI Design; Sound Design

## Design references

**Gauntlet:** top-down movement, combat, and continuous enemy spawning.  
**BurgerTime:** colorful food-themed arcade aesthetics.  
All art included here is simple original placeholder rendering.

## Prototype scope

This is an exploratory gameplay test, not a complete game. Both experiments use one continuous arena, simple enemies, and an end-of-run telemetry summary. Sound and advanced visual polish are intentionally deferred.

