# Architecture

```
 Penyedia model (OpenAI-compatible /chat/completions)
        ▲ HTTPS
 ┌──────┴──────────────── PC pengguna (Windows / Linux) ─────────────────┐
 │  Desktop (Electron + React/TS)  ── RPC loopback ──▶  Core Neovarch    │
 │  diturunkan dari Hermes Desktop                      (Python)         │
 │                                                      loop agen + Tempest
 │                                                      alat, sesi, memori, skill, Kantor
 │                                                      gateway remote :9319 (token)
 │  ~/.neovarch: config, .env (key), sessions/*.json, memory/*.md, skills/
 └────────────────────────────────────────▲──────────────────────────────┘
                                          │ LAN / Tailscale / relay opsional (E2E)
                                   Aplikasi Android (Flutter) — remote saja
```

## Komponen

### Core (`core/`)
Satu paket Python yang tersedia sebagai perintah `neovarch` (chat terminal, one-shot `-q`, kelola sesi, konfigurasi, update) dan sebagai gateway (`neovarch serve`) yang diajak bicara oleh desktop dan HP. Bekerja dengan model apa pun di balik endpoint `/chat/completions` yang kompatibel OpenAI. API key ada di `~/.neovarch/.env`. Loop agen mengalirkan event (`message.delta`, `tool.start`, `tool.complete`, `message.complete` dengan pemakaian dan status verifikasi) ke semua klien yang tersambung.

### Desktop (`desktop/`)
Desktop Electron menjalankan core di loopback, menampilkan chat, timeline alat, dan persetujuan, serta memuat pengaturan, [[Kantor]], Vault format Obsidian dengan graf tautan, dan kartu [[Pamerkan]]. Untuk akses remote ia menjalankan proses gateway kedua yang dikunci token di port 9319 dan menampilkan QR pemasangan. Lihat [[Desktop]].

### Aplikasi HP (Flutter)
Remote saja: tanpa agen lokal, tanpa pengaturan penyedia/API key, tanpa alat lokal. Lihat [[Android and Pairing]].

## Protokol

JSON-RPC 2.0 lewat WebSocket di `/api/ws` plus beberapa rute REST, dengan heartbeat 15 detik dan reconnect eksponensial. Port gateway remote bawaan **9319** (Neovarch tidak memakai 9119, port dashboard Hermes Agent, jadi keduanya bisa jalan di satu PC). Spesifikasi lengkap: [docs/remote-protocol.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/remote-protocol.md).

## Sesi, memori, skill

- **Sesi**: berkas JSON (`sessions/<id>.json`) di PC; terminal, desktop, dan HP bisa melihat dan melanjutkannya. `session_search` memakai indeks SQLite FTS5 lokal.
- **Memori**: catatan Markdown (`memory/*.md`); baris yang sama persis atau hampir sama dibuang sebelum ditambahkan.
- **Skill**: folder berisi `SKILL.md`. Tugas terverifikasi dengan ≥5 panggilan alat jadi tawaran skill. Paket skill bawaan ada di `core/neovarch/skillpack` (lisensi masing-masing di `THIRD_PARTY_SKILLS.md`).
- **Vault**: vault Obsidian asli (Markdown, `[[wikilink]]`, `#tag`, folder `.obsidian`) yang tersambung ke proyek dan sesi.

## Asal-usul kode (lihat NOTICE)

- **Desktop (`desktop/`)** diturunkan dari Hermes Desktop oleh Nous Research (apps/desktop dan apps/shared dari repo hermes-agent, fork di commit `61b7f95`, MIT). Notice aslinya disimpan di `desktop/LICENSE` dan `desktop/NOTICE`.
- **Core (`core/`)** adalah kode asli yang ditulis untuk Neovarch Agent dan **tidak berisi kode Hermes Agent**. Sampai rilis 1.2.x desktop memakai core Python Hermes; core sendiri menggantikannya di **1.3.0**. Desain dan protokolnya terinspirasi Hermes Agent: gateway mengimplementasikan ulang bentuk JSON-RPC-over-WebSocket dan REST yang dipakai desktop dan HP (termasuk baris `HERMES_BACKEND_READY` dan nama header `X-Hermes-Session-Token`) supaya desktop turunan jalan tanpa diubah.
- Neovarch memakai folder home sendiri (`~/.neovarch`) dan port sendiri (9319).

Neovarch Agent tidak berafiliasi dengan atau didukung oleh Nous Research.

Sumber: [NOTICE](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/NOTICE), [paper §2–3](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/paper/neovarch-agent.pdf)
