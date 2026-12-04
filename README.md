# Battery SOC Monitor — ESP32 + INA226

Dashboard untuk memantau tegangan dan State of Charge (SOC) baterai melalui ESP32, INA226, dan Firebase Realtime Database. Format visual, header, aset, dan susunan dashboard mengikuti proyek PV Monitor yang diberikan.

## Isi folder

- `index.html` — dashboard, grafik riwayat SOC, indikator status sensor/konektivitas, simulasi SOC rendah, dan notifikasi browser.
- `assets/` — aset gambar dan logo dari dashboard sumber.
- `FIREBASE-PANDUAN.txt` — contoh struktur data Firebase.

## Menjalankan

1. Ekstrak ZIP.
2. Upload seluruh isi folder ke repository GitHub Pages (pastikan `index.html` berada di root repository).
3. Aktifkan GitHub Pages melalui **Settings → Pages**.
4. Buka alamat GitHub Pages. Untuk uji lokal, jalankan `python -m http.server 8000` lalu buka `http://localhost:8000`.

## Wiring INA226 baterai

- VCC INA226 → 3.3 V ESP32
- GND INA226 → GND ESP32
- SDA INA226 → GPIO21
- SCL INA226 → GPIO22

Pastikan jalur pengukuran tegangan/VBS sesuai skema breakout INA226 yang digunakan. Jangan menghubungkan terminal pengukuran ke baterai sebelum memastikan skema modul dan batas tegangannya.

## Format data Firebase

Path: `/devices/PV-ESP32-01/latest`

```json
{
  "v": 12.8,
  "soc": 65,
  "ok": true,
  "rssi": -57,
  "lat": 42
}
```

Field wajib: `v` (tegangan baterai dalam volt). `soc` (0–100%) sebaiknya dikirim langsung oleh ESP32. Jika `soc` tidak dikirim atau bernilai `null`, dashboard menggunakan estimasi sederhana dari tegangan; estimasi ini bukan pengukuran SOC presisi.

## Fitur

- Ringkasan tegangan dan SOC baterai.
- Grafik riwayat SOC 60 detik terakhir dengan garis batas 50%.
- Peringatan saat SOC di bawah 50%.
- Simulasi SOC 35% dan pemulihan SOC 75%.
- Status sensor dan konektivitas Firebase.
- Notifikasi browser setelah pengguna memberikan izin.

Notifikasi browser memerlukan izin pengguna dan website HTTPS (misalnya GitHub Pages). Notifikasi pada dashboard muncul selama halaman terbuka. Notifikasi saat halaman ditutup memerlukan layanan push notification tambahan seperti Firebase Cloud Messaging.

## Catatan

Ambang peringatan 50% dapat diubah melalui `LOW_SOC_LIMIT` di `index.html`. Jika ingin akurasi SOC yang baik, gunakan perhitungan SOC yang sesuai dengan jenis baterai/BMS dan kirim nilai `soc` dari ESP32. Jangan menganggap estimasi berbasis tegangan sebagai nilai SOC presisi.
