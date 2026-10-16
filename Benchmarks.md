# Benchmarks

Hanya benchmark yang benar-benar dijalankan, dengan angka dari berkas hasilnya. Sampelnya kecil; anggap indikatif.

## 1. Live, satu model: Neovarch vs Hermes Agent vs Codex CLI vs Pi (paper)

Model `deepseek-v4-flash-0731` lewat kuota gratis, 10 tugas × 2 ronde. Arm: Neovarch (Tempest lean, codemode = bawaan; dan varian parallel), Hermes Agent @ `0e427d78`, Codex CLI 0.80.0, Pi 0.73.1. Prompt, repo, dan grader sama.

| Arm (dua ronde) | Lulus | Panggilan | Token prompt | Ekuiv. $ | Wall s |
|---|---|---|---|---|---|
| **Neovarch lean, codemode (bawaan)** | **20/20** | **62** | **327.051** | **0,0394** | 473 |
| Neovarch lean, parallel | 20/20 | 69 | 350.721 | 0,0423 | 440 |
| Hermes Agent | 20/20 | 95 | 677.284 | 0,0804 | 1322 |
| Codex CLI | 18/20 | 116 | 1.025.132 | 0,1216 | 905 |
| Pi | 19/20 | 120 | 384.648 | 0,0478 | 994 |

- vs Hermes: panggilan −35%, token prompt −52%, biaya ekuivalen −51%.
- Set ini sudah di plafon: ia membedakan **efisiensi, bukan kemampuan**.
- Biaya ekuivalen = token × $0,115/juta (kuotanya gratis; bukan tagihan). Wall time dibagi satu penyedia, jadi indikatif.
- Set yang lebih sulit terhenti karena kuota habis setelah 3 tugas: Neovarch 3/3, Hermes 3/3, Pi 3/3, Codex 1/2.

## 2. Prompt diet (12 Okt 2026)

`claude-haiku-5.5`, 41 tugas (7 coding × 2 seed + 9 penalaran × 3 seed), Hermes Agent sebagai acuan:

- Prompt pertama **11.388 → 5.473 token (−52%)**, 41/41 lulus (Hermes 40/41, legacy 39/41).
- Total token **−43% vs Tempest Fase 2** dan −10% vs Hermes (−22% di coding, seri di penalaran).
- Tugas penalaran terlalu mudah untuk model ini (semua arm 100%).

## 3. Codemode replay (14 Okt 2026)

Replay deterministik lewat loop Agent asli; hanya pilihan model yang di-skrip, jadi ini mengukur **biaya harness**, bukan kualitas model. 10 tugas, 1 run per arm.

| Arm | Lulus | Panggilan model | Token prompt |
|---|---|---|---|
| per-call (1 alat per pesan) | 10/10 | 57 | 271.819 |
| parallel | 10/10 | 38 | 183.668 |
| codemode | 10/10 | 23 | 108.389 |

Codemode vs per-call: panggilan model −60%, token prompt −60%. Skema codemode menambah ±650 token per request.

## Detail

- [Paper, §6](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/paper/neovarch-agent.pdf)
- [docs/tempest-vs-hermes.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/tempest-vs-hermes.md)
- [docs/codemode.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/codemode.md)
