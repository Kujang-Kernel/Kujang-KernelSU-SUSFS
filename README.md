# Kujang KSU + SUSFS

Sumber mandiri driver **KernelSU** dan **SUSFS** untuk Kujang **4.14 / sweet**.
Ini **bukan** repo kernel — isinya driver, patch, dan mirror upstream untuk keperluan diff.

## Isi `main`

| Path | Isi |
| --- | --- |
| `kernelsu/` | 106 file driver in-tree (unity build `ksu.c`): glue SUSFS (`KSU_SUSFS`, `extension/susfs.c`, inline hook), dukungan 8 manager (KOWX712, midori01, KernelSU-Next, MamboSU, BakaSU, FinaSU, KazeSU, SukiSU), kompatibilitas 4.14 (`kernel_compat.h`, `downstream/`) |
| `susfs/` | `fs/susfs.c`, `susfs.h`, `susfs_def.h` — port `simonpunk/susfs4ksu` ke 4.14, **v2.4.0**, uid-filter penuh |
| `patches/` | 4 patch glue dari fork `manipvlator/KernelSU` (repo aslinya 404) |
| `README.md` | ini |

## Reporting versi (pin, tidak mengikuti rilis otomatis)

```
KSU_VERSION       := 32747
KSU_VERSION_TAG   := v3.3.1
KSU_FINASU_TAG    := v2.4.0
KSU_FINASU_OFFSET := 700        # 32747 + 700 = 33447
```

Reporting = **`v2.4.0-33447`**, sengaja "di depan" rilis FinaSU terbaru (`v2.0.0 / 33378`, 10 Des 2026) supaya update APK bisa diabaikan sementara.
Offset manager lain tetap: KSUN 670, BKSU 2575, KAZESU 2410, SUKISU 2350.

## Branch tracking (mirror upstream, read-only)

| Branch | Sumber | Catatan |
| --- | --- | --- |
| `track/tiann` | `tiann/KernelSU` @ `fcd6978bf` | 157 file; HEAD upstream sudah `dc37f2cf4` tapi **manager-only**, `kernel/` tidak berubah |
| `track/finafu` | `LyraVoid/FinaSU` @ `28e15fd48` | 172 file |
| `track/susfs` | `simonpunk/susfs4ksu@kernel-4.14` | 5 file + 2 patch |

Mirror disimpan di path yang sama dengan `main` (`kernelsu/`, `susfs/`, `patches/`) supaya bisa langsung di-`git diff`.

## Alur update

1. `git fetch --all && git diff track/tiann..main -- kernelsu/` (juga `track/finafu`, `track/susfs`).
2. Port manual hanya perubahan yang relevan ke `main`.
3. Compile test: terapkan ke branch uji kernel Kujang, jalankan workflow build.
4. Setelah lolos, propagate ke branch kernel aktif.

## Catatan

- `tiann/KernelSU` tidak punya glue SUSFS; FinaSU punya glue tapi hanya percaya KernelSU + FinaSU; BakaSU lebih sempit. Karena itu `main` memakai snapshot mandiri yang mempertahankan 8 manager.
- Script manual di perangkat (`kujang-finasu-update.sh`, `kujang-ksu-update.sh`, `kujang-driver-update.sh`) **tidak diubah**, tetap jalan offline.
- Upload SourceForge **manual** — tidak ada auto-upload di repo ini.
- Port GKI 6.1 ada di repo terpisah: `Kujang-Kernel/Kujang-6.1`.
