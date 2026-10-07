# Current reference3 build and verification

## Latest reference3 checkpoint — 7 October 2026

**Development preview; exact reference-art fidelity and stable-release readiness remain unaccepted.** Source/JAR/QA bundle delivered privately to the owner. Public redistribution and source-tree import await explicit approval.

### Changes and native inspection
- Mariglow, Verdalia and Nacrella now have curved petal normals, fuller roof flowers, twelve articulated chains, detailed Pie-driven jewel eyes and translucent lantern shells.
- Brighter vanilla-derived panel centers and reference-tinted foliage were retested in daylight and at night. No image generation was used. The requested Pie chest/rig remains intact; Cat assets and animation remain protected.
- Rear inspection prompted three extra roof blossoms. Actual final F2 captures cover the three variants, a rear view, night and charged state; the test world saved and the client exited zero.

### Verified checkpoint
- Java 17 / Gradle 8.8 offline build and reobfuscation: PASS, Minecraft 1.20.1 / Forge 47.4.23.
- Exact JAR: **534,413 bytes**, SHA256 `497dacf8d9db64850b75fb111c362664107d85670a57df041962f631d257b1a2`.
- Exact packaged JAR: dedicated-server startup, ten-family spawn, saved companion loading, world save and exit zero all PASS.
- Eight focused static suites PASS: 25 protected assets, unchanged Cat animation, 712 Pie formula samples, reference eyes/materials, resource graph, companion guards, Cat rest reset and reproducible material finishing.
- All 27 packaged Froglight material PNGs match source; twelve final textures reproduce byte-for-byte from hash-pinned inputs.
- Private bundle: **8,404,572 bytes**, SHA256 `8e5904434c9c1a431415518b909a2cbf293a509eaae824f18244225d0f767bbb`.

### Still open
Denser reference-like flower/foliage shapes, facial proportions and finer details need art acceptance. Existing ambient particles, especially Verdalia's happy-villager particles, differ from the concept sparkle style. Production-client, full gameplay, broader save compatibility, multiplayer and performance acceptance remain open. Official vanilla assets are incomplete in cloud QA; no sound/panorama or FPS claim is made. The public repository still contains documentation, not the recovered source tree or a release JAR.

Minecraft Dev Kit's reference catalog and authority guide are published, and [Validate Skills #60 passed](https://github.com/Herbertofury/Agent-Foundry/actions/runs/37574846858). Catalog/build success does not substitute for visual acceptance.

---

## Historical build notes

> **Latest checkpoint — 7 October 2026:** reference2 has a successful production build, exact-JAR dedicated-server checks, and actual native views of Mariglow, Verdalia and Nacrella, including a repaired charged overlay. Curved petals and Pie-driven eyes are implemented. **Exact reference-art fidelity remains unaccepted.** The source/JAR/QA bundle was delivered privately to the owner; public publication awaits approval. See [current evidence](Status#latest-reference2-checkpoint--7-october-2026). Earlier receipts below are historical; source-tree import and stable release remain open.

# Build and Testing

[Home](Home) · [Status](Status) · [Roadmap](Roadmap)

## Target and reproducibility

The recovered Bloom & Boom dev7-polish39-reference2 source targets **Minecraft 1.20.1, Forge 47.4.23, Java 17 and ForgeGradle 6**. Earlier native QA used Gradle 8.8 and a prepared Minecraft Dev Kit cache. Preserve exact source and artifact hashes when reproducing that workflow.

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

## Current reference2 verification

The **486,850-byte** reference2 JAR, SHA256 `37e7c9514d241b83d2f7c9b8439b107fb6d9e68e9e8097a125c0f680c5271565`, passed build/reobfuscation and exact-JAR dedicated-server startup, ten-family spawn, saved-companion loading, save and exit-zero checks. Actual development-client captures cover all three Froglights, night readability and the charged-overlay repair; the final client also saved and exited zero.

The private development bundle contains source and focused test receipts. All 21 packaged Froglight material images match the tested source. Regression checks preserve Cat assets/animation and existing Pie animation channels. Visual fidelity, more angle/motion coverage, production-client validation, broader gameplay/save compatibility and authenticated multiplayer remain open. The official cloud asset cache remains incomplete; no sound-completeness or performance claim is made.

For fixed-camera Froglight checks, the bundle includes an isolated-world datapack with day/night, per-variant camera and charged/normal presets. Follow its fixture coordinates; FOV44 produces the current close-ups. Source identity, build success, gameplay checks and literal visual acceptance are separate gates.

## Historical recovery checkpoint

The following describes the earlier baseline, before inputfix1, visual1 and reference2; its former pending-client statements are not the current state.

As of **7 October 2026**, the exact recovered source/toolchain and cache have been restored, fresh Java compilation and the Gradle production build/reobfuscation passed, and the branding-corrected candidate is **437,280 bytes**, SHA-256 `a95733e903a4afabe94e097c56724b65cb581b2e6138f73fcad41fefe71346df`. The archive passed integrity inspection and contains 76 classes. Display name and project URL are corrected; legacy registry identity, dependency ranges, credits and license are unchanged.

The exact packaged JAR booted in a separate Forge 47.4.23 / Minecraft 1.20.1 production dedicated server. All ten active family spawns, the legacy Blossom-to-Cherry alias and controlled Cherry Grove/Mushroom Fields ecology checks passed. The production server loaded the saved named charged Cat and its tested tame/sit/owner/bond state from the isolated development QA world. Both server runs saved and shut down cleanly. These focused checks do not certify all save migrations or real-player behavior.

The earlier Linux native-library blocker is being addressed with checksum-verified official LWJGL Linux artifacts and a native desktop launch. Client rendering and gameplay are still **not accepted**. Network-restricted authentication-key retrieval warnings occurred during server testing; authenticated multiplayer was not tested.

**Still required:** native client and production-client testing, genuine in-game screenshots, companion/whistle/transformation interactions, broader save compatibility, resolution of the existing Nacrella protection-hash discrepancy and missing historical Cat-pose fixture, recovered-source import and release publication. See [Status](Status) for the precise evidence boundary. Historical PASS receipts do not establish a fresh dev7 PASS.

[Corresponding repository build notes](https://github.com/Herbertofury/Bloom-and-Boom/blob/main/docs/BUILD-AND-TESTING.md)
