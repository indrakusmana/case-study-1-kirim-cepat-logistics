# Case Study 1 — Kirim Cepat Logistics

Proyek ini merupakan latihan atau case study analisis data pengiriman menggunakan dataset Kirim Cepat. Analisis dilakukan untuk melihat penurunan on-time delivery rate dan memberikan rekomendasi kepada management.

## Pertanyaan utama

Di kota dan kurir mana terjadi penurunan on-time rate?
Apakah penurunan tersebut menunjukkan perubahan dibandingkan
pola pada periode awal?

## Data dan definisi

Data mencakup periode 1 Juni–30 Agustus 2026.

- Satu baris analisis mewakili satu order pengiriman.
- Order tepat waktu jika `actual_time <= promised_time`.
- Minggu dihitung berdasarkan `promised_time`, dimulai dari
  1 Juni 2026, dengan interval tujuh hari.
- Analisis utama mengecualikan order yang status tepat waktunya
  belum diketahui karena tidak ada scan atau terdapat konflik status.
- Penanganan duplikasi dan masalah data dijelaskan di notebook.

## Isi repository

- `data/`: dataset dan data dictionary.
- `notebooks/`: notebook pemeriksaan data dan analisis.
- `docs/decision_brief.md`: ringkasan keputusan dan rekomendasi.

## Cara menjalankan

1. Buka notebook di Google Colab.
2. Siapkan file `kirim_cepat_delivery_events.csv` (bisa dilihat di folder data/) dan lalu upload pada "Files" di menu kiri Google Colab. Contoh bisa dilihat pada SS berikut.

   <img width="571" height="531" alt="image" src="https://github.com/user-attachments/assets/59a88a3d-d8dd-4355-aee1-705208f3645f" />
   
3. Klik "Run ALl" untuk menjalankan seluruh cell dari awal secara berurutan.
4. Tabel dan grafik akan dihasilkan di dalam notebook.

Library yang digunakan: pandas dan matplotlib.

## Ringkasan hasil

On-time rate Antar Jaya di Surabaya turun dari 76,70% pada
minggu 1–7 menjadi 36,66% pada minggu 8–13, atau turun
40,04 percentage point (pp).

P-chart dengan baseline sementara minggu 1–7 menunjukkan
seluruh minggu 8–13 berada di bawah batas kontrol bawah.
Analisis sensitivitas menunjukkan kesimpulan penurunan
tetap bertahan.

Rekomendasi dan keterbatasan analisis selengkapnya dapat
dibaca di [decision brief](docs/decision_brief.md).

## Keterbatasan

Penyebab penurunan belum dapat dipastikan dari data yang tersedia.
Baseline p-chart hanya mencakup tujuh minggu dan dipilih setelah
melihat pola EDA. Data kapasitas armada/fleet dan biaya belum tersedia.
