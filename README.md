# Kujang KSU + SUSFS

Self-maintained KernelSU and SUSFS driver source used by Kujang **4.14 / sweet**.
This is **not** a kernel repo — it only holds the driver, patches, and upstream mirrors for diffing.

## Contents of `main`

| Path | Description |
| --- | --- |
| `kernelsu/` | 106-file in-tree driver (unity build `ksu.c`): SUSFS glue (`KSU_SUSFS`, `extension/susfs.c`, inline hook), eight supported managers (KOWX712, midori01, KernelSU-Next, MamboSU, BakaSU, FinaSU, KazeSU, SukiSU), 4.14 compatibility (`kernel_compat.h`, `downstream/`) |
| `susfs/` | `fs/susfs.c`, `susfs.h`, `susfs_def.h` — ported from `simonpunk/susfs4ksu` to 4.14, **v2.4.0** with full uid-filter |
| `patches/` | Four SUSFS glue patches from the `manipvlator/KernelSU` fork (upstream repo is now gone) |
| `README.md` | this file |

FinaSU reporting numbers are intentionally **pinned and not published** here.

## Tracking branches (read-only upstream mirrors)

| Branch | Source | Note |
| --- | --- | --- |
| `track/tiann` | `tiann/KernelSU` @ `fcd6978bf` | 157 files; upstream HEAD is newer but **manager-only**, `kernel/` unchanged |
| `track/finafu` | `LyraVoid/FinaSU` @ `28e15fd48` | 172 files |
| `track/susfs` | `simonpunk/susfs4ksu@kernel-4.14` | 5 files + 2 patches |

Mirrors use the **same paths** as `main` (`kernelsu/`, `susfs/`, `patches/`) so they can be diffed directly.

## Update workflow

1. `git fetch --all && git diff track/tiann..main -- kernelsu/` (also `track/finafu`, `track/susfs`).
2. Manually port only relevant changes into `main`.
3. Compile-test by applying this repo to a Kujang test branch and running the build workflow.
4. Once verified, propagate to the active kernel branches.

## Notes

- `tiann/KernelSU` has no SUSFS glue; FinaSU has glue but only trusts KernelSU + FinaSU; BakaSU is narrower. That is why `main` uses a self-maintained snapshot supporting all eight managers.
- The on-device manual scripts (`kujang-finasu-update.sh`, `kujang-ksu-update.sh`, `kujang-driver-update.sh`) are **unchanged** and still work offline.
- SourceForge uploads are **manual** — no auto-upload in this repo.
- The GKI 6.1 port lives in a separate repo: `Kujang-Kernel/Kujang-6.1`.

## Credits

- **@MasMasBertelur** — contributions and support
- **@slipzsix** — contributions and support
