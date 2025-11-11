# Praktikum Flutter Geolocator & Geocoding
**Nama: Nisa Eka Kholifaturrizkiah**
**Nim: 362458302018**

Aplikasi Flutter sederhana untuk menampilkan koordinat (latitude, longitude) dan alamat lokasi pengguna secara real-time menggunakan paket geolocator dan geocoding.

## Tugas 2: Jarak Real-time ke Titik Tetap
Manfaatkan fungsi Geolocator.distanceBetween dari Langkah 4.
1. Buat variabel String? distanceToPNB; di MyHomePageState.
2. Di dalam startTracking (di dalam .listen()), panggil fungsi untuk menghitung
jarak:
3. Simpan hasilnya di distanceToPNB menggunakan setState.
4. Tampilkan distanceToPNB di UI agar jaraknya ter-update secara real-time saat
Anda bergerak

## Hasil  
Titik 1: Kampus poliwangi merupakan titik acuan, digunakan sebagai pusat perhitungan jarak.
Titik 2: Lokasi rumah merupakan titik lokasi saat berpindah dari kampus. Hasil jarak ketika dari rumah kurang lebih ±16000 meter. Setiap kali posisi berubah akan menampilkan jarak yang ter update secara real-time.
![hasil praktikum geolocation2](https://github.com/user-attachments/assets/769310dc-41c9-4ee1-9bd4-fc12857ddf99)
