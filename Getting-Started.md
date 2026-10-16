# Getting Started

Panduan bahasa sederhana. Tidak perlu bisa coding.

## Yang dibutuhkan

| Item | Detail |
|---|---|
| **PC** | Windows 64-bit (x64) atau Linux 64-bit (x86_64). macOS dan Linux ARM64 belum tersedia. |
| **Internet** | Untuk mengunduh aplikasi dan bicara dengan model AI online. |
| **API key** | Dari penyedia model, *atau* model lokal gratis lewat Ollama. |
| **HP Android** | Opsional, sebagai remote. |

Tidak perlu memasang Python atau apa pun lebih dulu. Installer membawa semua yang dibutuhkan.

## Langkah 1: Pasang di PC

| | Windows | Linux |
|---|---|---|
| **1. Buka** | Start → ketik `PowerShell` → **Windows PowerShell** (tanpa admin) | Cari **Terminal** di menu aplikasi |
| **2. Tempel & Enter** | `irm https://raw.githubusercontent.com/Maftuuh1922/neovrach_Agent/main/scripts/install.ps1 \| iex` | `curl -fsSL https://raw.githubusercontent.com/Maftuuh1922/neovrach_Agent/main/scripts/install.sh \| sh` |
| **3. Tunggu** | **Neovarch Agent is installed.** | **Neovarch Agent is installed.** |
| **4. Lalu** | Tutup dan buka PowerShell **baru** | Buka terminal **baru** |
| **Bila ada peringatan** | SmartScreen "Windows protected your PC": **More info → Run anyway** (aplikasi belum code-signed) | Library hilang (GTK 3, NSS, ALSA, libsecret): jalankan perintah `apt` / `dnf` / `pacman` yang dicetak |

Lebih suka installer biasa? Unduh dari [Releases](https://github.com/Maftuuh1922/neovrach_Agent/releases/latest):

| PC | Berkas |
|---|---|
| Windows | `neovarch-agent-windows-x64-setup.exe` (installer) atau `neovarch-agent-windows-x64.zip` (portable) |
| Linux | `neovarch-agent-linux-x64.AppImage` (jadikan executable, lalu jalankan), `.deb` (Debian/Ubuntu), atau `.tar.gz` |

Saat pertama dibuka, aplikasi memasang core Neovarch sendiri bila belum ada.

## Langkah 2: Ambil API key

| Penyedia | Perlu key? | Catatan |
|---|---|---|
| **OpenAI** | Ya | Buat key di situs penyedia. |
| **OpenRouter** | Ya | Banyak model di balik satu key. |
| **Groq** | Ya | |
| **DeepSeek** | Ya | |
| **Ollama** | **Tidak, gratis** | Model jalan di PC sendiri di `http://127.0.0.1:11434/v1`. PC yang kuat membantu. |
| **custom** | Biasanya | Layanan apa pun yang bicara API chat OpenAI; isi Base URL-nya (berakhiran `/v1`). |

Key disimpan di `.env`: `~/.neovarch/.env` di Linux, `%LOCALAPPDATA%\neovarch\.env` di Windows. Bukan di `config.yaml`. Jaga kerahasiaannya; bila bocor, hapus di situs penyedia dan buat yang baru.

## Langkah 3: `neovarch setup` dan chat pertama

| Langkah | Yang dilakukan |
|---|---|
| 1 | Di terminal baru, jalankan `neovarch setup` |
| 2 | Ketik nomor penyedia, tekan **Enter** |
| 3 | **Enter** untuk model yang disarankan, atau ketik nama lain (untuk **custom** juga ditanya Base URL) |
| 4 | Tempel API key, tekan **Enter** (tidak tampil apa-apa saat menempel, itu normal) |
| 5 | Muncul `saved … (provider …, model …)`. Selesai. |

| Cara chat | Bagaimana |
|---|---|
| **Aplikasi desktop (paling mudah)** | Buka **Neovarch Agent** dari menu Start/aplikasi, atau jalankan `neovarch desktop`. Klik **Sesi baru**. |
| **Terminal** | Jalankan `neovarch` dan ketik setelah `›`. `/new` = chat baru, `/exit` = keluar. |

Coba: *"Buat folder test-neovarch, tulis file notes.md berisi 3 ide proyek, lalu tampilkan."* Setiap chat tersimpan.

## Perintah dasar

```bash
neovarch setup              # pilih penyedia model dan simpan API key
neovarch                    # chat di terminal
neovarch -q "hello"         # jalankan satu prompt lalu keluar
neovarch --resume <id>      # lanjutkan sesi
neovarch sessions           # lihat, buka, atau hapus chat tersimpan
neovarch config show        # lihat atau ubah config.yaml
neovarch desktop            # buka aplikasi desktop
neovarch update             # perbarui di tempat (lihat [[Update]])
neovarch version            # cetak versi
```

## Persetujuan perintah

Perintah berisiko (hapus dengan `rm -rf`, `sudo`, format disk, shutdown, git force-push, menjalankan skrip langsung dari internet) **menunggu OK kamu**. Perintah biasa langsung jalan.

| Pilihan | Yang terjadi |
|---|---|
| **Once** | Jalankan perintah ini sekali |
| **This session** | Izinkan perintah persis ini selama chat ini |
| **Deny** | Jangan jalankan; agen diberi tahu kamu menolak |

Ditanyakan di chat desktop, tab **Setujui** + notifikasi Android di HP, atau di terminal (`Allow? [o]nce / [s]ession / [N]o`). Tanpa jawaban dalam **5 menit** = ditolak.

| Pengaturan | Perintah |
|---|---|
| Tanya dulu (bawaan, disarankan) | `neovarch config set approvals.mode ask` |
| Jangan pernah tanya (mesin uji saja) | `neovarch config set approvals.mode off` |

## Langkah 4: Sambungkan HP (opsional)

Lihat **[[Android and Pairing]]**.

## Uninstall

| | Linux | Windows (PowerShell) |
|---|---|---|
| **Uninstall** (hapus aplikasi, perintah, chat & key) | `curl -fsSL https://raw.githubusercontent.com/Maftuuh1922/neovrach_Agent/main/scripts/install.sh \| sh -s -- --uninstall` | `& ([scriptblock]::Create((irm https://raw.githubusercontent.com/Maftuuh1922/neovrach_Agent/main/scripts/install.ps1))) -Uninstall` |
| **HP** | Uninstall seperti aplikasi Android lain | |

Sumber: [README.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/README.md)
