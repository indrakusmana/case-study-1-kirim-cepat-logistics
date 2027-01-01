1. Decision Brief
   * Decision Owner: Management Kirim Cepat
   * Decision: Mengganti Courier Partner, menambah armada, atau mempertahan kondisi saat ini
   * Metric: On-Time Delivery Rate = jumlah order yang memenuhi definisi tepat waktu/jumlah order yang masuk perhitungan * 100%
   * Cost Tidak Dilakukan: Persentase On Time Delivery terus menurun, berisiko meningkatkan komplain atau menurunkan rating
   * Cost Dilakukan: Biaya bertambah karena harus menabah fleet, dan berisiko tetap mendapatkan hasil yang sama bahkan lebih buruk jika courier partner diganti
2. Definisi perhitungan:
   * On Time atau Tepat Waktu jika actual_time <= promised_time, dengan kedua waktu tersedia dan valid.
   * Order tanpa actual_time tidak masuk perhitungan utama (data dibuang). Jumlahnya tetap dilaporkan dan data aslinya dipertahankan. Dampaknya akan diperiksa melalui sensitivity analysis.
   * Minggu ditentukan dari promised_time dalam WIB. Week 1 dimulai 1–7 Juni 2026, lalu setiap tujuh hari berikutnya sampai week 13. Dilihat dari data dictionary, dimana data diambil dari 1 Juni-30 Agustus 2026 (13 Weeks)
3. Kesimplan dan Rekomendasi Sementara
   * Setelah diselidiki lebih detil, On-time rate Antar Jaya di Surabaya turun dari 76.7% pada week 1-7 menjadi 36.66% pada week 8-13, atau turun 40.04 percentage point (pp).
   * P-chart menunjukan bahwa seluruh week 8-13 berada di bawah batas kontrol bawah (LCL) berdasarkan baseline sementara week 1-7. Pemeriksaan volume order, tipe paket, dan jarak belum menunjukkan perubahan yang mencolok yang bisa menjelaskan penurunan tersebut.
   * Rekomendasi: Management disarankan meminta penjelasan dan rencana perbaikan dari Antar Jaya untuk operasional di Surabaya. Apabila kapasitas dan biaya bisa dipastikan, maka bisa dipertimbangkan pengalihan sebagian order ke kurir lain, lalu diuji lebih lanjut. Data saat ini belum cukup untuk memutuskan perlu atau tidaknya penambahan fleet. Saya juga merekomendasikan untuk mengevaluasi hasil penjelasan dan perbaikan dari Antar Jaya untuk operasional di Surabaya selama enam minggu, dengan pemantauan on-time rate setiap minggu. Jika selama dua minggu berturut-turut on-time rate masih berada di bawah LCL berdasarkan baseline sementara, management dapat mempertimbangkan uji pengalihan sebagian order ke kurir lain.
   * Informasi tambahan: Analisis utama mengecualikan order dengan status yang belum diketahui. Tetapi saat dicoba dilakukan Analisis sensitivitas terhadap data tersebut, terlihat hasil menunjukkan bahwa penurunan tetap terjadi, bahkan dengan skenario yang paling memperkecil perbedaan, tetap terjadi sebesar 36.15 pp
