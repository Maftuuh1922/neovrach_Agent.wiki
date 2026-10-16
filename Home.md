# Neovarch Agent Wiki

**Neovarch Agent** adalah agen AI dari NeovarchLabs yang berjalan di PC kamu sendiri (Windows, Linux) dan bisa dikendalikan dari HP Android.

- **PC adalah otaknya.** Desktop menjalankan core: chat dengan alat, sesi, skill, memori, dan papan Kanban. Semua data ada di `~/.neovarch`. Tidak ada server Neovarch.
- **HP hanya remote.** Pasangkan dengan QR, lalu chat, setujui perintah, dan pantau tugas serta status PC.
- **Model bebas.** Model apa pun yang bicara API OpenAI `/chat/completions`: OpenAI, OpenRouter, Groq, DeepSeek, Ollama, atau endpoint custom (termasuk server lokal).
- **Yang keluar dari PC** hanya percakapan yang dikirim ke penyedia model yang kamu pilih.

## Pasang cepat

**Linux (x86_64):**

```bash
curl -fsSL https://raw.githubusercontent.com/Maftuuh1922/neovrach_Agent/main/scripts/install.sh | sh
```

**Windows (x64), PowerShell:**

```powershell
irm https://raw.githubusercontent.com/Maftuuh1922/neovrach_Agent/main/scripts/install.ps1 | iex
```

**Android:** unduh `neovarch-agent-android-arm64.apk` (kebanyakan HP) atau `neovarch-agent-android-universal.apk` dari [Releases](https://github.com/Maftuuh1922/neovrach_Agent/releases/latest).

Installer Windows `.exe`, AppImage/`.deb` Linux, dan launcher npm juga ada di Releases. macOS dan Linux ARM64 belum tersedia.

Lanjut ke **[[Getting Started]]**.

## Isi wiki

| Halaman | Isi |
|---|---|
| [[Getting Started]] | Pasang, API key, `neovarch setup`, chat pertama |
| [[Architecture]] | Desktop, core, HP, gateway, asal-usul kode |
| [[Modes]] | Tempest (otak bawaan), Tempest lean, codemode, legacy |
| [[Desktop]] | Aplikasi desktop Electron |
| [[Android and Pairing]] | Aplikasi HP, QR, Tailscale, Wi-Fi lokal, relay |
| [[Update]] | `neovarch update` dan tombol Perbarui |
| [[Kantor]] | Kantor: perusahaan agen |
| [[Pamerkan]] | Kartu pemakaian yang bisa dibagikan |
| [[Benchmarks]] | Hasil benchmark yang benar-benar dijalankan |
| [[Paper]] | Paper teknis (PDF) |
| [[FAQ and Troubleshooting]] | Masalah umum dan solusinya |

## Tautan

- Website: <https://maftuuh1922.github.io/neorachAgent_lp/>
- Docs lengkap (Bahasa Indonesia): <https://maftuuh1922.github.io/neorachAgent_lp/docs/>
- Download: <https://github.com/Maftuuh1922/neovrach_Agent/releases/latest>
- Riwayat perubahan: [CHANGELOG.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/CHANGELOG.md)
- Protokol remote: [docs/remote-protocol.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/remote-protocol.md)
- Kontribusi: [CONTRIBUTING.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/CONTRIBUTING.md)
- Lisensi: MIT, © 2026 Maftuuh1922 / NeovarchLabs. Lihat [LICENSE](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/LICENSE) dan [NOTICE](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/NOTICE).
