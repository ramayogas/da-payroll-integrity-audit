# 📊 Payroll Integrity Audit: Deteksi Anomali Absensi & Penggajian Berbasis Data

[![SQL](https://img.shields.io/badge/Language-SQL-blue.svg)](https://en.wikipedia.org/wiki/SQL)
[![Data Analytics](https://img.shields.io/badge/Analytics-Statistical-orange.svg)]()
[![Business Intelligence](https://img.shields.io/badge/BI-Visualization-green.svg)]()

## 📌 Project Overview
Proyek ini berfokus pada audit integritas sistem penggajian (*payroll*) dan kehadiran (*attendance*) karyawan menggunakan pendekatan berbasis data. Menggunakan kombinasi **Analisis Statistik, SQL Querying, dan Visualisasi Business Intelligence**, proyek ini dirancang untuk mendeteksi berbagai bentuk risiko *fraud*, kebocoran finansial (*revenue leakage*), dan inefisiensi operasional pada proses internal HR dan Keuangan perusahaan.

---

## 💼 Business Problem & Audit Objectives
Sistem penggajian tradisional rawan terhadap manipulasi dan *human error* jika tidak diaudit secara berkala. Manajemen membutuhkan visibilitas penuh dan deteksi otomatis terhadap indikasi kecurangan dan ketidakwajaran. Proyek ini menjawab kebutuhan tersebut dengan berfokus pada 4 pilar anomali utama:

1. **Ghost Employees:** Mengidentifikasi akun karyawan aktif yang menerima gaji, namun tidak memiliki catatan aktivitas pekerjaan atau kehadiran riil.
2. **Manipulasi Jam Kerja (Timesheet Fraud):** Mendeteksi lonjakan jam lembur (*overtime*) yang tidak wajar atau pola kehadiran yang tidak masuk akal (misal: log masuk/keluar di luar jam operasional).
3. **Duplikasi Pembayaran (Duplicate Payments):** Menyaring kesalahan sistem atau kesengajaan transfer ganda pada nomor rekening atau komponen tunjangan yang sama di periode yang sama.
4. **Inkonsistensi Absensi vs Slip Gaji:** Memastikan total hari kerja/jam lembur yang tercatat di mesin absensi (*biometric/log system*) sinkron 100% dengan nominal tunjangan dan gaji pokok yang dibayarkan pada slip gaji.

---

## 🗄️ Relational Database & Data Structures
Analisis ini didasarkan pada dataset replika industri yang mencakup beberapa tabel relasional utama berikut:

* **`karyawan`** (Master data karyawan: ID, nama, status, posisi, tanggal masuk, nomor rekening).
* **`data_kehadiran`** (Log mesin absensi: ID log, ID karyawan, tanggal, jam_masuk, jam_keluar).
* **`master_gaji`** (Skema remunerasi: ID karyawan, gaji_pokok, tunjangan_makan, rate_lembur).
* **`slip_gaji`** (Transaksional penggajian bulanan: ID slip, periode, ID karyawan, total_lembur, potongan, total_gaji_diterima).

---

## 🛠️ Data Analytics & SQL Techniques Used
Untuk membongkar anomali data di atas, teknik SQL tingkat lanjut dan metodologi statistik berikut diaplikasikan:

* **Window Functions (`RANK()`, `ROW_NUMBER()`, `SUM() OVER`):** Digunakan untuk melacak perulangan transaksi/rekening ganda dan menganalisis tren kehadiran bulanan.
* **Conditional Aggregation (`CASE WHEN`):** Mengklasifikasikan kategori pelanggaran jam kerja dan menetapkan bendera (*flagging*) risiko *low/medium/high*.
* **Common Table Expressions (CTEs) & Subqueries:** Menyederhanakan query berlapis untuk mencocokkan data agregasi kehadiran dengan data transaksi slip gaji.
* **Statistical Thresholding (Z-Score / IQR):** Menerapkan batas deviasi standar untuk mendeteksi pencilan (*outliers*) pada jam kerja dan pembayaran lembur di atas rata-rata kelompok departemen.
* **Advanced Joins (`LEFT JOIN`, `INNER JOIN`):** Menghubungkan tabel karyawan dengan kehadiran untuk mencari *mismatch* (misal: karyawan digaji tapi *zero attendance*).

---

## 🚀 Project Structure & Query Workflow
Repositori ini disusun secara modular berdasarkan urutan eksekusi skrip audit untuk mempermudah replikasi:

* 📂 `1_database_setup.sql` ➡️ Inisialisasi skema database, tabel relasional, dan penentuan constraints.
* 📂 `2_data_cleaning.sql` ➡️ Penanganan data duplikat, standarisasi format tanggal/waktu, dan penanganan nilai kosong (*null handling*).
* 📂 `3_ghost_employee_detection.sql` ➡️ Query khusus investigasi akun karyawan siluman.
* 📂 `4_timesheet_fraud_analysis.sql` ➡️ Analisis statistik pencilan jam kerja dan investigasi pola *overtime* tidak wajar.
* 📂 `5_duplicate_payment_audit.sql` ➡️ Deteksi transfer ganda berbasis nomor rekening dan anomali tunjangan ganda.
* 📂 `6_attendance_payroll_reconciliation.sql` ➡️ Rekonsiliasi akhir data kehadiran vs komponen slip gaji bulanan.

---

## 📈 Key Insights & Audit Findings (Simulation)
Berikut adalah visualisasi awal temuan taktis yang dihasilkan dari query audit data:

1. **Indikasi Ghost Employee:** Ditemukan **X%** dari total karyawan menerima kompensasi penuh pada Q1 tanpa memiliki catatan log kehadiran tunggal di mesin absensi.
2. **Overtime Outliers:** Departemen *[Nama Departemen]* menunjukkan deviasi rata-rata jam lembur sebesar **+2.5 Std Dev** dibandingkan departemen lain, dengan pola jam keluar tepat 1 menit sebelum batas sistem otomatis.
3. **Kebocoran Dana Pembayaran Ganda:** Berhasil memetakan potensi kerugian sebesar **[Rp XX.XXX.XXX]** akibat adanya ID transaksi slip gaji berbeda namun mengarah ke *bank account number* yang identik pada hari pemrosesan yang sama.

---

## 📊 Business Intelligence Dashboard
Hasil dari query SQL ini kemudian diintegrasikan ke dalam Dashboard Interactive Business Intelligence (seperti Power BI / Tableau) untuk kebutuhan pemantauan rutin tim Internal Audit dan HR Compliance:

* **Executive Integrity Scorecard:** Metrik kepatuhan penggajian perusahaan secara general.
* **Anomaly Heatmap:** Peta sebaran departemen atau lokasi kantor dengan tingkat inkonsistensi data tertinggi.
* **Drill-down Fraud Investigation Page:** Panel khusus bagi auditor untuk memeriksa profil detail karyawan yang terkena *flagging* sistem.

---

## ⚙️ How to Run This Project
1. Clone repositori ini ke komputer lokal Anda:
   ```bash
   git clone [https://github.com/username/da-payroll-integrity-audit.git](https://github.com/username/da-payroll-integrity-audit.git)