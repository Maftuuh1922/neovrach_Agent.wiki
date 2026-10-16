# Modes

## Tempest (otak bawaan)

Tempest adalah lapisan harness deterministik di sekitar loop agen. Sejak **1.4.7** Tempest adalah otak bawaan; `agent.harness_mode: legacy` di `config.yaml` (atau Pengaturan › Agent › Otak agen) mengembalikan loop lama. Aturannya: setiap mekanisme deterministik dan **tidak menambah panggilan model**; umpan balik harness menumpang di pesan user berikutnya dan tidak pernah mengedit system prompt.

**Fase 1** (1.4.6, opsional saat itu)
- Prefix prompt stabil supaya cache penyedia terpakai.
- Output alat besar dipindah ke berkas; di 50% konteks output lama diganti placeholder.
- Gerbang edit: cek sintaks `.py`/`.json`/`.js`/`.ts`, hanya diagnosa *baru* yang memblokir.
- Gerbang verifikasi: perintah tes proyek dijalankan sebelum giliran yang mengubah file boleh selesai.
- Checkpoint shadow-git (hijau/merah) dengan rollback otomatis ke hijau terakhir; `/rewind` atau `neovarch rewind`. Git kamu tidak disentuh.

**Fase 2** (1.4.7)
- `session_search` atas semua chat tersimpan, pengingat memori dengan dedup, skill dari pengalaman.
- Gerbang klaim: jawaban "selesai / sudah diperbaiki / tes lulus" tanpa eksekusi sukses setelah edit kode terakhir mendapat satu koreksi; bila tetap tanpa bukti, diberi tanda belum terverifikasi.

**Prompt diet** (1.4.7, `agent.tempest_prompt_diet`, bawaan `true`)
- Prompt pertama 11.388 → 5.473 token (−52%): hanya nama skill dan skema alat inti; alat jarang dipakai ada di balik `extra_tool`.

## Tempest lean turns

`agent.tempest_lean` (bawaan aktif, PR #59) memangkas giliran tambahan:
- Cara kerja yang meminta langkah besar yang digabung, tanpa baca ulang, satu verifikasi, dan format jawaban persis seperti diminta; petunjuk skill jadi tawaran.
- Gerbang tes satu suite penuh tanpa `-x` yang memisahkan kegagalan lama dari yang baru per id tes; kegagalan lama yang sudah disebut di jawaban tidak memicu retry.
- Tes jalan otomatis setelah edit dan hasilnya ditempel ke hasil alat edit.
- Snapshot proyek kecil di pesan pertama; cache baca (berkas yang tidak berubah cukup dirujuk satu baris, yang berubah dikirim diff bila lebih pendek).
- Pemulihan panggilan alat DSML yang dikirim sebagai teks (beberapa gateway DeepSeek V4).

## Codemode

Alih-alih memanggil model sekali per alat, model menulis **satu program Python pendek** yang memanggil alat lain (juga paralel) lalu hanya mencetak yang penting.

```python
reads = tools.parallel([("read_file", {"path": p}) for p in ["a.py", "b.py", "c.py"]])
hits = tools.grep(pattern="def total")
run = tools.shell(command="python -m pytest -q tests/test_cart.py")
print(hits)
print(run.strip().splitlines()[-1])
```

- Setiap panggilan alat dari program lewat jalur yang sama dengan panggilan langsung: persetujuan, batas folder kerja, mode `/rencana`, cek sintaks + checkpoint, hooks, dan ledger bukti.
- Program jalan di proses Python terpisah (`python -I`), timeout bawaan 60 s (maks 300 s), di Linux/macOS dengan batas CPU, memori 1 GB, dan tanpa tulis berkas langsung. Tanpa jaringan kecuali `network=true` **dan** `agent.tempest_codemode_network: true`. Ini pagar, bukan batas keamanan penuh.
- Maks 64 panggilan alat per program, 16 per `parallel`, output 12.000 karakter.

| Kunci (`config.yaml`) | Bawaan | Arti |
|---|---|---|
| `agent.tempest_codemode` | `true` | tampilkan alat `codemode` |
| `agent.tempest_codemode_network` | `false` | izinkan jaringan bila model meminta `network=true` |

Uji replay 10 tugas: panggilan model −60% dibanding satu alat per panggilan (lihat [[Benchmarks]]).

## Mode lain

- **`/rencana`** (alias `/plan`): giliran perencanaan baca-saja.
- **Mode Desain** (`/desain`): design system di `.neovarch/design` yang otomatis dipakai agen saat coding UI.
- **Legacy**: `agent.harness_mode: legacy`.

Sumber: [CHANGELOG.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/CHANGELOG.md), [docs/codemode.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/codemode.md), [docs/tempest-vs-hermes.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/tempest-vs-hermes.md), [paper §5](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/paper/neovarch-agent.pdf)
