# Android and Pairing

Aplikasi Android adalah **remote saja**: tanpa agen lokal, tanpa API key, tanpa alat lokal. PC harus menyala.

## Pasang aplikasi

| Langkah | Yang dilakukan |
|---|---|
| **1. Unduh** | Dari [Releases](https://github.com/Maftuuh1922/neovrach_Agent/releases/latest): `neovarch-agent-android-arm64.apk` (kebanyakan HP) atau `neovarch-agent-android-universal.apk` |
| **2. Pasang** | Buka berkasnya, izinkan **install unknown apps**, ketuk **Install** |
| **3. Jaringan** | Pasang [Tailscale](https://tailscale.com/download) di PC dan HP, masuk dengan **akun yang sama**. Tanpa Tailscale tetap jalan di Wi-Fi yang sama. |
| **4. Di PC** | **Pengaturan ▸ Remote / Perangkat** → nyalakan **Aktifkan akses remote** |
| **5. Di HP** | **Pindai QR dari PC**, atau **Masukkan alamat & token** (mis. `192.168.1.5:9319` + token) → **Hubungkan** |

| Tab HP | Fungsi |
|---|---|
| **Chat** | Bicara dengan agen di PC |
| **Tugas** | Tugas (papan Kanban) |
| **Setujui** | Setujui perintah berisiko (juga lewat notifikasi Android) |
| **PC** | Status, ganti atau lupakan PC |

Bahasa: Profil › Bahasa (Bahasa Indonesia, English, atau Ikuti sistem). Sebagian layar masih berbahasa Indonesia.

## Keamanan pemasangan (sejak 1.4.6)

- QR pemasangan **sekali pakai dan berlaku 10 menit**; QR baru muncul otomatis setelah dipindai atau menjelang kedaluwarsa.
- Setiap HP mendapat token sesi sendiri; core hanya menyimpan hash-nya.
- HP yang tidak aktif 30 hari dilepas otomatis (`remote.pairing_idle_days` di `config.yaml`, `0` = tidak pernah).
- Pengaturan › Remote › **Perangkat terpasang** menampilkan Terakhir aktif dan kapan perangkat kedaluwarsa; tombol **Cabut** per HP.
- **Buat token baru** memutus akses LAN semua HP sekaligus. Perlakukan QR seperti password.

## Jalur koneksi HP → PC

Pindai QR **sekali**. Sejak **1.4.7** HP mencoba berurutan:

1. **Tailscale** — alamat Tailscale PC (IP `100.x`, lalu MagicDNS). Jalan dari mana saja: data seluler, Wi-Fi apa pun. (Bila VPN HP mati, LAN dicoba dulu.)
2. **Wi-Fi lokal / LAN** — Wi-Fi yang sama, atau hotspot HP/PC tanpa internet.
3. **Relay** — **hanya** bila kamu mengisi URL relay sendiri.

Bluetooth: pengaturan dan jabat tangan sudah disiapkan, tetapi transportnya belum disertakan.

### Tailscale

| PC | Pasang Tailscale |
|---|---|
| Linux (Debian/Ubuntu/Fedora/…) | `curl -fsSL https://tailscale.com/install.sh \| sh` lalu `sudo tailscale up` |
| Arch / Omarchy | `sudo pacman -S tailscale && sudo systemctl enable --now tailscaled && sudo tailscale up` |
| Windows / macOS | Unduh dari <https://tailscale.com/download>, lalu **Log in** dari ikon tray / menu bar |

Bila Tailscale belum ada, tab **PC** di HP menampilkan **Siapkan Tailscale**, dan Pengaturan ▸ Remote ▸ Tailscale di PC menampilkan perintah pemasangan dengan tombol **Periksa lagi**.

### Wi-Fi lokal

- **Linux**: desktop mendeteksi ufw/firewalld dan membuka port gateway **9319** hanya untuk alamat LAN privat lewat satu prompt pkexec (**Periksa koneksi** di Pengaturan ▸ Remote). Manual: `sudo ufw allow in proto tcp from 192.168.0.0/16 to any port 9319`.
- **Windows**: terima prompt firewall; sejak 1.4.7 aturannya berlaku di semua profil jaringan (termasuk Wi-Fi Publik).
- Wi-Fi tamu dengan client isolation tidak pernah jalan lewat LAN.

### Relay sendiri (opsional)

Relay bawaan NeovarchLabs tidak pernah di-deploy, jadi sejak 1.4.7 **tidak ada relay bawaan**. Untuk menjalankan relay sendiri:

```bash
cd relay
npx wrangler login
npx wrangler deploy        # Cloudflare Worker, paket gratis
```

atau `docker build -t neovarch-relay relay/ && docker run -d -p 8787:8787 neovarch-relay` (pasang di belakang TLS). Isi `wss://…` di Pengaturan ▸ Remote ▸ **Relay URL**.

Relay terenkripsi ujung-ke-ujung (X25519 + HKDF-SHA256 → ChaCha20-Poly1305 per arah, kunci efemeral per koneksi). Relay hanya melihat kapan HP masuk room, ukuran, dan waktu pesan; isinya tidak.

## HP hilang?

Di PC buka **Remote ▸ Perangkat terpasang**, tekan **Cabut** di sebelahnya, lalu **Buat token baru**.

Sumber: [README.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/README.md), [docs/relay.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/relay.md), [docs/remote-protocol.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/remote-protocol.md), [CHANGELOG.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/CHANGELOG.md)
