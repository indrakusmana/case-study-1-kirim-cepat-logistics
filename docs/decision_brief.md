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
