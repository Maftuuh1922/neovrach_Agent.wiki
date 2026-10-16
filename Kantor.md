# Kantor

**Kantor** ("office") membuat agen utama bisa menjalankan perusahaan kecil berisi pegawai agen. Tiap pegawai punya persona, skill, alat, dan model sendiri; agen utama bisa membuat, menugaskan, dan memberhentikan mereka atas perintahmu. Kantor mulai kosong; agen utama Neovarch Agent menjawab semua chat dan mengelola Kantor.

## Perusahaan (sejak 1.4.5)

Kantor › Perusahaan: bagan organisasi agen, tiket, persetujuan, biaya, tujuan, dan rutinitas — di desktop dan di HP. Desktop juga punya **Kantor 3D** dengan taman dan model per agen.

## Alur ala Paperclip (1.4.8)

- **Heartbeat** aktif secara bawaan begitu perusahaan ada (bisa dijeda dari desktop dan HP).
- **CEO** mendapat tiket *Susun strategi* untuk tiap tujuan aktif, lalu mengajukan strategi yang **disetujui, diminta revisi, atau ditolak** oleh dewan (kamu).
- Agen bisa **minta rekrut**, selalu lewat persetujuan.
- **Biaya** dicatat per panggilan model; batas anggaran menghentikan heartbeat lalu mengajukan persetujuan anggaran.
- **Feed aktivitas live** (desktop: Aktivitas live, HP: Feed), thread tiket berisi komentar + jejak audit + run heartbeat, bagan organisasi bersambung, dan kendali dari HP.

> Catatan: menurut paper, Kantor baru diuji dengan mock, belum dengan run model live.

## Saat memperbarui ke 1.4.8

Perusahaan lama yang belum pernah diubah dinyalakan heartbeat-nya sekali saat upgrade. Bisa dijeda di desktop dan HP.

Sumber: [CHANGELOG.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/CHANGELOG.md), [docs/company-flow-design.md](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/company-flow-design.md), [paper §3.6](https://github.com/Maftuuh1922/neovrach_Agent/blob/main/docs/paper/neovarch-agent.pdf)
