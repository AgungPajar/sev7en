# Draft H.1 Interpretasi Hasil

> Catatan untuk lead: tiga paragraf di bawah ini adalah isi H.1 yang siap ditempel ke dossier. Semua angka dihitung dari 19 siswa HADIR (9 Kelas 3, 10 Kelas 4) dan angka presisinya ada di `stats_G07.json`. Bagian saran kalimat di bagian bawah bukan bagian wajib H.1; pilih salah satu bila ingin menambahkan implikasi untuk guru.

## Isi H.1

Data pre-test dan post-test dari 19 siswa yang hadir menunjukkan kenaikan rata-rata yang kecil, yaitu dari 50,53 menjadi 57,37 poin, dengan mean gain +6,84 poin pada skala 0–100. Median pre-test 50, median post-test 70, dan median gain +10. Sebaran gain cukup lebar (SD sampel 29,78; rentang -45 sampai +60): 10 siswa naik, 2 siswa tetap, dan 7 siswa turun. Karena 7 dari 19 siswa justru mendapat skor lebih rendah dan simpangan bakunya jauh di atas rata-rata gain, kenaikan mean ini belum menggambarkan perbaikan yang merata. Angka-angka ini hanya deskriptif; tidak ada uji signifikansi yang dilakukan.

Pola per kelas berbeda dari rata-rata gabungan. Di Kelas 3 (n = 9), mean pre-test 48,89 turun menjadi 44,44 pada post-test dengan mean gain -4,44; 4 siswa naik, 1 tetap, dan 4 turun. Di Kelas 4 (n = 10), mean pre-test 52,00 naik menjadi 69,00 dengan mean gain +17,00; 6 siswa naik, 1 tetap, dan 3 turun. Kenaikan rata-rata gabungan sepenuhnya berasal dari Kelas 4, sementara Kelas 3 bergerak ke arah sebaliknya. Efek ceiling (batas atas skor) juga perlu diperhitungkan: dua siswa sudah mendapat pre-test 100, dan satu di antaranya tetap 100 pada post-test, sehingga skor maksimum 100 meninggalkan sedikit ruang kenaikan bagi siswa berkinerja tinggi. Ini berlaku untuk siswa yang skornya sudah dekat 100, bukan untuk semua siswa yang turun.

Ada satu catatan data yang perlu dibaca bersama angka di atas. Satu siswa terlambat dan tidak mengerjakan pre-test, sehingga nilai pre-test-nya 0. Karena ada dua siswa dengan pre-test 0, identitas siswa yang terlambat tidak dapat dipastikan dari data nilai; keduanya tetap dihitung dalam analisis utama. Bila nilai 0 siswa terlambat dikeluarkan (n = 18), mean pre-test menjadi 53,33 dan mean gain +6,11 sampai +6,39; arah kesimpulan tidak berubah. Keterbatasan lain: data berasal dari satu sesi (14 November 2026) tanpa kelompok kontrol, dengan jumlah siswa kecil (N = 19; 9 Kelas 3 dan 10 Kelas 4); kenaikan maupun penurunan belum dapat dikaitkan secara kausal dengan game. Post-test memuat item menulis 40 poin yang tidak ada di pre-test, sedangkan data yang tersedia hanyalah skor total, jadi sumbangan item menulis terhadap gain tidak bisa dipisahkan. Format kedua tes pun tidak identik (pre-test 5 × 20 poin; post-test 4 × 15 poin + menulis 40 poin). Kesimpulan yang bisa ditarik: kenaikan rata-rata kecil dan tidak merata (Kelas 4 naik, Kelas 3 turun), sedangkan dampak game terhadap hasil belajar belum dapat dipastikan.

## Saran kalimat implikasi singkat untuk guru

Pilihan 1: "Untuk pertemuan berikutnya, game ini sebaiknya dipakai sebagai latihan tambahan, dengan pendampingan khusus untuk Kelas 3 dan pengukuran ulang sebelum hasilnya dijadikan dasar penilaian."

Pilihan 2: "Karena kenaikan rata-rata baru +6,84 poin dan belum merata, guru perlu mengulang sesi atau mengukur ulang di pertemuan lain sebelum menyimpulkan bahwa game ini menaikkan hasil belajar siswa."

---

Verifikasi: seluruh angka di atas cocok dengan `Data_Hasil_PrePost_G07.xlsx`, `data_pre_post_coded_G07.csv`, dan `stats_G07.json` (dihitung ulang dengan pandas, modul `statistics`, dan pengecekan manual).
