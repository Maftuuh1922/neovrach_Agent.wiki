# Desktop

Aplikasi desktop Neovarch (Electron + React/TypeScript) untuk Windows x64 dan Linux x86_64. Diturunkan dari Hermes Desktop (lihat [[Architecture]]).

## Membuka

- Dari menu Start / menu aplikasi: **Neovarch Agent**, atau
- `neovarch desktop` di terminal.

Klik **Sesi baru** untuk mulai chat. Saat pertama dibuka, aplikasi memasang core Neovarch sendiri bila belum ada.

## Yang ada di desktop

- **Chat** dengan alat: satu gelembung per giliran agen dengan timeline live, jawaban akhir di bawah, langkah lama dilipat di balik +N langkah. Persetujuan perintah berisiko muncul di dalam chat.
- **Lampiran**: beberapa gambar/berkas dalam satu pesan (maks. 10 lampiran, 25 MB per berkas). Agen bisa mengirim berkas ke chat dengan `send_file`.
- **Stop** membatalkan model, alat, dan proses yang sedang berjalan. **Antrean pesan**: kirim saat agen bekerja, pesan masuk antrean yang bisa diedit atau dihapus.
- **Token monitor**: pemakaian token per hari, sesi, dan model.
- **Diagram** mermaid/svg live dengan toggle Pratinjau | Kode.
- **[[Kantor]]**: kantor agen, termasuk Kantor 3D.
- **Vault Obsidian**: vault Obsidian asli dengan graf tautan.
- **[[Pamerkan]]**: kartu pemakaian yang bisa dibagikan.
- **9Router**: model gratis tanpa API key, pindah otomatis saat model kena batas.

## Pengaturan penting

| Lokasi | Fungsi |
|---|---|
| Pengaturan › Remote / Perangkat | Aktifkan akses remote, QR pemasangan, perangkat terpasang, Tailscale, Relay URL, Jalankan di latar belakang |
| Pengaturan › Agent › Otak agen | Tempest (bawaan) atau legacy |
| Pengaturan › Tentang › Perbarui | Pembaruan di tempat, lihat [[Update]] |

## Jalankan di latar belakang

Pengaturan › Remote › **Jalankan di latar belakang**: gateway tetap berjalan walaupun jendela ditutup; jendela pindah ke ikon tray. **Mulai saat login** membuka Neovarch tersembunyi di tray setiap kali login.

## Cek pembaruan

Sejak 1.4.8 desktop memeriksa pembaruan dari GitHub Releases (senyap, paling sering sekali sehari). Linux (install.sh): Update sekarang lalu mulai ulang; Windows: unduh dan jalankan `setup.exe`.

Sumber: [README.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/README.md), [CHANGELOG.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/CHANGELOG.md), [docs/relay.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/relay.md)
