# Corvin's Raven Wings • Survival Edition V2

![Raven Wings Survival Edition V2 promotional cover](images/survival-v2/cover.jpg)

*Promotional artwork, AI-assisted and based on the Raven Wings design. Not an in-game capture. The skin, armour and scenery are not included.*

**Elytra-aware, animated 3D wings for Minecraft Java 26.3.** Carry the silhouette of a raven everywhere, but let flight decide how its wings behave.

[**Download Survival Edition V2**](https://github.com/Corvin4233/raven-wings-reimagined/releases/download/survival-v2/Corvins_Raven_Wings_Survival_Edition_V2_Rocket_Fix_26.3.zip) · [Changelog](SURVIVAL_CHANGELOG.md) · [Original Classic V12](https://github.com/Corvin4233/raven-wings-reimagined/releases/tag/v12)

## Flight changes everything

- **No Elytra equipped:** the wings rest loosely, folded downward.
- **Elytra equipped:** the wings extend smoothly. Holding an Elytra in your hand is not enough.
- **Gliding:** the feathers stay spread for flight.
- **Rocket boost:** three broad, coordinated vertical wingbeats. Each trigger has a nominal animation duration of 54 game ticks (2.7 seconds at 20 TPS); successive detected boosts queue another three wingbeats.
- **Creative:** a matching rocket-hand swing can start the same animation without consuming a rocket.
- **Back on the ground:** the wings return to the appropriate equipped or unequipped pose.

The wings are a player-model cosmetic, not an Elytra texture. The vanilla Elytra model is visually hidden; actual flight, requirements, item durability and gameplay stay unchanged. Only the local player receives these cosmetic wings. No armour, skin, shader, custom flight ability or additional gameplay mod is included.

## Appearance in game

![Native test screenshots of the relaxed, spread, gliding and rocket-boost wing poses](images/survival-v2/native-preview.jpg)

*Actual Minecraft Java 26.3 screenshots of the tested rocket-fix animation; shader disabled. The development skin and test scenery are not included.*

[View all native test captures](SURVIVAL_GALLERY.md)

## Installation

Requires Minecraft Java Edition **26.3**, Fabric, Fabric API, [Entity Model Features](https://modrinth.com/mod/entity-model-features) and [Entity Texture Features](https://modrinth.com/mod/entitytexturefeatures). Native testing used EMF 3.3.17 and ETF 7.2.11.

1. Place the ZIP without extracting it in `resourcepacks`.
2. Enable it in Resource Packs, above other player-model packs.
3. **Enable either Survival Edition or Classic V12, never both together.** Disable competing custom capes/player models if they clip.
4. Equip an actual Elytra to extend the wings, glide, then use a firework rocket.

## Known limitations

This resource pack cannot read an actual firework-boost entity event. In Survival it detects a change in rocket stack-count parity and a matching hand swing, including the last rocket. Unusual inventory swaps combined with a swing or multiple consumptions in one rendering sample may be interpreted incorrectly.

Creative mode does not consume rockets, so the pack uses a matching hand swing when a rocket is held. **Attacking while gliding with a rocket in your hand can trigger the animation even without a rocket boost.** Holding a rocket without swinging does not trigger it. Custom armour and shader combinations can alter the apparent clearances; the exact user's hardware and Photon Ultra rendering have not been independently verified.

The original [Classic V12](https://github.com/Corvin4233/raven-wings-reimagined/releases/tag/v12) stays available with its always-open standing pose; it is not replaced by this release.

AI-assisted models, textures and animation with human direction and testing. Free personal non-commercial gameplay to the extent the publisher has the rights to grant this permission; follow the usage notice inside the archive. Feedback welcome through [GitHub Issues](https://github.com/Corvin4233/raven-wings-reimagined/issues).

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
