# UAS Machine Learning 2026 · Kelompok 11

**S1 Teknik Komputer · Universitas Telkom**

## Repositori UTS dan UAS

Kedua proyek tersimpan di organisasi GitHub **[telkom-ml-kelompok-11-2026](https://github.com/telkom-ml-kelompok-11-2026)**. Untuk memeriksa kode, laporan, dan riwayat pengerjaan kelompok, buka [repositori UTS](https://github.com/telkom-ml-kelompok-11-2026/UTS-ML-KELOMPOK-11) atau [repositori UAS](https://github.com/telkom-ml-kelompok-11-2026/UAS-ML-KELOMPOK-11).

Proyek UAS ini membahas tiga keputusan bisnis yang dapat dibantu dengan pembelajaran mesin. Kami menentukan prioritas pemeriksaan pembayaran, meramalkan penjualan tiap cabang, dan mengelompokkan pelanggan untuk menguji penawaran yang sesuai.

**[Laporan UAS](laporan.pdf)** · [Notebook ketiga tugas](code/UAS_Kelompok_11.ipynb) · [Panduan menjalankan kode](code/README.md#satu-perintah-untuk-seluruh-hasil-kelompok) · [Kontribusi anggota](kontribusi.md)

## Tugas 1 · Pembayaran mana yang perlu diperiksa lebih dahulu?

Tim pemeriksa hanya dapat meninjau **250 pembayaran per hari**. Kami menggabungkan regresi logistik dan LightGBM untuk memperkirakan peluang penipuan berdasarkan informasi yang tersedia saat transaksi berlangsung. Setiap hari, 250 pembayaran dengan peluang tertinggi masuk antrean pemeriksaan.

Selama 20 hari validasi, tim dapat menemukan **1.574 dari 5.643 kasus penipuan** (recall 27,89%). Dari 5.000 pembayaran yang masuk antrean, 31,48% merupakan kasus penipuan.

[Prediksi untuk 500.000 pembayaran](prediksi_klasifikasi.csv) · [Perbandingan model](code/hasil_kelompok/fraud/scores.csv) · [Antrean harian](code/hasil_kelompok/fraud/daily.csv)

## Tugas 2 · Berapa unit produk yang akan terjual di setiap cabang?

Untuk membantu perencanaan stok, kami meramalkan penjualan **1.000 produk di 32 cabang** untuk empat pekan pada Desember 2024. Keempat ramalan dibuat sekaligus menggunakan riwayat penjualan serta rencana harga, diskon, pajangan, dan acara cabang.

Kami mengukur galat dengan membagi jumlah selisih absolut antara ramalan dan penjualan aktual dengan total unit terjual (WAPE). Pada validasi November, WAPE turun dari **38,04%** dengan rata-rata empat pekan terakhir menjadi **24,10%** dengan LightGBM.

[128.000 ramalan penjualan](prediksi_regresi.csv) · [Perbandingan model](code/hasil_kelompok/retail/scores.csv) · [Hasil produk lambat terjual dan promosi](code/hasil_kelompok/retail/slices.csv)

## Tugas 3 · Pelanggan mana yang sebaiknya menerima penawaran yang sama?

Kami merangkum pesanan, aktivitas aplikasi, dan ulasan menjadi 23 fitur perilaku. Dengan PCA dan K-Means, kami membagi **500.000 pelanggan menjadi 10 segmen**, termasuk pelanggan yang belum pernah membeli.

Setiap segmen mendapat satu usulan tindakan untuk diuji. Misalnya, pelanggan yang belum pernah membeli dapat menerima voucher pembelian pertama. Pembeli malam dapat menerima pengingat keranjang sekitar pukul 21.00. Kami juga mengusulkan agar sebagian segmen tidak dihubungi.

[Label setiap pelanggan](cluster.csv) · [Profil dan tindakan tiap segmen](code/hasil_kelompok/segment/segments.csv) · [Evaluasi perilaku selama 90 hari](code/hasil_kelompok/segment/holdout.csv)

## Anggota Kelompok 11

| Nama | NIM | Kontribusi utama |
|---|---|---|
| [Muhammad Habibie Rabbani](https://github.com/mhabibier) | `101032300005` | Audit data dan fitur deteksi penipuan, pengujian kebocoran data, agregasi pelanggan, RFM, PCA, UMAP, serta integrasi notebook dan laporan. |
| [Azmi Aziz syah Putra](https://github.com/Son0fGuilliman) | `101032300216` | Model akhir deteksi penipuan, peramalan penjualan, pengelompokan dan validasi segmen, serta integrasi hasil dan laporan. |
