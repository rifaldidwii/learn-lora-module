# Modul Komunikasi LoRa: Setup & Pengujian Jarak

Simulasi 3D di browser, pelengkap presentasi "Modul Komunikasi LoRa (RFM95/SX1278): Setup & Pengujian Jarak". Lima step: kenalan dengan RFM95, kenalan dengan ESP32, rangkai kabel (manual atau otomatis bagian demi bagian), unggah program, serta uji jarak dan SF (termasuk uji 100 pesan).

Coba langsung: https://rifaldidwii.github.io/learn-lora-module/

## Menjalankan
Butuh koneksi internet untuk memuat three.js (jsDelivr) dan font (Google Fonts). Jalankan server lokal sederhana di folder ini:

    python -m http.server 8123

lalu buka http://localhost:8123. Tidak ada build step.

## Kontrol
Seret untuk memutar, klik kanan atau Shift+seret untuk menggeser, gulir atau cubit untuk zoom, W/A/S/D dan Q/E untuk menggeser dan memutar. Di HP, ketuk pin untuk melihat namanya.

## Sumber
Pembagian pin dan alur program mengikuti tutorial Random Nerd Tutorials "ESP32 with LoRa using Arduino IDE", dengan frekuensi disesuaikan ke 921 MHz. Angka jangkauan mengikuti slide estimasi di presentasi.
