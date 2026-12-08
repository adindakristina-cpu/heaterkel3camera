# Kamera Heater (Smart Presence - Kelompok 3)

Halaman web kamera (GitHub Pages) untuk proyek **Heater Siklus (ESP32 + Arduino Uno)**. Mendeteksi wajah operator, menghitung jarak (meter), dan mengirimkannya ke **HEATER-ESP32** melalui Web Bluetooth API pada **Mode 3 (Smart)**.

## File di Repository Ini
- `index.html` - Antarmuka kamera, deteksi wajah MediaPipe, dan pengirim jarak Web Bluetooth.
- `sw.js` - Service Worker untuk menyimpan cache halaman & model deteksi wajah agar tetap berjalan saat offline.
- `README.md` - Dokumentasi proyek.

## Cara Penggunaan
1. Sambungkan HP/laptop kontrol ke WiFi **`Heaterkel3`** (password `heater1234`), buka `http://192.168.4.1`, lalu pilih **Mode 3 · Smart (kamera)**.
2. Pada HP yang dipasang di alat (menggunakan internet/data seluler di Google Chrome Android), buka `https://adindakristina-cpu.github.io/heaterkel3camera/`.
3. Klik **Sambungkan ke alat** dan pilih **`HEATER-ESP32`**, lalu klik **Nyalakan kamera**.
