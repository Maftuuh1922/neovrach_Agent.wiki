# Paper

**Neovarch Agent: A Local-First, Phone-Controlled Coding Agent with a Lean, Verification-Gated Harness** — Technical Report, Muhammad Maftuh, NeovarchLabs, Bandung, Indonesia. Oktober 2026. Menjelaskan `main` di commit `88a67fc` (v1.4.8 plus Tempest lean turns, PR #59).

📄 **PDF:** [docs/paper/neovarch-agent.pdf](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/paper/neovarch-agent.pdf) (ditambahkan lewat [PR #60](https://github.com/Maftuuh1922/neovrach_Agent/pull/60))

## Abstrak

Neovarch Agent adalah agen AI sumber terbuka yang berjalan di PC milik pengguna sendiri (Windows atau Linux) dan bisa dikendalikan dari ponsel Android. PC menjalankan core agen berbasis Python dan aplikasi desktop Electron; ponsel hanya berfungsi sebagai remote, dipasangkan sekali lewat kode QR dan tersambung lewat jaringan lokal, Tailscale, atau relay opsional yang terenkripsi ujung ke ujung. Loop agen dibungkus *Tempest*, lapisan harness deterministik yang tidak menambah panggilan model. Dua tambahan berikutnya menyasar biaya per tugas: *codemode* dan *lean turns*. Pada set 10 tugas yang dijalankan dua kali, Neovarch (lean, codemode) lulus 20/20 dengan 62 panggilan model; Hermes Agent 20/20 dengan 95 panggilan; Pi 19/20 dan Codex CLI 18/20. Set ini sudah mentok di plafon, sehingga hanya membedakan efisiensi, bukan kemampuan. Sampelnya kecil dan kesimpulannya terbatas.

## Isi

1. Introduction
2. Lineage and licensing — lihat [[Architecture]]
3. System architecture — core, desktop, HP & pairing, alat, sesi/memori/skill, [[Kantor]], update & [[Pamerkan]]
4. Safety and approvals
5. The Tempest harness — lihat [[Modes]]
6. Evaluation — lihat [[Benchmarks]]

Paper ini ditulis oleh pengembang proyek; bukan evaluasi independen.
