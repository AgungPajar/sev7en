# GAME_07_EnglishStarJump — Paket Submission

Tugas akhir mata kuliah Bahasa Inggris, Program Studi Teknologi Rekayasa Perangkat Lunak,
Angkatan 63, Sekolah Vokasi IPB University (2026).

**Kelompok G7 — English Star Jump**

| Anggota | NIM |
|---|---|
| Agung Pajar Pangestu R | J0403261045 |
| Sekar Nimas Larasati | J0403261048 |
| Yanas Prabu Aliif | J0403261113 |
| Frayoga Farikhin Juliansyah | J0403261165 |

- **Topik:** Talking about My Living Room (kelas 3–4 SD, usia 9–10 tahun)
- **Mitra:** BIMBEL AGRITA
- **Implementasi:** 14 November 2026, 09.20–10.20, CA K04, 19 siswa hadir
- **Game link (mode solo):** https://agungpajar.github.io/sev7en/
- **Source:** https://github.com/AgungPajar/sev7en
- **Versi final:** v1.0 — 15 Desember 2026, commit `698d9c2`

## Isi folder

```
GAME_07_EnglishStarJump/
├── 01_Game_Dossier/
│   ├── G07_EnglishStarJump_Dossier.docx       Dossier final (bisa diedit)
│   ├── G07_EnglishStarJump_Dossier.pdf        Dossier final (siap kumpul/cetak)
│   ├── Content_Bank_EnglishStarJump_G07.xlsx  50 soal kuis + rekap skill/difficulty
│   └── QR_Game_EnglishStarJump.png            QR menuju link game
├── 02_Source_Game/                            Source code game (HTML + server VS + test)
├── 03_Screenshots/                            11 screenshot build final
├── 04_PreTest_PostTest/                       Pre-Test, Post-Test, Materi, Kuis Race A/B, Kunci
├── 05_Data_Hasil/                             Nilai pre/post berkode G07-S01…S19 + statistik
├── 06_Foto_Implementasi/                      8 foto dokumentasi (01_kondisi_awal … 08_foto_akhir)
├── 07_Video/                                  Catatan (video tidak dilampirkan; opsional)
└── README.md
```

## Cara menjalankan game

### 1. Mode solo lewat browser (paling cepat)

Buka https://agungpajar.github.io/sev7en/ lalu pilih **Main Sendiri**. Pilih nama tim, tema
*Talking about My Living Room (50 soal)*, dan durasi, lalu tekan **MULAI NAIK TANGGA! (Solo)**.

Tanpa internet: buka `02_Source_Game/star_pou_sky_climber.html` langsung di browser (build solo
mandiri, satu berkas).

### 2. Mode mabar (butuh server)

Mode mabar tidak bisa lewat GitHub Pages karena membutuhkan WebSocket. Jalankan di laptop host:

```bash
cd 02_Source_Game
bun run start
```

Lalu buka `http://localhost:3001/` di laptop host dan laptop pemain. Admin membuka
`http://localhost:3001/admin/` untuk membuat room (kode 6 huruf). Detail ada di bagian E.2 dossier
dan `02_Source_Game/README.md`.

## Catatan GitHub Pages

- Repo memakai path relatif, jadi bisa disajikan dari subpath `/sev7en/` (project site).
- Berkas `.nojekyll` sudah disertakan agar aset statis tidak diproses Jekyll.
- GitHub Pages hanya melayani **mode solo**; mode mabar tetap lewat server lokal/VPS.
- Jika URL GitHub Pages berubah, ganti isian **Link game**, **QR code**, dan baris **Game link**
  di bagian B/K dossier, lalu buat ulang QR dari URL baru.

## Data peserta

- Analisis memakai kode peserta **G07-S01 … G07-S19** (urutan baris siswa HADIR di daftar hadir).
- Nama lengkap tidak ditulis di file analisis. Daftar hadir asli tetap disimpan terpisah oleh
  kelompok dan tidak disertakan di paket ini.
- Rincian angka: `05_Data_Hasil/Data_Hasil_PrePost_G07.xlsx` (sheet Data Nilai, Statistik,
  Per Kelas, Metode & Catatan), `data_pre_post_coded_G07.csv`, `stats_G07.json`.
