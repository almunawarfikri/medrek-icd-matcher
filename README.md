# Medrek ICD Matcher (Tampermonkey)

Userscript Tampermonkey untuk menarik kode dan deskripsi ICD-10 dari halaman **Satset IGD** & **Satset Rajal** SmartPlus lalu mencocokkannya ke file laporan Excel berdasarkan **No. Registrasi** (kolom D & E).

## Instalasi 1-Klik

1. Pastikan ekstensi [Tampermonkey](https://www.tampermonkey.net/) sudah terpasang di browser.
2. Klik tautan berikut untuk memasang script:
   - **[Install Medrek ICD Matcher (.user.js)](https://raw.githubusercontent.com/almunawarfikri/medrek-icd-matcher/main/medrek-icd-matcher.user.js)**
3. Klik **Install** pada halaman Tampermonkey.

## Cara Menggunakan

1. Buka halaman SmartPlus Satset Rajal atau IGD (`http://192.168.3.16/smartplus/satusehat` atau `http://103.83.178.90:38/smartplus/satusehat`) dalam keadaan sudah login.
2. Klik tombol **Medrek ICD Matcher** di pojok kanan bawah.
3. Seret atau pilih file Excel (`.xls` / `.xlsx`).
4. Lihat **Preview Data** (`30 / 50 / 100 / Semua`) dan **Overview Analisa Data** (Status, Tipe, Dokter, ICD-10).
5. File Excel hasil (`_hasil.xlsx`, font **Arial Narrow 10**, rata tengah mulai baris 7) akan terunduh otomatis dan bisa di-export ulang kapan saja via tombol **Export Excel**.
