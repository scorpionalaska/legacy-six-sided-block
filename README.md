# Legacy Six-Sided Blocks (Forge 1.20.1)

Recreates the historical "six-sided" blocks: block variants that, in old Java Edition versions,
had invalid metadata and therefore drew their side texture on all six faces.

## Status: source complete, NOT yet compiled
The environment this was written in could not reach Forge's Maven, Gradle's distribution
server or Mojang's servers, so `./gradlew build` could not run there. No JAR has been
produced. The code has been checked only for JSON/TOML validity, name cross-references and
Java syntax (see BUILD_AND_TEST_RESULTS.md). It has NOT been compiled against Forge 1.20.1.

## Build (needs JDK 17 and internet access)
    ./gradlew build          # Windows: gradlew.bat build
The mod appears at `build/libs/LegacySixSidedBlocks-1.20.1.jar`.
No local setup? Push this folder to a GitHub repository: `.github/workflows/build.yml`
builds the JAR and attaches it to the run as an artifact.

## Install
Put the JAR in `.minecraft/mods/` with Minecraft Forge 1.20.1 (47.x) installed.
Blocks are in the creative tab "Legacy Six-Sided Blocks".

## Implemented blocks
| Block | ID | Notes |
|---|---|---|
| Six-Sided Piston | `legacysixsided:six_sided_piston` | piston side texture on all 6 faces, hardness 1.5, blast resistance 0.5 |
| Six-Sided Sticky Piston | `legacysixsided:six_sided_sticky_piston` | same look/properties as above |
| Six-Sided Hay Bale | `legacysixsided:six_sided_hay_bale` | hay side texture on all 6 faces, hardness 0.5, 80% fall-damage reduction, flammable, hoe-mineable |

Textures are the vanilla `block/piston_side` and `block/hay_block_side`, referenced rather than
copied, so no Mojang assets are redistributed.

## Limitations
* Historically unobtainable in survival (command/glitch only); here they are creative-tab only.
* The original six-sided pistons could crash the game when powered (used for update
  suppression). Not recreated; the blocks are inert.
* Six-sided wood and smooth stone were kept by vanilla, so are not recreated.
* No other six-sided blocks were identified with enough certainty to include.
