# SIPS Performance Testing - Sprint 1
Proyek ini berisi rangkaian pengujian performa untuk sistem **SIPS**, mencakup skenario Load Test, Stress Test, Spike Test, dan Endurance Test.

## 🛠️ Tech Stack
*   **JMeter 5.6.3**
*   **Java 21**
*   **PHP Laravel** (System Under Test)

## 📂 Struktur Proyek
*   `scripts/`: Berisi file `.jmx` dengan skenario Load, Stress, Spike, dan Endurance Test.
*   `data/`: Direktori untuk menyimpan file data input (kredensial).
*   `results/`: Tempat penyimpanan file log hasil pengujian (.jtl).
*   `reports/`: Tempat hasil generate Dashboard HTML Report.

## 🚀 Persiapan & Menjalankan Tes
1.  **Siapkan Data**: Salin file `data/users_sips.csv.example` menjadi `data/users_sips.csv` dan isi dengan akun pengujian yang valid.
2.  **Jalankan Tes (CLI Mode)**:
    ```powershell
    jmeter -n -t scripts/SIPS_Auth_LoadTest.jmx -l results/{test_yang_dilakukan}_test_report.jtl -e -o reports/dashboard_v{test_yang_dilakukan}

## 📊 Ringkasan Hasil
*   **Stabilitas**: Sistem mencapai 0% Error Rate pada beban 100 user.
*   **Memory**: Tidak ditemukan memory leak (RAM stabil secara horizontal) selama Endurance Test 5 menit.
*   **Analisis**: Response time meningkat pada beban tinggi karena limitasi single-threaded pada PHP built-in server.
---------------------------------------------------------------------------------------------
## 📩 Contact: niloure8@gmail.com