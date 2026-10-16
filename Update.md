# Update

Neovarch bisa memperbarui dirinya sendiri di Windows dan Linux. Ada dua jalur; Neovarch memilih sendiri sesuai cara ia dipasang. Aplikasi HP diperbarui lewat APK rilis (pembaruan di dalam aplikasi sejak 1.4.6).

## Cara memakai

```sh
neovarch update             # perbarui, pasang ulang dependensi, cek ekstra, mulai ulang gateway
neovarch update --check     # hanya cek apakah ada pembaruan
neovarch update --rollback  # instalasi git: kembali ke commit sebelum pembaruan terakhir
neovarch update --json      # keluaran mesin (untuk skrip)
```

Opsi lain: `--no-deps`, `--no-extras`, `--no-restart`.

**Desktop**: Pengaturan ▸ Tentang ▸ kartu **Perbarui dari sumber** ▸ **Perbarui**. Kartu menampilkan tiap langkah (✓ / – / ✗) dan log. Setelah berhasil, **Mulai ulang sekarang**.

## Jalur 1: instalasi git

Untuk core yang jalan dari clone repo ini.

1. Cek perubahan lokal — bila ada berkas terlacak yang berubah, pembaruan **ditolak** (commit atau `git stash` dulu). Detached HEAD dan branch tanpa upstream juga ditolak.
2. `git fetch`.
3. Hanya fast-forward (`git merge --ff-only @{u}`); branch yang diverged ditolak.
4. Pasang ulang dependensi core (`uv pip install -e core` atau `python -m pip install -e core`); `npm install` desktop hanya bila lockfile berubah.
5. Cek ekstra (Obsidian).
6. Mulai ulang gateway.

Bila pemasangan dependensi gagal atau dibatalkan (Ctrl+C), clone di-reset ke commit sebelumnya otomatis.

## Jalur 2: bukan instalasi git

Untuk `install.sh` / `install.ps1`, installer, AppImage, `.deb`, atau pip: rilis terbaru dicek lewat GitHub Releases. Instalasi lewat installer menjalankan ulang installer resmi untuk tag itu (versi lama tetap dipakai bila gagal). AppImage/`.deb`/pip tidak bisa memperbarui dirinya tanpa root, jadi halaman rilis ditampilkan.

## Batasan

- Diuji lewat tes otomatis (git, subprocess, dan jaringan di-mock) di Windows dan Linux.
- macOS tidak punya jalur rilis otomatis.
- Tanpa layanan berbayar: hanya git, GitHub Releases publik, pip/uv, dan npm.

Sumber: [docs/update.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/update.md)
