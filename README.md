# Hyperbot

**A shared project hub for the AstroBot port and the Kyty int21 emulator fork.**

Hyperbot brings the two codebases and their development history together in one place. It is the project overview and integration point; the actual source code remains in its respective repositories so that each project can keep its own history, upstream relationship, and release cadence.

## Repositories

| Component | Repository | Purpose |
|---|---|---|
| **KytyInt22** | [lukibubi123-create/KytyInt22](https://github.com/lukibubi123-create/KytyInt22) | Kyty emulator fork. The `int21` branch is the current integration target for the AstroBot-related work and the Vulkan/ReBAR changes. |
| **pcportastrobot** | [lukibubi123-create/pcportastrobot](https://github.com/lukibubi123-create/pcportastrobot) | AstroBot PC port fork. Its AstroHybrid branch is the source/reference for the port-side changes and adaptations. |

## Development branches

### Kyty

- **[int21](https://github.com/lukibubi123-create/KytyInt22/tree/int21)** — current integrated Kyty work branch. Based on the pinned Kyty int21 source line, with the adapted AstroBot changes and the ReBAR-aware staging allocation work.
- [main](https://github.com/lukibubi123-create/KytyInt22/tree/main) — the separate int22 development line; it is not the int21 integration branch.
- [perf/rebar-upload-ring-u70](https://github.com/lukibubi123-create/KytyInt22/tree/perf/rebar-upload-ring-u70) — ReBAR implementation/reference branch, including the readback and upload-ring experiments.

### AstroBot

- **[astrohybrid-1.2.33](https://github.com/lukibubi123-create/pcportastrobot/tree/astrohybrid-1.2.33)** — AstroHybrid port branch used as the reference for the adapted changes.

## Technical direction

The current Kyty int21 integration combines the adapted AstroBot-side changes with targeted Vulkan memory-placement optimizations:

- **Eager readback staging** stays in host-cached host-visible memory (system memory on a discrete-GPU setup).
- **Side readback staging** prefers device-local, host-visible memory when available (ReBAR/BAR-visible VRAM), with a host-memory fallback.
- **Upload staging ring** likewise prefers device-local, host-visible memory, with a host-memory fallback.

The intent is to match memory placement to the access pattern rather than moving every staging allocation into VRAM. The ReBAR work is a targeted optimization, not a claim that every workload will benefit equally.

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
- Do not delete the patch history until the direct-source build has been verified.

---

*Hyperbot is an integration hub and documentation entry point. It does not currently combine the two source trees into a monorepo or pin them as Git submodules.*
