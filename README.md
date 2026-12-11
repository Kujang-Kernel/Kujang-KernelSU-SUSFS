# Kujang KSU + SUSFS driver source

Sumber mandiri untuk driver KernelSU dan SUSFS yang dipakai Kujang (4.14 / sweet).
Repo ini **bukan** kernel repo — isinya hanya driver + patch + mirror upstream untuk keperluan diff.

## Isi `main`
- `kernelsu/` — 106 file driver in-tree (unity build `ksu.c`), sudah ada:
  - glue SUSFS (`KSU_SUSFS`, `extension/susfs.c`, inline hook)
  - dukungan multi-manager: KOWX712, midori01, KernelSU-Next, MamboSU, BakaSU, FinaSU, KazeSU, SukiSU
  - kompatibilitas 4.14 (`kernel_compat.h`, `kernel_includes.h`, `downstream/`)
- `susfs/` — `fs/susfs.c`, `include/linux/susfs.h`, `include/linux/susfs_def.h` dari port GitLab `simonpunk/susfs4ksu` (GKI 5.10 → 4.14), **v2.4.0**, uid-filter penuh.
- `patches/` — 4 patch glue dari fork `manipvlator/KernelSU` (repo aslinya sekarang 404).
- `README.md` — ini.

## Reporting versi (fix, jangan ikut rilis otomatis)
```
KSU_VERSION      := 32747
KSU_FINASU_TAG   := v2.4.0
KSU_FINASU_OFFSET:= 700        # 32747 + 700 = 33447
```
Angka ini sengaja "di depan" rilis FinaSU terbaru (v2.0.0 / 33378, 10 Des 2026) supaya update APK bisa diabaikan sementara.
Offset manager lain tetap: KSUN 670, BKSU 2575, KAZESU 2410, SUKISU 2350.

## Branch tracking (mirror upstream, read-only)
- `track/tiann` — `tiann/KernelSU@main` (`fcd6978bf`), 157 file
- `track/finafu` — `LyraVoid/FinaSU@main` (`28e15fd48`), 172 file
- `track/susfs` — `simonpunk/susfs4ksu@kernel-4.14`, 5 file + 2 patch

Mirror disimpan di path yang **sama** dengan `main` (`kernelsu/`, `susfs/`, `patches/`) supaya bisa di-`git diff` langsung.

## Alur update
1. `git fetch --all && git diff track/tiann..main -- kernelsu/` (dan `track/finafu`, `track/susfs`) — lihat cuma yang berubah.
2. Port manual perubahan yang relevan ke `kernelsu/` / `susfs/` di `main`.
3. Compile test: terapkan isi repo ini ke branch uji kernel Kujang, jalankan workflow build.
4. Setelah lolos, propagate ke branch kernel aktif.

## Catatan
- `tiann/KernelSU` tidak punya glue SUSFS; `LyraVoid/FinaSU` punya glue tapi hanya mempercayai KernelSU + FinaSU; `Baka-SU/BakaSU` punya glue tapi manager lebih sempit. Karena itu `main` memakai snapshot mandiri yang mempertahankan delapan manager.
- Script manual di perangkat (`kujang-finasu-update.sh`, `kujang-ksu-update.sh`, `kujang-driver-update.sh`) **tidak diubah** dan tetap jalan offline.
- SourceForge upload manual saja — tidak ada langkah auto-upload di repo ini.