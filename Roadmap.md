# Bloom & Boom roadmap

[Home](Home) · [Status](Status) · [Build and Testing](Build-and-Testing)

**Priority 1: get the latest legitimate Bloom & Boom candidate working in Minecraft.** New variants follow that milestone.

## 1. Restore and validate the latest build

- [ ] Materialize and verify the existing Java 17 / Gradle 8.8 / Forge 47.4.23 Dev Kit inputs.
- [ ] Build the exact dev7-polish39 source candidate and fix actual compiler/runtime failures.
- [ ] Launch the dedicated server and native client through the established QA workflow.
- [ ] Recheck the existing family, transformations, Demolition Buddies, Fuse Whistle, reusable blasts and save/reload behavior.
- [ ] Record the tested source identity, JAR checksum, logs and clear acceptance results.
- [ ] Capture real in-game screenshots labeled with the tested version.

**Done means:** a reproducible build and usable artifact supported by fresh native gameplay evidence. Historical receipts and static checks alone do not close this milestone.

## 2. Preserve identity and compatibility

- [ ] Use **Bloom & Boom** as the public and in-game display name.
- [ ] Keep legacy internal registry/save identifiers compatible; do not rename them blindly for branding.
- [ ] Preserve the accepted checkpoint until its replacement passes the relevant checks.

## 3. Cow Creeper family

Requested by the project owner on 6 October 2026. **Planned, not implemented.**

| Variant | Direction |
| --- | --- |
| **Mooboom** | Base Cow Creeper and starting point for the family |
| **Dairy Dynamite** | Dynamite-themed variant with a matching dynamite-themed explosion |
| **Bovinova** | Purple nova-themed variant with a matching purple nova-themed explosion |

- [ ] Design and implement Mooboom after the working-build milestone.
- [ ] Add Dairy Dynamite appearance and explosion behavior.
- [ ] Add Bovinova appearance and explosion behavior.
- [ ] Add the appropriate assets, localization and integration with the established variant/burst architecture.
- [ ] Validate normal/charged presentation, gameplay, performance and compatibility in Minecraft.

Specific stats, progression, drops and spawn rules remain design decisions; they have not been approved merely by naming these variants.

## 4. Continue the established expansion roadmap

- [ ] Extend ReBloom lifecycle/progression on top of existing companion and reformation behavior.
- [ ] Complete the relevant Shroomboom/Froglight family work without regressing established content.
- [ ] Improve release automation only after a reproducible native-tested baseline exists.

## Keep the roadmap honest

Check items off only with the matching build/test evidence. Keep the [repository roadmap](https://github.com/Herbertofury/Bloom-and-Boom/blob/main/docs/ROADMAP.md), issues and wiki aligned as milestones change.
