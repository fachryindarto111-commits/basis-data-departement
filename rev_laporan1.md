# Laporan Justifikasi Pembangunan Basis Data Master & Transaksi
## PT Maju Distribusi Sejahtera — Studi Kasus Bisnis Distribusi FMCG

> **Dokumen ini menjawab:** *mengapa* perusahaan membutuhkan proyek basis data, dan *mengapa* skema di `spect.md` dirancang demikian.
>
> **Pendamping:** `spect.md` (spesifikasi tabel, relasi, batasan, kasus uji), `erd.md` (ERD Chen), `ddl_master.sql` (DDL master), `dml_seed.sql` (seed), `dcl_contoh.sql` (contoh hak akses).
>
> **Sifat dokumen:** justifikasi dan analisis kebutuhan — bukan DDL/DML/DCL. Detail teknis ada di file pendamping.

**Riwayat revisi**

| Versi | Tanggal | Perubahan | Penyusun |
|---|---|---|---|
| 0.1 | 10 Desember 2026 | Draf awal; spek transaksi (§4 `spect.md`) masuk lingkup | Tim proyek |
| 1.0 | 11 Desember 2026 | Koreksi perhitungan manfaat/biaya; penyelarasan klaim dengan skema/DCL; tambah status implementasi, justifikasi transaksi, metodologi, alternatif, rencana implementasi, keamanan, migrasi, dan KPI | Tim proyek |

**Daftar isi**

1. Ringkasan Eksekutif
2. Latar Belakang Perusahaan
3. Masalah Sistem Manual (Temuan)
4. Dampak Masalah (Estimasi)
5. Mengapa Basis Data (dan Bukan Perbaikan Spreadsheet)
6. Mengapa Skema Diatur Seperti di `spect.md`
7. Justifikasi Dokumen Transaksi
8. Manfaat yang Diharapkan & Indikator Keberhasilan
9. Analisis Biaya-Manfaat
10. Tata Kelola Data (RACI)
11. Batasan Lingkup, Asumsi, dan Risiko
12. Rencana Implementasi & Pengukuran
13. Kesimpulan & Rekomendasi

Lampiran: A. Glosarium · B. Register Asumsi · C. Rumus Perhitungan · D. Referensi

---

## 1. Ringkasan Eksekutif

PT Maju Distribusi Sejahtera adalah distributor makanan dan minuman (FMCG) yang melayani sekitar **500 pelanggan** dari **3 gudang** (1 pusat di Cikarang, 2 cabang di Bandung dan Surabaya) ditambah **1 area rak mitra konsinyasi**. Perusahaan menjual sekitar **2.000 kode barang** yang dibeli dari **±30 pemasok** dan dikerjakan oleh **±40–42 orang**.

Selama ini pencatatan dilakukan **secara manual dan terpisah**: buku tulis di gudang, spreadsheet pribadi di tiap bagian, dan daftar harga cetak. Akibatnya data yang sama tercatat di beberapa tempat, stok tidak dapat dipercaya, pelanggan yang sama muncul sebagai beberapa baris, batas kredit tidak terkendali, harga tidak konsisten, komisi diperebutkan, laporan bulanan lambat, dan tidak ada jejak perubahan yang memadai.

Proyek yang diajukan adalah **basis data relasional** dengan **16 tabel master** dan **12 dokumen transaksi (23 tabel)**, sebagaimana dispesifikasikan di `spect.md`. Basis data ini menjadi satu sumber kebenaran untuk data rujukan dan menyimpan riwayat peristiwa bisnis secara terkontrol.

**Apa yang sudah ada dan apa yang belum:**

| Komponen | Status |
|---|---|
| Spesifikasi master + transaksi (`spect.md`), ERD (`erd.md`), DDL master (`ddl_master.sql`), seed (`dml_seed.sql`), contoh DCL (`dcl_contoh.sql`) | Sudah ada |
| DDL tabel transaksi (`ddl_transaksi.sql`) | Belum ada |
| Aplikasi/UI, lapisan reporting/BI, integrasi | Di luar lingkup dokumen ini; diperlukan agar manfaat operasional terwujud |
| Log audit penuh, chart of accounts, lot/kedaluwarsa, skema komisi | Di luar lingkup; dicatat sebagai batasan/risiko |

**Hasil yang diharapkan:** stok nyata per gudang, harga konsisten dan bersejarah, pengendalian kredit yang dapat diaudit, laporan yang lebih cepat setelah lapisan reporting tersedia, dan penelusuran dokumen yang lebih baik.

**Keputusan yang diminta:** menyetujui fondasi master data yang sudah dibangun, menyelesaikan DDL transaksi, lalu memutuskan secara sadar apakah aplikasi/reporting akan **dibangun sendiri, dibeli, atau hybrid**. Basis data saja tidak akan menghasilkan manfaat operasional tanpa lapisan aplikasi dan reporting.

**Ringkasan finansial:** dengan asumsi yang divalidasi di Bab 9, proyek **layak secara finansial pada skenario optimis** (payback sekitar 2–4 tahun), **berada di titik impas jangka panjang pada skenario dasar** (payback 8–17 tahun; 8–10 tahun bila biaya berulang rendah), dan **tidak layak secara finansial murni pada skenario pesimis**. Manfaat strategis dan pengurangan risiko tetap signifikan, sehingga keputusan investasi harus mempertimbangkan keduanya — bukan hanya payback.

---

## 2. Latar Belakang Perusahaan

### 2.1 Profil

| Aspek | Kondisi |
|---|---|
| Usaha | Distributor FMCG (makanan & minuman), area Jabodetabek + Bandung + Surabaya |
| Alur bisnis | Beli dari pemasok → simpan di gudang → jual ke pelanggan → kirim → tagih |
| Gudang | 3 gudang: 1 pusat (Cikarang) + 2 cabang (Bandung, Surabaya); ditambah 1 area rak mitra (konsinyasi) |
| Pelanggan | ±500: mayoritas ecer (warung/kelontong), sebagian grosir, sedikit pelanggan utama dan modern trade |
| Barang | ±2.000 kode, disimpan dalam satuan dasar (PCS/KG) tetapi dijual dalam dus/karton |
| Tim | ±40–42 orang: 18 penjual lapangan, 6 SPV, 8 gudang, 4 logistik, 4 keuangan/admin, 1 direktur, 1 manajer |
| Pemasok | ±30, termasuk 2 mitra impor kemasan yang bertransaksi dalam USD/SGD |
| Sistem saat ini | Buku tulis + Microsoft Excel terpisah per orang + daftar harga cetak |

> **Catatan konsistensi:** `dml_seed.sql` saat ini memuat contoh 3 baris gudang: `G001` (pusat Cikarang), `G002` (cabang Bandung), dan `KSG1` (konsinyasi). Cabang Surabaya belum dimasukkan ke seed; data seed bersifat ilustratif dan akan dilengkapi pada tahap migrasi.

### 2.2 Cara Kerja Saat Ini (dan Mengapa Rapuh)

1. **Penjual** menerima pesanan di lapangan, mencatat di buku saku dan Excel pribadi, lalu melaporkan ke gudang lewat WhatsApp.
2. **Gudang** mencatat stok di buku besar fisik; Excel gudang diperbarui sekitar seminggu sekali.
3. **Bagian keuangan** membuat faktur dari salinan buku penjual; piutang dikelola di Excel terpisah.
4. **Harga** dicetak pada daftar harga 1–2 bulan sekali; promosi dicatat di kertas tempel.

Tidak ada data yang memiliki "alamat tetap": data yang sama dicatat di 3–4 tempat oleh orang berbeda dengan format berbeda. Inilah akar sebagian besar masalah di Bab 3.

---

## 3. Masalah Sistem Manual (Temuan)

**Metode:** wawancara dengan bagian gudang, penjual, dan keuangan, serta pemeriksaan sampel buku/Excel selama dua minggu. Ini **bukan audit formal**: sampel kecil, data self-reported, dan belum diverifikasi ke sistem sumber. Baseline final harus diukur pada tahap 1 proyek.

| No | Masalah | Detail | Contoh | Dampak |
|---|---|---|---|---|
| M1 | **Data tidak sinkron** | Stok yang sama dicatat di buku gudang, Excel gudang, dan Excel penjual | Pesanan 5 dus air mineral diterima 3 toko pada hari yang sama; stok nyata hanya 2 dus | Keluhan pelanggan, penjualan terbuang, kepercayaan turun |
| M2 | **Stok tidak nyata** | Tidak ada angka ketersediaan per barang per gudang; hitung fisik bulanan | Pengiriman dijanjikan untuk barang yang sudah diikat toko lain | Rata-rata 8 kejadian penjualan melebihi stok/bulan (estimasi) |
| M3 | **Data pelanggan terpecah** | "Toko Barokah" dan "Toko Barokah Cg. Slamet" adalah toko yang sama | Piutang terbagi dua baris, tagihan ganda, pelanggan protes | Piutang tak terbaca, total piutang tidak dapat dijumlahkan |
| M4 | **Kredit tanpa kendali** | Batas kredit dan tempo di kepala orang, bukan di sistem | Toko yang menunggak 3 bulan tetap diberi tempo baru | Piutang macet, arus kas tertahan |
| M5 | **Harga tidak konsisten** | Harga per satuan dan per jenjang dihitung manual; diskon "nanti" | Dua toko membeli dus yang sama dengan harga berbeda tanpa dasar aturan/pengesahan; harga lama dipakai setelah promo selesai | Laba tergerus, pelanggan merasa tidak adil, riwayat harga hilang |
| M6 | **Atribusi omzet/komisi kabur** | Omzet per penjual dihitung manual dari buku; toko bisa diklaim dua penjual | Dua penjual mengklaim toko yang sama; komisi diperebutkan | Konflik internal, penjual resign |
| M7 | **Laporan lambat & tidak ada** | Laporan bulanan dikumpulkan dari 7 Excel berbeda, dicocokkan manual | Laba-rugi keluar 3 hari setelah tutup bulan; tidak ada laporan per kota/kategori/penjual | Keputusan berbasis firasat, tren tidak terlihat |
| M8 | **Jejak audit minim** | Tidak tercatat siapa mengubah apa, kapan | Harga "bergeser" di Excel; tidak bisa dilacak siapa dan alasannya | Kecurigaan antar bagian, tidak dapat diaudit |
| M9 | **Satuan tidak terkendali** | Stok dalam PCS, jual dalam dus, harga dalam karton; konversi di kepala | Kesalahan konversi 1 karton = 5 dus (bukan 4) membuat selisih stok | Stock opname selalu "kurang", selisih tidak terjelaskan |
| M10 | **Buta multi-gudang** | Tidak tahu gudang mana yang memegang barang apa; transfer lewat telepon | Cabang Bandung kehabisan barang laris padahal pusat menumpuk | Peluang terbuang, transfer tergeser/rusak |
| M11 | **Kedaluwarsa & lot tidak terlacak** *(diketahui, di luar lingkup)* | Tidak ada pencatatan lot/tanggal kedaluwarsa per penerimaan | Barang mendekati kedaluwarsa terkirim lebih dahulu tanpa prioritas FEFO | Risiko retur, kerugian, dan keluhan pelanggan |

> **Catatan:** M11 sengaja dicatat sebagai **gap yang diketahui**, bukan diklaim terselesaikan. `spect.md` menyatakan tracking lot/kedaluwarsa di luar lingkup; laporan ini harus jujur menyebutkan risikonya.

---

## 4. Dampak Masalah (Estimasi)

Angka di bawah adalah **estimasi perencanaan** dari sampel dua minggu, bukan audit. Satuan dan basis perhitungan dinyatakan eksplisit agar tidak terjadi salah tafsir.

| Komponen | Estimasi | Basis perhitungan | Catatan |
|---|---|---|---|
| Penjualan yang hilang | ±2–3% dari omzet bulanan | Omzet Rp 600–800 juta/bulan → Rp 144–288 juta/tahun | Ini **omzet**, bukan laba; manfaat ekonomi adalah margin kotornya |
| Piutang macet | ±1,5–2% dari omzet periode | Rp 108–192 juta/tahun | Perlu divalidasi: apakah % omzet, % piutang, atau % piutang jatuh tempo |
| Selisih stock opname | ±2% nilai stok | Nilai stok ±Rp 1 miliar → ±Rp 20 juta/tahun | Target <0,5%, sehingga perbaikan yang wajar ±1,5% = Rp 15 juta/tahun |
| Tenaga kerja manual | ±12 hari-orang/bulan | 12 ÷ 22 hari kerja ≈ **0,55 FTE** | Setara Rp 16–26 juta/tahun pada gaji Rp 2,5–4 juta/bulan |
| Kerugian administratif lain | Tidak terukur | Tagihan ganda, sengketa komisi, retur berantakan | Terjadi tiap minggu menurut wawancara |
| Dampak strategis | Tidak terukur | Tidak dapat tumbuh tanpa menambah kekacauan | Setiap gudang/kota/volume baru memperparah masalah |

> **Penting:** angka “12 hari-orang/bulan” setara **0,55 FTE**, bukan 4,5–5 FTE. Jika hasil pengukuran baseline menunjukkan beban manual 2–5 FTE, angka manfaat tenaga kerja harus disesuaikan (lihat Bab 9).

---

## 5. Mengapa Basis Data (dan Bukan Perbaikan Spreadsheet)

Pertanyaan jujur dari bagian keuangan: *"Terus Excel-nya dibereskan saja, ya?"* Jawabannya: tidak cukup untuk skala dan risiko saat ini.

1. **Satu sumber kebenaran.** Basis data menaruh setiap rujukan (barang, pelanggan, harga, stok) di satu tempat. M1/M3 dapat dikendalikan karena tidak ada lagi salinan data yang hidup sendiri — dengan catatan Excel lama harus dihentikan sebagai sumber resmi.
2. **Konsistensi antar-data ditegakkan mesin.** Kunci asing memastikan pesanan tidak merujuk toko yang tidak ada; `CHECK` mencegah stok negatif per baris; kolom hasil hitung mencegah salah ketik. Aturan bisnis yang kompleks (batas kredit, tumpang-tindih harga, lingkaran atasan) tetap di aplikasi.
3. **Riwayat vs kondisi terkini.** Basis data memisahkan *master* (kondisi terkini) dari *transaksi* (riwayat peristiwa), dengan prinsip salinan: dokumen lama tidak berubah mengikuti master.
4. **Multi-pakai, satu data.** Stok yang sama dibaca form penjualan, gudang, dan laporan keuangan tanpa "dicocokkan" manual — asalkan aplikasi dan reporting tersedia.
5. **Relasional, bukan file.** Laporan per kota/kategori/penjual adalah penyambungan beberapa tabel, bukan pengisian ulang manual.
6. **Skalabilitas.** 500 → 5.000 pelanggan tidak mengubah model data, tetapi tetap memerlukan capacity planning, indexing, dan aplikasi yang memadai.

### 5.1 Alternatif yang Dipertimbangkan

| Alternatif | Kelebihan | Kekurangan | Kapan cocok |
|---|---|---|---|
| **Do nothing / perbaiki Excel** | Murah, cepat | Tidak scalable, tidak ada audit, risiko manusia tinggi | Hanya untuk jangka sangat pendek |
| **ERP/SaaS siap pakai** | Cepat, fitur luas, vendor menanggung maintenance | Lisensi berulang, kustomisasi terbatas, proses harus menyesuaikan aplikasi | Jika proses relatif standar dan waktu sangat ketat |
| **Basis data + aplikasi custom (usulan)** | Sesuai proses distribusi, kontrol kuat, data dimiliki sendiri | Biaya/waktu lebih besar, perlu tim/vendor, risiko proyek | Jika proses khas dan integrasi penting |
| **Hybrid: DB custom + aplikasi akuntansi siap pakai** | Fokus pada transaksi/distribusi; akuntansi memakai produk matang | Perlu integrasi, dua vendor, sinkronisasi | Jika tim kecil dan ingin mengurangi risiko |
| **Beli aplikasi distribusi + kustomisasi** | Lebih cepat dari build from scratch | Biaya kustomisasi, ketergantungan vendor | Jika ada produk yang cocok ≥70% |

**Rekomendasi:** lakukan **build vs buy** secara formal sebelum fase aplikasi. Basis data master tetap diperlukan sebagai fondasi, tetapi aplikasi transaksi/reporting tidak harus dibangun dari nol.

### 5.2 Mengapa MySQL/InnoDB

MySQL 8.0.16+ dipilih karena:
- InnoDB mendukung transaksi ACID, kunci asing, `CHECK`, dan kolom generated;
- biaya operasional dan lisensi relatif rendah;
- ekosistem luas, mudah dicari tenaga kerja;
- cocok untuk skala 500 pelanggan/2.000 SKU.

Alternatif yang perlu dipertimbangkan pada studi kelayakan: **PostgreSQL** (constraint dan tipe data lebih kaya), **MariaDB** (kompatibel), atau **managed MySQL** (mengurangi beban operasional). Untuk deployment baru, pertimbangkan **MySQL 8.4 LTS** dan kebijakan dukungan versi.

### 5.3 Prinsip Desain

- Master lebih dulu; transaksi merujuk master yang sudah ada.
- Salinan (snapshot) pada dokumen: nama pelanggan, harga, alamat, kategori.
- Kode stabil dan tidak dipakai ulang.
- Hapus lunak **jika kolom status tersedia**; tabel referensi tertentu tidak memilikinya dan dilindungi FK `RESTRICT`.
- Integritas dua lapis: struktur di basis data, aturan bisnis di aplikasi.
- Mutasi stok hanya lewat dokumen resmi (aturan aplikasi).
- Jejak audit minimal; log audit penuh di luar lingkup.

---

## 6. Mengapa Skema Diatur Seperti di `spect.md`

Prinsip: **tidak ada tabel yang hadir tanpa masalah bisnis yang diwakilinya.** Peta masalah (Bab 3) → tabel → tingkat penegakan:

| Masalah | Tabel utama | Mekanisme | Tingkat penegakan |
|---|---|---|---|
| M1 Data tidak sinkron | Seluruh master + dokumen transaksi + prinsip salinan | Setiap rujukan punya satu alamat tetap; dokumen menyimpan salinan saat dibuat | Struktur DB + disiplin aplikasi/organisasi |
| M2 Stok tidak nyata | `gudang` + `stok` | `qty_available` dihitung dari `qty_on_hand − qty_allocated` | DB (aritmetika) + aplikasi (alokasi, row lock) |
| M3 Pelanggan terpecah | `pelanggan` + `kontak` | Satu kode pelanggan = satu baris; banyak kontak lewat `kontak` | DB (PK) + prosedur dedup manual |
| M4 Kredit tak terkendali | `pelanggan` + `sales_order` + `sales_invoice` + `ar_payment` | `limit_kredit`, `top`, status `blocked`/`blacklist`; cek saat SO disetujui | Aplikasi (DB menyediakan data) |
| M5 Harga tak konsisten | `harga_jual` + `pricelist_pelanggan` + `satuan` + `konversi_satuan` | Harga per satuan/periode/jenjang; snapshot di detail SO | DB (riwayat) + aplikasi (prioritas & approval) |
| M6 Atribusi omzet/komisi | `karyawan` + `pelanggan` + `sales_order` | Toko punya sales/SPV; omzet dapat dihitung dari `sales_order_detail` | Data tersedia; **skema komisi di luar lingkup** |
| M7 Laporan lambat | `kategori_barang` + `kota` + `jurnal_umum` | Dimensi laporan distandarkan; jurnal satu pintu | DB (data) + reporting/BI + COA (di luar lingkup) |
| M8 Jejak audit minim | `tgl_dibuat`/`tgl_diubah` + `approved_by`/`recorded_by` | Jejak minimal di tabel kunci dan tabel transaksi | DB (sebagian) + aplikasi; **log penuh di luar lingkup** |
| M9 Satuan liar | `satuan` + `konversi_satuan` + `qty_basis` | Konversi per barang; detail dokumen menyimpan qty basis | DB (konversi) + aplikasi (validasi) |
| M10 Buta multi-gudang | `gudang` + `stok` + `stock_transfer` | Stok per barang per gudang; transfer dua tahap | DB (stok) + aplikasi (transaksi) |
| M11 Kedaluwarsa/lot | — | Tidak ada tabel lot/ED | **Di luar lingkup**; risiko dicatat di Bab 11 |

### 6.1 Keputusan Desain dan Alasannya

**a. Mengapa tabel master, bukan langsung tabel transaksi?**
Transaksi adalah peristiwa; master adalah referensi. Peristiwa tanpa referensi tidak bisa divalidasi — pesanan tidak bisa dicek stok/harga/batas kreditnya bila barang, pelanggan, dan harganya tidak punya alamat tetap. Master didahulukan; transaksi menyusul.

**b. Mengapa harga di tabel terpisah dari `barang`?**
Harga berubah per satuan, per jenjang (ecer/grosir), dan per periode (promosi). Menyimpan harga di baris barang berarti satu harga per barang dan riwayatnya hilang. Pemisahan memberi riwayat harga dan kemampuan promosi tanpa merusak data barang.

**c. Mengapa stok per (barang, gudang), bukan satu angka global?**
Perusahaan punya 3 gudang + area konsinyasi. Stok global akan buta lokasi (M10). Ketersediaan harus memisahkan *terkunci* dan *bebas* — dihitung, bukan diketik.

**d. Mengapa konversi satuan per barang, bukan global?**
Satu dus air mineral = 24 buah; satu dus mi instan bisa 40 buah. Rasio global akan salah total. Konversi harus melekat pada barang.

**e. Mengapa "tujuan barang" merujuk ke pelanggan, bukan kota?**
Tujuan yang bermakna bisnis adalah pelanggan utamanya — untuk harga khusus, riwayat, dan default. Kota tetap tercatat di alamat pelanggan dan dokumen pengiriman.

**f. Mengapa kode stabil dan hapus lunak?**
Dokumen lama menunjuk master. Jika toko dihapus keras, faktur lama menjadi tidak terbaca. Status `nonaktif`/`blacklist` mematikan entitas tanpa menghapus sejarah. **Catatan:** tidak semua tabel referensi punya kolom `status`; `departemen`, `satuan`, `konversi_satuan`, dan `kurs` tidak memilikinya. FK `ON DELETE RESTRICT` menjadi pengaman terakhir.

**g. Mengapa integritas dua lapis?**
Basis data menjamin struktur: tidak ada rujukan menggantung, stok tidak negatif per baris, nilai `CHECK` tidak dilanggar. Kebijakan bisnis — batas kredit, wewenang diskon, tumpang-tindih periode harga, lingkaran atasan, daftar hitam — ada di aplikasi karena bisa berubah tanpa mengubah struktur. **Jangan klaim DB menjamin tumpang-tindih harga atau batas kredit; keduanya aturan aplikasi.**

**h. Mengapa `kontak` dipisah dari `pelanggan`/`pemasok`?**
Satu toko punya pemilik, kepala gudang, dan bagian pembayaran — tiga orang untuk hal berbeda. Menambah kontak tidak boleh menambah baris toko (M3).

**i. Mengapa audit hanya minimal?**
`spect.md` memilih jejak audit minimal: `tgl_dibuat`/`tgl_diubah` di tabel kunci (`barang`, `pelanggan`, `stok`), serta `approved_by`/`recorded_by` di tabel transaksi. **Tidak ada `created_by`/`updated_by` di tabel master mana pun, dan tidak ada log audit penuh.** Jika kebutuhan audit penuh muncul, perlu tabel audit terpisah.

**j. Mengapa dokumen transaksi dipisah dari master?**
Dokumen menyimpan snapshot dan status peristiwa (draft → disetujui → selesai). Ini menjaga riwayat tetap utuh meskipun master berubah, dan memungkinkan kontrol persetujuan per dokumen.

---

## 7. Justifikasi Dokumen Transaksi

### 7.1 Mengapa 12 Dokumen, 23 Tabel

Setiap dokumen mewakili **satu peristiwa bisnis** yang harus dapat dilacak, disetujui, dan dipertanggungjawabkan. Pola umum: header + detail, status, `approved_by`, `tgl_dibuat`/`tgl_diubah`, serta efek stok/keuangan yang eksplisit.

| No | Dokumen (header + detail) | Tujuan | Kontrol utama | Efek stok | Efek keuangan |
|---|---|---|---|---|---|
| 1 | `purchase_order` | Komitmen beli ke pemasok | Approval, status, TOP, mata uang/kurs | Belum ada | Komitmen utang |
| 2 | `grn` | Penerimaan barang | Partial receipt, `qty_rusak`, QC | Stok masuk | Utang/akrual |
| 3 | `sales_order` | Komitmen jual ke pelanggan | Cek kredit, alokasi stok, snapshot harga, diskon | Alokasi (`qty_allocated`) | Piutang potensial |
| 4 | `delivery_order` | Pengiriman barang | Surat jalan, partial delivery, gudang sumber | Stok keluar | Dasar pengakuan penjualan |
| 5 | `sales_invoice` | Penagihan | Jatuh tempo, pajak, referensi DO | — | Piutang |
| 6 | `stock_transfer` | Perpindahan antar gudang | Dua tahap (kirim/terima), status transit | Keluar/masuk | — |
| 7 | `stock_opname` | Hitung fisik | Penghitung ≠ penyetuju, selisih | Penyesuaian | Selisih |
| 8 | `retur_penjualan` | Retur dari pelanggan | Approval, kondisi barang | Stok masuk (layak) | Kredit nota |
| 9 | `retur_pembelian` | Retur ke pemasok | Approval, klaim | Stok keluar | Debit nota |
| 10 | `ar_payment` | Pembayaran piutang | Alokasi ke invoice, `recorded_by` | — | Kas masuk |
| 11 | `ap_payment` | Pembayaran utang | Alokasi, mata uang, kurs | — | Kas keluar |
| 12 | `jurnal_umum` | Jurnal akuntansi | Seimbang debit/kredit, sumber dokumen | — | Buku besar |

### 7.2 Alur Purchase-to-Pay

`purchase_order` → persetujuan → `grn` (boleh sebagian) → `ap_payment`.

Kontrol:
- PO disetujui sebelum barang datang; `approved_by` tercatat.
- GRN mencatat qty diterima, qty rusak, dan keterangan; stok bertambah di gudang tujuan.
- Tiga arah cocok (PO–GRN–faktur pemasok) sebelum pembayaran.
- Retur pembelian mengurangi stok dan menyesuaikan utang.
- Pembayaran valuta asing mencatat `kode_mata_uang` + `kurs_terpakai`; selisih kurs ke jurnal (sesuai `spect.md` §4.11/§4.12).

### 7.3 Alur Order-to-Cash

`sales_order` → cek kredit + alokasi stok → `delivery_order` → `sales_invoice` → `ar_payment`.

Kontrol:
- Pelanggan harus aktif; `blocked`/`blacklist` ditolak.
- Piutang terbuka + total SO ≤ `limit_kredit`; jika lewat, status `menunggu_approval` dan hanya manajer/direktur yang boleh menyetujui.
- Stok dicek per barang; `qty_allocated` bertambah saat SO disetujui dengan row lock untuk mencegah dua pesanan mengunci stok yang sama.
- Harga di-resolve dari prioritas pricelist > promo > grosir > ecer, lalu **disalin** ke detail SO.
- Diskon di luar wewenang penjual naik ke atasan; `approved_by` tercatat.
- DO mengurangi `qty_on_hand` dan `qty_allocated`; invoice membentuk piutang; pembayaran dialokasikan ke invoice.

### 7.4 Stok Internal, Retur, dan Jurnal

- **Transfer:** dua tahap (kirim → terima) agar barang "di jalan" tidak hilang dari laporan; gudang transit digunakan bila diperlukan.
- **Opname:** penghitung dan penyetuju dipisahkan; selisih menjadi penyesuaian stok, bukan edit manual.
- **Retur:** retur penjualan menambah stok layak dan mengurangi piutang; retur pembelian mengurangi stok dan utang.
- **Jurnal:** setiap dokumen keuangan memiliki sumber; jurnal harus seimbang. **Chart of accounts dan jurnal multi-valuta belum termasuk lingkup.**

### 7.5 Yang Belum Tercakup

- `ddl_transaksi.sql` (23 tabel) — belum ada.
- Aplikasi/UI untuk input, approval, dan validasi.
- Lapisan reporting/BI.
- Chart of accounts dan jurnal multi-valuta.
- Lot/kedaluwarsa (FEFO).
- Skema komisi penjual.
- Log audit penuh.
- Integrasi barcode, e-commerce, payment gateway, bank, dan e-Faktur.

---

## 8. Manfaat yang Diharapkan & Indikator Keberhasilan

### 8.1 Manfaat

| Aspek | Sebelum (manual) | Target | Catatan |
|---|---|---|---|
| Waktu laporan bulanan | 3 hari kerja | < 10 menit | Tercapai **setelah** lapisan reporting/BI tersedia |
| Kejadian penjualan melebihi stok | ±8/bulan (estimasi) | 0 yang lolos ke DO | Aplikasi menolak + row lock; DB mencegah stok negatif per baris |
| Selisih stock opname | ±2% nilai stok | < 0,5% | Bergantung disiplin opname |
| Pelanggan duplikat | Tidak terhitung | 0 duplikat kode aktif | Dedup manual + validasi saat input; belum ada unique business key |
| Pelanggaran batas kredit | Rutin, tak terlihat | Ditolak/ditahan + approval tercatat | Aturan aplikasi; DB menyediakan data |
| Inkonsistensi harga | Rutin | 100% harga tervalidasi terhadap aturan prioritas + riwayat | Bukan berarti semua pelanggan mendapat harga sama |
| Sengketa atribusi omzet | Tiap 1–2 bulan | Omzet per penjual dapat dihitung ulang | Skema komisi tetap di luar lingkup |
| Jejak perubahan | Minim | Jejak audit minimal (tabel kunci + transaksi) | Log audit penuh di luar lingkup |

### 8.2 Rencana Pengukuran KPI

| KPI | Baseline | Target | Sumber data | Frekuensi | Owner |
|---|---|---|---|---|---|
| Waktu penyusunan laporan bulanan | 3 hari | < 10 menit | Log reporting | Bulanan | Finance |
| Insiden overselling | ±8/bulan | 0 | `delivery_order` vs `stok` | Bulanan | Gudang |
| Selisih opname | ±2% | < 0,5% | `stock_opname` | Bulanan | Gudang |
| Duplikasi pelanggan | Tidak terukur | 0 kode ganda | `pelanggan` | Bulanan | Sales |
| Pelanggaran kredit | Tidak terukur | 0 yang lolos tanpa approval | `sales_order` | Bulanan | Finance |
| Harga di luar aturan | Tidak terukur | 0 | `sales_order_detail` vs `harga_jual`/`pricelist` | Bulanan | Finance |
| Kelengkapan data master | Tidak terukur | ≥ 98% field wajib terisi | Audit data | Bulanan | Data owner |
| Adopsi pengguna | 0 | ≥ 90% transaksi via sistem | Log aplikasi | Bulanan | PM |

### 8.3 Kriteria Keberhasilan Proyek

1. Seluruh 16 tabel master terisi data awal yang tervalidasi.
2. DDL transaksi (23 tabel) selesai dan lulus kasus uji di `spect.md`.
3. Alur pesanan → pengiriman → tagih dan beli → terima → bayar berjalan utuh di UAT.
4. Laporan keuangan dapat direkonsiliasi dengan sumber lama.
5. Pengguna kunci terlatih dan memberi sign-off.
6. KPI di 8.2 diukur pada 3, 6, dan 12 bulan setelah go-live.

---

## 9. Analisis Biaya-Manfaat

> **Cara membaca:** semua angka adalah estimasi perencanaan (order of magnitude), bukan audit. Angka final harus divalidasi dengan data aktual dan penawaran vendor. Perhitungan memakai rentang, bukan angka tunggal.

### 9.1 Asumsi Dasar

| Asumsi | Nilai | Sumber/catatan |
|---|---|---|
| Omzet | Rp 600–800 juta/bulan (Rp 7,2–9,6 miliar/tahun) | Estimasi manajemen; perlu validasi |
| Margin kotor | 12–18% | Asumsi FMCG distributor; perlu validasi |
| Nilai stok | ±Rp 1 miliar | Estimasi; perlu opname |
| Pelanggan / SKU / pemasok / gudang | 500 / 2.000 / 30 / 3 | Profil perusahaan |
| Karyawan | ±40–42 | Profil perusahaan |
| Beban manual | 12 hari-orang/bulan = 0,55 FTE | Sampel dua minggu; perlu baseline |
| Gaji per FTE | Rp 2,5–4 juta/bulan | Estimasi; sesuaikan dengan payroll |
| Recovery penjualan hilang | 50–70% | Asumsi |
| Penurunan bad debt | 30–50% | Asumsi |
| Discount rate (NPV) | 10% | Asumsi |
| Kontingensi biaya | 10% | Praktik umum |

### 9.2 Manfaat Tahunan

| Komponen | Rumus | Pesimis | Dasar | Optimis |
|---|---|---|---|---|
| Penjualan hilang yang dipulihkan | omzet × % hilang × recovery × margin kotor | Rp 8,6 juta | Rp 19,4 juta | Rp 36,3 juta |
| Penurunan bad debt | bad debt × % penurunan | Rp 32,4 juta | Rp 60,0 juta | Rp 96,0 juta |
| Penurunan selisih opname | (2% − 0,5%) × nilai stok | Rp 15,0 juta | Rp 15,0 juta | Rp 15,0 juta |
| Penghematan tenaga kerja | FTE × 12 × gaji/FTE | Rp 16,4 juta (0,55 FTE) | Rp 60,0 juta (2 FTE) | Rp 135–240 juta (4,5–5 FTE) |
| **Total manfaat/tahun** | | **±Rp 72 juta** | **±Rp 154 juta** | **±Rp 282–387 juta** |

**Catatan penting:**
- Manfaat penjualan hilang dihitung dari **margin kotor**, bukan omzet. Menghitung omzet sebagai manfaat akan menggelembungkan angka sekitar 5–8 kali.
- Manfaat bad debt adalah **pengurangan kerugian**, bukan seluruh nilai piutang.
- Manfaat tenaga kerja sangat sensitif: 0,55 FTE ≠ 4,5–5 FTE. Baseline harus diukur sebelum proyek.
- Manfaat tahun pertama biasanya belum penuh; gunakan ramp-up 50% / 80% / 100% untuk tahun 1–3.

### 9.3 Biaya

| Komponen | Rentang | Keterangan |
|---|---|---|
| Pengembangan (spek → DDL/DML/DCL → aplikasi inti) | Rp 250–500 juta | 1 arsitek/DBA + 2 developer + PM/QA paruh waktu, 3–4 bulan; harga vendor dapat berbeda |
| Migrasi & pembersihan data | Rp 50–100 juta | 500 pelanggan, 2.000 barang, dedup, validasi |
| Pelatihan & pendampingan | Rp 25–50 juta | 40 karyawan, 1 bulan |
| Infrastruktur | Rp 20–40 juta sekali + Rp 18–36 juta/tahun | Server/cloud, backup, monitoring |
| Pemeliharaan & pengembangan lanjutan | Rp 60–120 juta/tahun | 0,5–1 FTE |
| Kontingensi 10% | Rp 35–70 juta | Risiko scope/cost overrun |
| **Investasi awal (tahun 0–1, tanpa pemeliharaan tahunan)** | **±Rp 0,38–0,76 miliar** | Termasuk kontingensi; pemeliharaan dan infrastruktur berulang masuk biaya berulang; belum termasuk aplikasi reporting/BI yang lebih luas |
| **Biaya berulang/tahun** | **±Rp 0,08–0,16 miliar** | Infrastruktur + pemeliharaan |

> Jika perusahaan memilih **ERP/SaaS siap pakai**, biaya lisensi dan implementasi bisa berbeda; bandingkan pada studi build vs buy. Jika memilih **build penuh** dengan vendor besar, biaya bisa melebihi rentang di atas.

### 9.4 Payback dan NPV

Asumsi: manfaat tahun 1 = 50% dari manfaat stabil; tahun 2 = 80%; tahun 3+ = 100%. Biaya awal di atas (tanpa pemeliharaan tahunan); biaya berulang tahun 2+.

| Skenario | Manfaat stabil/tahun | Biaya awal (tahun 0–1) | Biaya berulang/tahun | Payback sederhana | Catatan |
|---|---|---|---|---|---|
| Pesimis | ±Rp 72 juta | ±Rp 0,76 miliar | ±Rp 0,16 miliar | Tidak tercapai | Manfaat < biaya berulang |
| Dasar | ±Rp 154 juta | ±Rp 0,57 miliar | ±Rp 0,08–0,12 miliar | ±8–17 tahun | 8–10 tahun bila biaya berulang di sisi rendah; 17 tahun bila di sisi tinggi |
| Optimis | ±Rp 282–387 juta | ±Rp 0,38 miliar | ±Rp 0,08 miliar | ±2–4 tahun | Perlu manfaat tenaga kerja ≥2 FTE |

**Kesimpulan finansial:**
- Klaim "balik modal sebelum akhir tahun ke-2" **tidak dapat dipertahankan** dengan asumsi yang wajar.
- Pada skenario optimis, payback **2–4 tahun**; pada skenario dasar, **8–17 tahun** (8–10 tahun bila biaya berulang di sisi rendah).
- Pada skenario pesimis, proyek **tidak layak secara finansial murni**; keputusan harus bertumpu pada manfaat strategis/pengurangan risiko atau menunda lingkup.
- Pelepasan modal kerja (mis. penurunan stok 10% = Rp 100 juta, penurunan piutang 5 hari ≈ Rp 100 juta) dapat memperbaiki arus kas, tetapi **bukan laba** dan tidak boleh dicampur ke manfaat tahunan.

### 9.5 Sensitivitas

| Variabel | Rentang | Dampak |
|---|---|---|
| Biaya pengembangan | ±30% | Paling sensitif; kenaikan 30% menunda payback >1 tahun |
| Manfaat tenaga kerja | 0,55–5 FTE | Sangat besar; baseline wajib diukur |
| Margin kotor | 10–20% | Mengubah manfaat penjualan hilang 2× |
| Recovery penjualan hilang | 30–70% | Mengubah manfaat 2,3× |
| Penurunan bad debt | 20–60% | Mengubah manfaat 3× |
| Biaya berulang | ±30% | Menentukan layak/tidaknya skenario dasar |
| Ramp-up manfaat | 30/60/100% vs 50/80/100% | Menunda payback 1–2 tahun |

### 9.6 NPV Ringkas

Dengan discount rate 10%, NPV 5 tahun sangat bergantung pada skenario:
- **Optimis:** NPV positif moderat (perkiraan Rp 0,3–0,7 miliar).
- **Dasar:** NPV negatif dalam 5 tahun; mendekati nol pada horizon 10+ tahun bila biaya berulang di sisi rendah.
- **Pesimis:** NPV negatif.

Karena rentangnya lebar, keputusan sebaiknya memakai **phased investment**: mulai dari fondasi master + DDL transaksi (biaya kecil), lalu lanjut ke aplikasi/reporting hanya setelah baseline dan manfaat terukur.

---

## 10. Tata Kelola Data (RACI)

Basis data tanpa pemilik data akan kembali menjadi "Excel milik orang lain" — hanya kali ini lebih cepat rusak. Setiap master data punya **pemilik (Accountable)** dan **pengisi (Responsible)**.

### 10.1 Pemilik Master Data

| Master data | Pemilik (A) | Pengisi (R) | Konsultasi (C) | Informasi (I) | User DCL saat ini | Catatan |
|---|---|---|---|---|---|---|
| `departemen`, `karyawan` | HRD | Admin kepegawaian | Bagian terkait | Seluruh pegawai | Belum ada user HRD khusus; sementara `dist_admin` | Perlu user/role HRD atau prosedur delegasi |
| `kota` | Admin sistem | Admin sistem (impor BPS) | — | Seluruh bagian | `dist_admin` | — |
| `pemasok` | Bagian keuangan | Bagian keuangan | Pembelian | Gudang | `dist_finance` | — |
| `barang`, `satuan`, `konversi_satuan`, `kategori_barang` | Bagian supply chain | Pembelian | Keuangan (harga) | Penjualan, gudang | Belum ada user supply chain; sementara `dist_admin` | Perlu user/role supply chain |
| `pelanggan`, `kontak` | Kepala penjualan | Sales | Keuangan (kredit) | Gudang, pengiriman | `dist_sales`, `dist_spv` | Sales dapat UPDATE semua kolom; batasi limit/status via view/prosedur |
| `gudang`, `stok` | Kepala gudang | Gudang (lewat transaksi resmi) | Keuangan | Supply chain | `dist_gudang`, `dist_manajer` | DCL memberi gudang INSERT/UPDATE langsung `stok`; sebaiknya dicabut dan lewat prosedur |
| `harga_jual`, `pricelist_pelanggan` | Bagian keuangan | Keuangan (dasar), sales (khusus) | Manajer, direktur | Seluruh bagian | `dist_finance`, `dist_spv` | Sales hanya SELECT `pricelist`; belum sesuai RACI |
| `mata_uang`, `kurs` | Bagian keuangan | Keuangan (input harian) | — | Seluruh bagian | `dist_finance` (kurs); `mata_uang` hanya admin/direktur | Perlu grant atau klarifikasi kepemilikan |

### 10.2 Aturan Tata Kelola

1. **Satu pemilik per master.** Perubahan hanya sah lewat pemilik atau delegasi tertulis.
2. **Hak akses per peran.** DCL harus diselaraskan dengan RACI; jangan hanya mengandalkan komentar "dibatasi aplikasi".
3. **Persetujuan tercatat.** Tabel transaksi punya `approved_by`/`recorded_by`. `harga_jual` **tidak** punya `approved_by`; `pricelist_pelanggan` memakai `kode_sales` sebagai pengaju/pengesah. Jika approval harga di bawah harga pokok wajib, tambahkan kolom/prosedur.
4. **SLA data rujukan.** Kurs diinput 1×/hari kerja; promo punya tanggal mulai/akhir; dedup pelanggan dicek bulanan.
5. **Kualitas data awal** adalah tanggung jawab tiap bagian, bukan proyek IT.
6. **Penyelesaian beda pendapat** oleh pemilik master; keputusan dicatat; data bersejarah tidak diubah.
7. **Perbaikan DCL yang disarankan:**
   - Tambah user/role `dist_supplychain` dan `dist_hrd` (atau delegasikan resmi ke `dist_admin`).
   - Cabut `INSERT, UPDATE` langsung `stok` dari `dist_gudang`; gunakan stored procedure/transaksi resmi.
   - Batasi `UPDATE` sales pada `pelanggan` (kolom `limit_kredit`, `status`, `kode_sales`, `kode_spv` hanya oleh SPV/manajer) melalui view/column privilege.
   - Beri `dist_finance` hak tulis `mata_uang` atau nyatakan admin sebagai pemilik.
   - Tambah `approved_by`/`tgl_disetujui` pada `harga_jual` jika approval harga wajib.

### 10.3 Metrik Kualitas Data

| Dimensi | Metrik | Target | Owner | Frekuensi |
|---|---|---|---|---|
| Kelengkapan | % field wajib terisi | ≥ 98% | Data owner | Bulanan |
| Akurasi | % sampel cocok dengan sumber | ≥ 95% | Data owner | Bulanan |
| Duplikasi | % pelanggan duplikat | 0% | Sales | Bulanan |
| Ketepatan waktu | Kurs diinput sebelum 10.00 | ≥ 95% | Finance | Harian |
| Konsistensi | Harga SO sesuai aturan prioritas | 100% | Finance | Bulanan |
| Keunikan | Barcode ganda | 0 | Supply chain | Bulanan |

---

## 11. Batasan Lingkup, Asumsi, dan Risiko

### 11.1 Status Implementasi

| Komponen | Status | Keterangan |
|---|---|---|
| Spesifikasi master + transaksi (`spect.md`) | Selesai | 16 master + 12 dokumen/23 tabel |
| ERD (`erd.md`) | Selesai | Chen, master + transaksi |
| DDL master (`ddl_master.sql`) | Selesai | 16 tabel + trigger + constraint |
| Seed master (`dml_seed.sql`) | Selesai (contoh) | Data ilustratif; perlu data nyata |
| DCL (`dcl_contoh.sql`) | Selesai (contoh) | 8 user; perlu penyelarasan RACI |
| DDL transaksi (`ddl_transaksi.sql`) | Belum | Mengacu `spect.md` §4 |
| Aplikasi/UI | Belum / di luar lingkup | Diperlukan untuk manfaat operasional |
| Reporting/BI | Belum / di luar lingkup | Diperlukan untuk target <10 menit |
| Integrasi (barcode, bank, e-Faktur) | Belum / di luar lingkup | Perlu roadmap |
| Log audit penuh | Di luar lingkup | Jejak minimal saja |
| Chart of accounts / jurnal multi-valuta | Di luar lingkup | Jurnal tanpa COA belum bisa laba-rugi |
| Lot/kedaluwarsa | Di luar lingkup | Risiko FMCG dicatat |
| Skema komisi | Di luar lingkup | Data omzet tersedia |

### 11.2 Di Dalam vs Di Luar Lingkup

**Di dalam lingkup dokumen ini:**
- 16 tabel master + 12 dokumen transaksi (23 tabel) beserta relasi, batasan, dan kasus uji.
- ERD master + transaksi.
- DDL master, seed contoh, DCL contoh.
- Justifikasi, analisis kebutuhan, RACI, risiko, dan rencana implementasi.

**Di luar lingkup (dokumen/file berikutnya):**
- `ddl_transaksi.sql`.
- Aplikasi/UI, reporting/BI, integrasi.
- Migrasi data aktual dan cutover.
- Log audit penuh, COA, jurnal multi-valuta.
- Lot/kedaluwarsa, skema komisi.
- Multi-pemasok per barang, multi-peran per karyawan.

### 11.3 Asumsi & Dependensi

| Asumsi/Dependensi | Dampak jika salah |
|---|---|
| Omzet Rp 600–800 juta/bulan | Benefit dan payback berubah proporsional |
| Margin kotor 12–18% | Manfaat penjualan hilang berubah 1,5× |
| Nilai stok ±Rp 1 miliar | Manfaat opname berubah |
| Beban manual 0,55 FTE | Manfaat tenaga kerja bisa jauh lebih besar/kecil |
| Data awal dapat dimigrasi & didedup | Proyek tertunda; kualitas laporan turun |
| Manajemen mendukung & user mau berubah | Adopsi gagal; manfaat tidak terwujud |
| Vendor/developer tersedia | Timeline dan biaya berubah |
| Infrastruktur & jaringan memadai | Kinerja aplikasi buruk |
| Regulasi pajak/akuntansi stabil | Perubahan desain |

### 11.4 Risiko

| Risiko | Prob. | Dampak | Owner | Mitigasi | Trigger |
|---|---|---|---|---|---|
| Kualitas data awal buruk | Tinggi | Tinggi | Data owner | Profiling, dedup, validasi, sign-off | >5% data gagal validasi |
| Adopsi pengguna rendah | Sedang | Tinggi | Manajemen | Champion, pelatihan, KPI adopsi | <70% transaksi via sistem |
| Scope creep | Tinggi | Tinggi | Sponsor | Change control, phased scope | Permintaan fitur di luar baseline |
| Cost overrun | Sedang | Tinggi | PM | Kontingensi 10%, vendor fixed-price | >10% di atas anggaran |
| Ketergantungan satu orang | Sedang | Tinggi | PM | Dokumentasi, pairing, handover | Bus factor 1 |
| Kebocoran data/privasi | Rendah–sedang | Tinggi | IT/Security | Akses minimum, enkripsi, backup, UU PDP | Insiden akses |
| Performa/capacity | Sedang | Sedang | DBA | Index, load test, arsip | Query > SLA |
| Vendor lock-in | Sedang | Sedang | Sponsor | Data portability, open format | Biaya lisensi naik |
| Manfaat tidak terwujud | Sedang | Tinggi | Sponsor | KPI, baseline, review 3/6/12 bulan | KPI di bawah target |
| Regulasi berubah | Rendah | Sedang | Finance | Pemantauan, desain fleksibel | Perubahan tarif/format |
| Gap lot/kedaluwarsa | Tinggi | Sedang–tinggi | Supply chain | Prosedur FEFO manual, roadmap lot | Retur karena ED |
| Gap reporting/BI | Tinggi | Tinggi | Sponsor | Masukkan ke roadmap/biaya | Laporan tidak tersedia |
| Ketidaksesuaian RACI–DCL | Tinggi | Sedang | IT/HRD | Audit akses, user/role baru | Audit menemukan akses berlebih |

---

## 12. Rencana Implementasi & Pengukuran

### 12.1 Rencana Bertahap

| Fase | Aktivitas | Durasi | Output |
|---|---|---|---|
| 0 | Fondasi master: spek, ERD, DDL master, seed, DCL | Selesai | Artefak master |
| 1 | DDL transaksi + kasus uji + seed transaksi | 2–4 minggu | `ddl_transaksi.sql`, test report |
| 2 | Aplikasi inti: order-to-cash, purchase-to-pay, stok | 3–5 bulan | MVP aplikasi |
| 3 | Reporting/BI + rekonsiliasi | 1–2 bulan | Laporan |
| 4 | Migrasi data + UAT + parallel run | 1–2 bulan | Data tervalidasi, sign-off |
| 5 | Pelatihan + go-live | 1 bulan | Pengguna terlatih |
| 6 | Post-go-live support + review KPI | 3 bulan | Laporan manfaat |

> Total untuk **sistem penuh** ±7–11 bulan; untuk **basis data saja** (fase 0–1) ±1–2 bulan. Timeline sangat bergantung pada build vs buy.

### 12.2 Milestone & Deliverable

1. Master DDL/seed/DCL — selesai.
2. DDL transaksi + test cases — fase 1.
3. Aplikasi MVP — fase 2.
4. Laporan — fase 3.
5. Data migrasi tervalidasi — fase 4.
6. UAT sign-off — fase 4.
7. Go-live — fase 5.
8. Post-implementation review — fase 6.

### 12.3 Cutover & Rollback

- **Parallel run** minimal 1 bulan: sistem lama dan baru berjalan bersamaan untuk transaksi kunci.
- **Freeze period** sebelum cutover: tidak ada perubahan master.
- **Rekonsiliasi** saldo stok, piutang, utang, dan jurnal.
- **Rollback plan:** backup penuh, prosedur kembali ke sistem lama, kriteria rollback (mis. >2% selisih stok).
- **Uji restore** backup sebelum go-live.

### 12.4 Pengukuran Manfaat

- Baseline diukur sebelum fase 2.
- KPI di 8.2 diukur bulanan.
- Review manfaat pada 3, 6, dan 12 bulan.
- Hentikan/ubah lingkup jika KPI tidak menunjukkan perbaikan.

---

## 13. Kesimpulan & Rekomendasi

Sistem pencatatan manual yang tersebar tidak lagi sanggup menopang skala 500 pelanggan dan 2.000 kode barang. Masalah M1–M10 saling terkait: data terpecah, stok buta, kredit tak terkendali, harga tidak konsisten, laporan lambat, dan jejak audit minim. M11 (lot/kedaluwarsa) adalah gap yang diketahui dan harus dikelola sebagai risiko.

Basis data master + transaksi menjawab sebagian besar masalah tersebut melalui:
- satu sumber kebenaran untuk master;
- salinan (snapshot) pada dokumen;
- stok per barang per gudang;
- konversi satuan per barang;
- riwayat harga dan pricelist;
- kontrol persetujuan dan status dokumen;
- dimensi laporan yang distandarkan.

Namun, **basis data saja bukan sistem yang siap pakai**. Manfaat operasional seperti cek kredit otomatis, penolakan overselling, dan laporan <10 menit memerlukan **aplikasi dan lapisan reporting**. Laporan ini tidak boleh menjanjikan manfaat tersebut tanpa memasukkan biaya dan waktu aplikasi/reporting.

**Rekomendasi:**

1. **Setujui fondasi master** yang sudah dibangun dan selesaikan `ddl_transaksi.sql` beserta kasus ujinya.
2. **Putuskan build vs buy** untuk aplikasi/reporting sebelum komitmen biaya besar; jangan menganggap DB saja cukup.
3. **Terapkan investasi bertahap**: master → transaksi → order-to-cash/stok → reporting → migrasi/go-live.
4. **Perbaiki tata kelola**: selaraskan RACI–DCL, tambah user/role yang kurang, batasi akses kolom, cabut grant langsung `stok`, dan tambah approval harga jika diwajibkan.
5. **Ukur baseline dan KPI** sebelum proyek, lalu review pada 3/6/12 bulan.
6. **Kelola gap yang diketahui**: lot/kedaluwarsa, COA/jurnal multi-valuta, log audit penuh, skema komisi, dan reporting.
7. **Jangan gunakan klaim payback <2 tahun**; gunakan skenario optimis 2–4 tahun dan skenario dasar 8–17 tahun (8–10 tahun bila biaya berulang rendah), dengan syarat biaya dan manfaat tenaga kerja terukur.

**Keputusan yang diminta:** menyetujui fase 1 (DDL transaksi + kasus uji) dan anggaran fase 2, menunjuk sponsor proyek serta pemilik data, dan menetapkan baseline KPI sebelum implementasi.

---

## Lampiran A. Glosarium

| Istilah | Arti |
|---|---|
| FMCG | Fast-Moving Consumer Goods (barang konsumsi cepat laku) |
| SKU | Stock Keeping Unit (kode barang) |
| TOP | Terms of Payment (tempo pembayaran) |
| GRN | Goods Receipt Note (bukti penerimaan barang) |
| SO / DO / INV | Sales Order / Delivery Order / Invoice |
| AR / AP | Accounts Receivable / Accounts Payable (piutang / utang) |
| RACI | Responsible, Accountable, Consulted, Informed |
| FTE | Full-Time Equivalent (setara satu orang penuh waktu) |
| COA | Chart of Accounts (daftar akun) |
| FEFO | First Expired, First Out |
| UU PDP | Undang-Undang Perlindungan Data Pribadi |
| NPV | Net Present Value |
| DCL | Data Control Language (GRANT/REVOKE) |

## Lampiran B. Register Asumsi

| No | Asumsi | Nilai | Validasi |
|---|---|---|---|
| A1 | Omzet bulanan | Rp 600–800 juta | Data penjualan 12 bulan |
| A2 | Margin kotor | 12–18% | Laporan laba-rugi |
| A3 | Nilai stok | ±Rp 1 miliar | Opname |
| A4 | Beban manual | 12 hari-orang/bulan (0,55 FTE) | Time study |
| A5 | Gaji per FTE | Rp 2,5–4 juta/bulan | Payroll |
| A6 | Recovery penjualan hilang | 50–70% | Pilot |
| A7 | Penurunan bad debt | 30–50% | Data aging |
| A8 | Discount rate | 10% | Kebijakan perusahaan |
| A9 | Kontingensi | 10% | Praktik proyek |
| A10 | Ramp-up manfaat | 50/80/100% | Review 3/6/12 bulan |

## Lampiran C. Rumus Perhitungan

- **Manfaat penjualan hilang** = omzet × % penjualan hilang × recovery × margin kotor.
- **Manfaat bad debt** = bad debt × % penurunan.
- **Manfaat opname** = (selisih saat ini − target) × nilai stok.
- **Manfaat tenaga kerja** = FTE × 12 × gaji per FTE.
- **Payback** = biaya investasi awal ÷ (manfaat tahunan − biaya berulang tahunan).
- **NPV** = Σ (arus kas tahun t ÷ (1 + r)^t) − investasi awal.

## Lampiran D. Referensi

- `spect.md` — spesifikasi 16 tabel master + 12 dokumen transaksi (23 tabel), relasi, batasan, kasus uji.
- `erd.md` — ERD notasi Chen, master + transaksi.
- `ddl_master.sql` — DDL 16 tabel master, trigger, constraint.
- `dml_seed.sql` — seed data master.
- `dcl_contoh.sql` — contoh peran dan hak akses.
- `README.md` — ringkasan repo dan cara pakai.
- Wawancara internal bagian gudang, penjualan, dan keuangan (Desember 2026).
- Sampel buku/Excel dua minggu (Desember 2026).

---

*Dokumen ini adalah revisi 1 dari laporan justifikasi. Angka dan klaim yang bersifat estimasi harus divalidasi sebelum digunakan untuk keputusan investasi final.*
