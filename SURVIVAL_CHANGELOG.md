# Survival Edition Changelog

## V2 — Rocket Fix (Minecraft Java 26.3)

First standalone public Survival Edition release candidate. Builds on the Classic V12 design without replacing that edition.

### Survival Edition mechanics

- Wings remain visible on the local player without an equipped Elytra, hanging in a relaxed position.
- Actual equipped Elytra unfolds the wings; holding one does not count.
- Wing extensions follow gliding and return to the matching resting pose when flight ends.
- Default Elytra model is visually hidden; flight rules and gameplay are unaffected.

### V2 wingbeat animation

- Three broad vertical, synchronised left/right wingbeats per recognised rocket boost.
- Shoulder rotation is genuinely mirrored about the body-longitudinal axis, with subtle matching wrist follow-through.
- Rocket-fix iteration: time-based progression follows entity age, not the number of render callbacks; full three-beat sequence is 54 game ticks (2.7 seconds nominal), with a smooth short ease-in/out and a queue for consecutive boosts.
- Strengthened downward wing movement and wrist follow-through; adjusted socket and shoulder clearances during the boost.
- Added a Creative-mode matching-hand-swing fallback: rockets are not consumed in Creative mode, so holding a rocket and attacking while gliding can also trigger a wingbeat sequence.
- Adventure/Survival detection retains stack-change + matching hand-swing logic. Both hands and the last rocket are supported.
- Standing, walking, sprinting, normal equipped/unequipped and glide poses retain the previous V2 transforms when no boost is active. Feather geometry and textures are unchanged.

## Classic V12

The existing original [Classic V12 release](https://github.com/Corvin4233/raven-wings-reimagined/releases/tag/v12) stays untouched and is not superseded by Survival Edition.
