# Hyperbot

**A shared project hub for the AstroBot port and the Kyty int21 emulator fork.**

Hyperbot brings the two codebases and their development history together in one place. It is the project overview and integration point; the actual source code remains in its respective repositories so that each project can keep its own history, upstream relationship, and release cadence.

## Repositories

| Component | Repository | Purpose |
|---|---|---|
| **KytyInt22** | [lukibubi123-create/KytyInt22](https://github.com/lukibubi123-create/KytyInt22) | Kyty emulator fork. The `int21` branch is the current integration target for the AstroBot-related work and the Vulkan/ReBAR changes. |
| **pcportastrobot** | [lukibubi123-create/pcportastrobot](https://github.com/lukibubi123-create/pcportastrobot) | AstroBot PC port fork. Its AstroHybrid branch is the source/reference for the port-side changes and adaptations. |
| **Original AstroHybrid project** | [imnotsharingmyname/pcportastrobot](https://github.com/imnotsharingmyname/pcportastrobot) | Original project and attribution source for the AstroHybrid 1.2.33 reference line. |

## Development branches

### Kyty

- **[int21](https://github.com/lukibubi123-create/KytyInt22/tree/int21)** — current integrated Kyty work branch. Based on the pinned Kyty int21 source line, with the adapted AstroBot changes and the ReBAR-aware staging allocation work.
- [main](https://github.com/lukibubi123-create/KytyInt22/tree/main) — the separate int22 development line; it is not the int21 integration branch.
- [perf/rebar-upload-ring-u70](https://github.com/lukibubi123-create/KytyInt22/tree/perf/rebar-upload-ring-u70) — ReBAR implementation/reference branch, including the readback and upload-ring experiments.

### AstroBot

- **[astrohybrid-1.2.33](https://github.com/lukibubi123-create/pcportastrobot/tree/astrohybrid-1.2.33)** — AstroHybrid port branch used as the reference for the adapted changes.
- [Original AstroHybrid 1.2.33 source](https://github.com/imnotsharingmyname/pcportastrobot/tree/v1.2.33) — upstream reference for the original patch series and project notices.

## Technical direction

The current Kyty int21 integration combines the adapted AstroBot-side changes with targeted Vulkan memory-placement optimizations:

- **Eager readback staging** stays in host-cached host-visible memory (system memory on a discrete-GPU setup).
- **Side readback staging** prefers device-local, host-visible memory when available (ReBAR/BAR-visible VRAM), with a host-memory fallback.
- **Upload staging ring** likewise prefers device-local, host-visible memory, with a host-memory fallback.

The intent is to match memory placement to the access pattern rather than moving every staging allocation into VRAM. The ReBAR work is a targeted optimization, not a claim that every workload will benefit equally.

## Licensing, provenance and attribution

The Kyty source line carries the **GPL-2.0** license. The original Kyty MIT license notice is also retained in the Kyty repository at `LICENSES/Kyty-MIT.txt`. When redistributing Kyty-derived source or binaries, preserve the applicable license and copyright notices and meet the GPL source-code obligations.

The AstroHybrid 1.2.33 reference repository contains a `NOTICE` file, but no root-level `LICENSE`, `LICENSE.md`, `LICENSE.txt` or `COPYING` file was present at the inspected tag. The notice identifies **imnotsharingmyname** as the copyright holder and asks forks and redistributors of derived source or builds to retain the notice and clearly credit the original repository in their README and release notes.

The attribution request says:

> If you fork, modify, or redistribute builds or source code derived from this project, please retain this notice and clearly credit the original repository (imnotsharingmyname/pcportastrobot) in your README and release notes.

- [Original AstroHybrid NOTICE](https://github.com/imnotsharingmyname/pcportastrobot/blob/v1.2.33/NOTICE)
- [AstroHybrid source provenance and build notes](https://github.com/imnotsharingmyname/pcportastrobot/blob/v1.2.33/Source/README.md)

Hyperbot names and links the original AstroHybrid project here as attribution. The original notice should also be retained in any repository or release package that redistributes AstroHybrid-derived source or builds, and the original project should be credited in downstream release notes.

**Important open item:** the inspected AstroHybrid tag does not state a clear, general-purpose license for the repository's own contributions. The fact that parts of the runtime are based on GPL-2.0 projects does not by itself establish the license of every AstroHybrid-authored change. Permission and licensing for adapting and redistributing those contributions are therefore still to be clarified directly with the AstroHybrid author. Until that is resolved, do not treat the AstroHybrid-specific contributions as independently relicensed or assume that the NOTICE alone grants redistribution rights.

Hyperbot is currently a documentation and integration hub; it does not relicense either project or replace the licenses and notices in the source repositories.

## Build and integration status

The Kyty `int21` branch contains a manual Windows build workflow:

- [Build Kyty Windows DLL (int21)](https://github.com/lukibubi123-create/KytyInt22/actions/workflows/build-kyty-windows-int21.yml)

The workflow currently checks out a pinned upstream Kyty revision and applies the integration patch set before building. **The patch set is therefore still part of the active build process.** It is intended to become an archived migration record only after the build is changed to consume the integrated source directly and that replacement workflow has been verified.

## Patch history

The adapted patch series is useful as provenance: it records how the AstroBot changes were brought onto the selected Kyty base. It should be retained as an archive/reference, not treated as a second source of truth once the integrated source build is in place.

Planned cleanup:

1. Preserve the current working int21 state and record its tested commit.
2. Move the build from replaying the patch series to checking out the integrated Kyty source state.
3. Verify that the replacement build produces the expected working artifact.
4. Only then mark the old patch series as archived and remove it from the active build path.

## Working principles

- Keep AstroBot and Kyty histories independent.
- Record the exact commit of each component used for a tested build.
- Keep integration and compatibility notes here.
- Preserve upstream copyright and license notices.
- Clearly credit the original AstroHybrid repository in downstream documentation and release notes when distributing derived work.
- Do not delete the patch history until the direct-source build has been verified.

---

*Hyperbot is an integration hub and documentation entry point. It does not currently combine the two source trees into a monorepo or pin them as Git submodules.*
