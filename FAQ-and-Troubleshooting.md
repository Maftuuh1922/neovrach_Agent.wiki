# FAQ and Troubleshooting

| Masalah | Solusi |
|---|---|
| `neovarch` not recognized / command not found | Buka terminal **baru**. Di Linux, bila masih gagal, tambahkan `export PATH="$HOME/.local/bin:$PATH"` ke `~/.bashrc` (atau `~/.zshrc`). |
| "Windows protected your PC" | Build belum code-signed: **More info → Run anyway**. |
| Tidak ada jawaban, atau **HTTP 401** | API key salah, kedaluwarsa, atau kosong. Jalankan `neovarch setup` dan tempel key baru. |
| **HTTP 404** dari penyedia | Biasanya nama model atau Base URL salah. Jalankan ulang `neovarch setup`; cek dengan `neovarch config show`. |
| "Add model" di desktop tidak jalan | Masalah yang diketahui di v1.3.0. Pakai `neovarch setup`. |
| HP tidak bisa tersambung | Tailscale nyala di **HP dan PC** dengan **akun yang sama** (HP: tab PC ▸ Siapkan Tailscale; PC: Pengaturan ▸ Remote ▸ Tailscale ▸ Periksa lagi) · atau Wi-Fi yang sama · aplikasi desktop terbuka dengan **Aktifkan akses remote** nyala · token diperbarui? pindai QR baru. |
| HP tidak tersambung lewat Tailscale | Di PC jalankan `tailscale status` (PC harus online) dan `tailscale ip -4` (alamat `100.x`). Di HP, aplikasi Tailscale harus **Connected** dengan akun yang sama. Setelah menyalakan Tailscale di PC, pindai QR **baru**. |
| HP hanya tersambung lewat Tailscale, tidak di Wi-Fi yang sama | Firewall PC memblokir port **9319** di Wi-Fi. Linux (ufw/firewalld): tekan **Periksa koneksi** di Pengaturan ▸ Remote, atau `sudo ufw allow in proto tcp from 192.168.0.0/16 to any port 9319`. Windows: terima prompt firewall (v1.4.7+ menambah aturan untuk semua profil). Wi-Fi tamu dengan client isolation tidak pernah jalan lewat LAN. |
| "Sesi kedaluwarsa, pasangkan ulang" | HP tidak aktif lebih dari `remote.pairing_idle_days` (bawaan 30 hari). Pindai QR baru. |
| Android tidak mau memasang APK | Izinkan "install unknown apps" untuk browser/file manager. Bila APK lama tidak mau diperbarui, uninstall dulu. |
| Aplikasi desktop Linux tidak terbuka | Pasang GTK 3, NSS, ALSA, libsecret. Untuk AppImage, `chmod +x` berkasnya dulu. |
| `neovarch update` menolak | Ada perubahan lokal, detached HEAD, tanpa upstream, atau branch diverged. Lihat [[Update]]. |

## FAQ

**Apakah data saya dikirim ke server Neovarch?** Tidak ada server Neovarch. Yang keluar dari PC hanya percakapan yang dikirim ke penyedia model pilihanmu.

**Apakah HP menyimpan API key?** Tidak. HP hanya remote; key ada di `.env` di PC.

**Bisa jalan tanpa internet?** Mode LAN jalan lewat hotspot HP/PC tanpa internet; dengan Ollama modelnya juga lokal.

**Apakah ada relay bawaan?** Tidak sejak 1.4.7. Pakai Tailscale, atau jalankan relay sendiri. Lihat [[Android and Pairing]].

**Apakah Neovarch berisi kode Hermes Agent?** Core tidak. Desktop diturunkan dari Hermes Desktop. Lihat [[Architecture]].

Masih buntu? Buka [issue di GitHub](https://github.com/Maftuuh1922/neovrach_Agent/issues). Docs lengkap: <https://maftuuh1922.github.io/neorachAgent_lp/docs/>
