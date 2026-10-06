# Project status

[Home](Home) · [Roadmap](Roadmap) · [Build and Testing](Build-and-Testing)

**Reviewed 6 October 2026. Highest priority: a working latest Bloom & Boom build, tested inside Minecraft.**

## Repository versus recovered project

This repository began as a new documentation hub. The recovered Creeperella development source is not yet imported, and this repository has no public release JAR. Historical checkpoints and source documentation are evidence of project history, not a fresh test pass for a changed candidate.

| Layer | Current evidence |
| --- | --- |
| Historical lineage | Creeperella 1.5.x and 1.6.0 development checkpoints; preserve accepted artifacts |
| Latest recovered source candidate | 1.6.0-dev7-polish39; Minecraft 1.20.1, Forge 47.4.23, Java 17 |
| Recent offline work | Source/resource review and a small fixture-tested resource-audit patch; still under review |
| Current build and native gameplay | Candidate JAR inspected; production gameplay remains unverified. See Build and Testing for exact evidence. |
| ReBloom visual experiments | Unbuilt particle helpers, not completed lifecycle gameplay |

## Existing features documented in the recovered source

These are established project features in the source documentation, not newly validated promises for the latest candidate:

- **Creeper family:** Female, Bunny, Bee, Cherry, Boomshroom and Cat. Blossom is retained as a legacy compatibility identity in the documented family.
- **Demolition Buddies:** deterministic treat-based bonding, follow/stay, healing, owner recall and saved companion state.
- **Fuse Whistle:** companion binding, targeted Boom Run, recall and commanded detonation.
- **Reusable blasts:** companion reformation, configurable cooldowns and allied-target protections.
- **Transformations:** item-driven makeovers with documented preservation of names, powered state and companion data.
- **Variant content and presentation:** native models/animation, optional animated 3D spawn eggs, and standalone Cherry-themed powder, TNT, head and painting content.
- **QA infrastructure:** deterministic family/charged-family lineups and Cat action reels driven by the real Forge renderer.

The new ReBloom direction must build on these systems rather than describe all companion behavior as future work. Verify exact current registry membership and Froglight/Shroomboom state against the candidate before a release.

## Current work

1. Recover the actual Dev Kit toolchain, dependency caches and previously used native launch procedure.
2. Build the exact latest candidate and resolve real compiler/runtime failures.
3. Exercise gameplay, client/server separation and save compatibility in Minecraft.
4. Capture **actual in-game screenshots**, labeled with the tested version. Illustrated banners and synthetic renders are not substitutes for gameplay evidence.

Direct recovery update (6 October 2026): official Java 17.0.20.1 and Gradle 8.8 have been downloaded, checksummed and launched successfully in an isolated workspace. The fresh build currently stops resolving the ForgeGradle plugin, before Java compilation; dependency recovery is ongoing. Three existing source-level checks passed: Cat rest reset, Cat behavior contract, and the narrow registry-reference audit (446 references). These are static/pure-state checks, not native gameplay or save-migration proof.

An earlier dev7 JAR was independently inspected (437,288 bytes; SHA-256 `061ff99e83e4ba40782b1c4e3353b03e551b73b58ab1b843b8cfd6d2289d147c`). It retains old display metadata and is not an accepted release. Earlier build/server-start reports and the Linux LWJGL client failure remain report-level evidence until reproduced.

## Acceptance rule

Do not promote a candidate based on a ZIP integrity check, a resource scan, or historical receipts alone. Record the source identity, build command/result, JAR checksum, native launch logs and gameplay/save checks. Keep the prior accepted checkpoint until the replacement passes.

[Repository status document](https://github.com/Herbertofury/Bloom-and-Boom/blob/main/docs/STATUS.md)
