# Build and Testing

[Home](Home) · [Status](Status) · [Roadmap](Roadmap)

## Target and reproducibility

The recovered Bloom & Boom dev7-polish39 source targets **Minecraft 1.20.1, Forge 47.4.23, Java 17 and ForgeGradle 6**. Earlier native QA used Gradle 8.8 and a prepared Minecraft Dev Kit cache. Preserve exact source and artifact hashes when reproducing that workflow.

This GitHub repository currently contains documentation, not the recovered buildable source tree. Do not expect cloning the documentation hub alone to build a mod.

## Build preparation

1. Restore the exact source candidate into an isolated development directory.
2. Restore the matching Java/Gradle toolchain and verified Forge/Minecraft dependency cache.
3. Set JAVA_HOME and PATH to the intended tools. Confirm actual versions before compiling.
4. If using the existing split cache, verify each part, reassemble in numeric order, then verify the complete archive before extracting.
5. Use a separate QA game directory and test worlds so accepted artifacts and normal saves remain untouched.

```sh
java -version
gradle --version
gradle --offline --no-daemon clean build
```

An offline build needs populated dependencies; the flag does not fetch missing tools or libraries. Use the project wrapper only after its matching files have been restored and verified. Save the complete build output and the resulting JAR checksum.

## Real Minecraft QA

The recovered source includes a real Forge QA harness with deterministic world setup and native-render commands, including:

```text
/creeperella qa family
/creeperella qa charged_family
/creeperella qa cats tail_wag
/creeperella qa cats knead
/creeperella qa clear
```

These legacy command/registry names are compatibility identifiers; the official mod display name is **Bloom & Boom**. Check the exact candidate harness documentation for all supported commands.

Run both the dedicated server and client. Verify entity family membership, normal/charged appearance, movement and animations, transformations, bonding/treats, Fuse Whistle actions, reusable blasts/reformation, and save/reload behavior. Check logs and clean shutdown, not only a successful window launch.

## Screenshots and evidence

Use **actual in-game captures** with the candidate version and scenario recorded. Keep a consistent camera/FOV/resolution for comparisons and show the complete action where animation behavior matters. Generated artwork or standalone model renders are not native gameplay screenshots.

Offline resource and fixture tests are useful regression checks, but cannot establish full registry remapping, world loading, NBT migration or gameplay parity. Report each check as passed, failed, blocked or not run.

## Current recovery status

Java 17, Gradle 8.8, Forge-cache archives and native Linux support packages have been located in the existing Dev Kit collection. Materialization, cache verification and the fresh candidate build are being completed. Historical PASS receipts are not a fresh PASS for dev7.

[Corresponding repository build notes](https://github.com/Herbertofury/Bloom-and-Boom/blob/main/docs/BUILD-AND-TESTING.md)
