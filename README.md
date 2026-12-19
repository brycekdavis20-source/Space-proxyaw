# FakeStats (Fabric, client-side)

Cosmetic HUD showing custom FPS, ping, CPU and GPU text. Display only: it does not change real
performance or anything sent to servers.

## Setup
1. Install JDK 25.
2. Open gradle.properties and set fabric_api_version / loom_version / minecraft_version from
   https://fabricmc.net/develop (pick your game version).
3. Run `gradle build` (or `./gradlew build` after `gradle wrapper`).
4. Jar is in build/libs/. Drop it in .minecraft/mods with Fabric API.

## In game
/fake toggle
/fake fps 900
/fake ping 5
/fake cpu AMD Ryzen 9 9950X3D
/fake gpu NVIDIA GeForce RTX 5090
/fake pos 6 6
Settings are saved to config/fakestats.json (also controls jitter and color).
