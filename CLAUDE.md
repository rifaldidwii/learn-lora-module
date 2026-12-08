# Belajar LoRa 3D

Simulasi web interaktif 3D untuk belajar modul LoRa RFM95 dengan ESP32 DevKit V1. Dibuat sebagai pelengkap presentasi "Modul Komunikasi LoRa (RFM95/SX1278): Setup & Pengujian Jarak" untuk audiens dengan latar belakang beragam (tidak terlalu teknis), dengan konteks UAV/drone.

## Struktur
- `index.html`: seluruh aplikasi dalam satu file (HTML, CSS, JS). Library 3D: three.js 0.170.0 dari jsDelivr lewat `<script type="importmap">` (ES module; addon `RoomEnvironment` dan `RoundedBoxGeometry` dari `three/addons/`). Font: Space Grotesk, Inter, IBM Plex Mono dari Google Fonts.
- Gaya 3D: ilustratif (kamera hampir isometrik, fov 24, cahaya lingkungan lembut, tone mapping ACES). Meja kerja berskala 1 satuan = 1 cm, ukuran sesuai benda asli (ESP32 28 × 51,5 mm, RFM95 16 × 16 mm, pin 2,54 mm). Tekstur kanvas wajib `colorSpace = SRGBColorSpace`.
- Situs publik (GitHub Pages, branch `main`, folder root): https://rifaldidwii.github.io/learn-lora-module/ — repo `rifaldidwii/learn-lora-module`. File `.pptx` tidak ikut di repo (`.gitignore`). QR code alamat ini ada di slide 5 dan 10 presentasi versi demo.
- Tata letak (desktop): papan 3D memenuhi layar; header `#brand` kiri atas; kolom kanan `#side` berisi kartu kemajuan, `#content`, dan Serial Monitor bertab `#dock`; daftar pelajaran bergambar `#lessonbar` di bawah (ilustrasi SVG di `ART`). Kartu keterangan per pelajaran diatur di `CALLS` (posisi kartu, titik `ANCH`, judul, isi, ikon, warna, syarat tampil) dan garisnya digambar ulang tiap frame di `#leaders`. Di bawah 980 px semuanya bertumpuk satu kolom.
- Lapangan uji jarak berupa diorama (balok tanah berumput) dengan gedung, pohon, jalan, dan drone bergaya ilustratif. Sesuai slide 13: penerima diam di kiri, pengirim (di mode udara: drone) yang bergerak menjauh. Uji 100 pesan hanya bisa saat pengirim dan penerima benar-benar berjalan (`linkReady`).
- Server lokal untuk pratinjau: `python -m http.server 8123` (konfigurasi di `.claude/launch.json`).
- Tidak ada build step. Buka langsung di browser, atau jalankan server lokal sederhana (mis. `python3 -m http.server`).

## Aturan konten
- Teks antarmuka dalam Bahasa Indonesia, kalimat sederhana untuk pemula. Istilah yang sengaja memakai bahasa Inggris (atas permintaan): PROGRESS, STEPS/Step, "Upload" (Step 4 "Upload program", tombol "Upload"), "Reset sender (tombol EN)", "Reset simulasi", dan "paket" (bukan "pesan") untuk paket LoRa.
- Frekuensi default 921 MHz (pita LoRa Indonesia 920–923 MHz). Tutorial asli Random Nerd Tutorials memakai 868 MHz.
- "Kode jaringan" (sync word) bukan pengaman; jangan pernah disebut "kata sandi".
- Tampilan selalu mode terang (tombol tema dan mode gelap dihapus atas permintaan); token warna di `:root`.
- Judul di header: "Modul Komunikasi LoRa", subjudul "SETUP & PENGUJIAN JARAK" (sama dengan judul presentasi).
- Label antarmuka atas permintaan: kartu kemajuan berjudul "PROGRESS", dan kelima pelajaran disebut "STEPS" ("Step 1"…"Step 5", "step 4" di teks). Di kode tetap bernama `LESSONS`/`lesson*`.
- Di Step 3, pasang otomatis memakai kata "bagian" (bukan "langkah") agar tidak rancu dengan Step: "Pasang bagian berikutnya (3/9)", "Bagian 4 dari 9: SCK → D18".

## Pelajaran (hash routing)
`#rfm`, `#esp`, `#rangkai`, `#program`, `#jarak` (pelajaran "Uji pengaturan" `#atur` sudah dihapus atas permintaan; tautan lama jatuh ke `#rfm`)

## Sambungan pin (RFM95 → ESP32)
3.3V→3V3, GND→GND, SCK→D18, MISO→D19, MOSI→D23, NSS→D5, RESET→D14, DIO0→D2. Antena: kawat 81,9 mm ke pin ANA.
Di model 3D (sesuai slide 5 dan 8): ESP32 dan RFM95 dirakit di satu stripboard per set. Step 1–3 menampilkan satu set (set A, bisa diklik). Step 4 menampilkan dua set berdampingan: set A = pengirim (kiri), set B = penerima (kanan, `SET_B_X`), dibangun ulang dengan fungsi yang sama (`buildingRx`) dan kabelnya meniru set A; masing-masing punya kabel USB, LED PWR, LED biru (penerima berkedip saat paket masuk), dan label; paket terbang dari antena pengirim ke penerima. kabel jumper (konektor Dupont) dari pin header 2,54 mm di sebelah RFM95 ke pin header ESP32 yang menghadap ke atas. Di tabel ditulis D18 beserta "GPIO 18" seperti di slide; jalur daya disebut "Listrik".
Cara merangkai: manual (klik pin), otomatis bagian demi bagian (antena dulu, lalu urutan tabel `NEED`; penjelasan tiap langkah di `STEP_INFO`), atau pasang semua sekaligus. Kunci pin sambungan benar ada di `RK`/`EK`.
Kesalahan yang disimulasikan: 3.3V ke VIN (rusak), daya terbalik (rusak), tanpa daya/SPI salah (gagal inisialisasi, Serial mencetak "."), MISO/MOSI tertukar, DIO0 salah (peringatan), tanpa antena (pengirim dihentikan).

## Model jangkauan (sama dengan slide estimasi di presentasi)
- Daya pancar 14 dBm, antena 2 dBi tiap sisi, rugi kabel 1 dB tiap sisi → 16 dBm efektif.
- Sensitivitas (BW 125 kHz): SF7 −123, SF9 −129, SF12 −137 dBm (datasheet SX1276).
- Path loss log-distance: PL = 31,67 + 10·n·log10(d meter); n = 3,5 (kota), 3,0 (terbuka), 2,5 (udara).
- Peluang paket sampai: Φ(margin / 4 dB). Jangkauan perkiraan dihitung dengan margin 10 dB.
- Simulasi mengirim pesan tiap 1 detik (tutorial asli 10 detik).
- Di meja kerja (pelajaran 1–4) kedua papan dianggap berjarak 3 m (`BENCH_KM`), jadi RSSI sekitar −30 dBm seperti hasil tutorial; jarak slider hanya dipakai di lapangan.
- Kecepatan data: SF × 0,8 × 125000 / 2^SF (≈5,5 / 1,8 / 0,3 kbps, sama dengan slide 14).
- Uji 100 pesan (slide 13): SNR = RSSI − (−117 dBm), dibatasi +10 dB. Derau −117 dBm = −174 + 10·log10(125 kHz) + NF 6 dB. Ini tambahan, bukan bagian rumus slide.
- Kode di simulasi mengikuti lampiran slide 19–20, ditambah `setSpreadingFactor` setelah `LoRa.begin()` sesuai slide 11.
