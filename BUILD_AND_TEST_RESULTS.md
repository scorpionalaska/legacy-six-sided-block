# Build and test results

| Step | Result |
|---|---|
| `./gradlew build` | FAILED to start: sandbox cannot download Gradle (services.gradle.org blocked); Forge/Mojang hosts also unreachable |
| Compilation against Forge 1.20.1 | NOT DONE |
| Automated game tests / in-game run | NOT DONE |
| JSON validity (15 files) | passed |
| mods.toml parses after placeholder substitution | passed |
| Registry name <-> blockstate/model/item/loot/lang cross-check | passed |
| javac syntax pass (JDK 17, no Forge classpath; a deliberately broken control file was flagged) | no syntax errors; remaining errors are unresolved Forge/Minecraft symbols and the @Override errors that cascade from the unresolved `Block` superclass |
| Vanilla texture names (`piston_side`, `hay_block_side`) | not verified locally (no Minecraft assets available) |
| Forge API usage (1.20.1 / 47.x) | written from knowledge of the API, unverified by a compiler |
