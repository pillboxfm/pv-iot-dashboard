# PV Monitor — Solar IoT Dashboard

Dashboard monitoring PV berbasis HTML, CSS, dan Three.js. Dirancang sebagai website statis sehingga dapat di-host gratis menggunakan GitHub Pages.

## Isi folder

- `index.html` — aplikasi dashboard, visualisasi 3D, grafik daya, simulasi sensor, dan fungsi `applyData()`.
- `assets/gedung-upi.jpg` — foto gedung yang dipakai sebagai latar visual.
- `assets/logo.webp` — logo pada papan 3D di belakang komponen.

## Menjalankan di komputer

1. Ekstrak folder ini.
2. Buka melalui server lokal (disarankan, karena Three.js memakai JavaScript module). Cara mudah: buka terminal pada folder ini lalu jalankan `python -m http.server 8000`.
3. Buka `http://localhost:8000` pada browser.

Koneksi internet diperlukan untuk memuat Three.js dan Google Fonts dari CDN.

## Hosting dengan GitHub Pages

1. Buat repository baru di GitHub, misalnya `pv-iot-dashboard`.
2. Upload `index.html`, `README.md`, dan folder `assets` ke direktori utama repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu tekan **Save**.
6. Setelah proses deploy selesai, GitHub akan menampilkan alamat website Pages pada halaman tersebut.

## Titik masuk data perangkat

Semua data sensor harus diteruskan ke fungsi:

```js
window.applyData({
  v: 13.10,       // tegangan (V)
  i: 2.10,        // arus (A)
  p: 27.51,       // daya (W)
  e: 184.60,      // energi kumulatif (Wh)
  ok: true,       // status sensor
  rssi: -57,      // WiFi RSSI (dBm)
  lat: 42,        // latensi (ms)
  soc: null,      // isi angka SOC 0–100 jika ESP32 mengirim SOC; null = estimasi tegangan
  blue: true,     // status LED biru (opsional)
  yel: false,     // status LED kuning (opsional)
  buz: false      // status buzzer (opsional)
});
```

Fungsi tersebut juga tersedia sebagai `window.applyData` agar dapat dipanggil oleh adapter koneksi eksternal. Jika `blue`, `yel`, atau `buz` tidak disertakan, dashboard menentukan indikator berdasarkan nilai `ok`.

## Menghubungkan ESP32 sungguhan

**GitHub Pages tidak menjadi server penerima data ESP32.** Halaman GitHub Pages hanya meng-host file frontend. Untuk mengirim data ESP32 ke dashboard dari internet, gunakan perantara seperti broker MQTT yang menyediakan koneksi WebSocket (`wss://`) atau layanan database realtime. ESP32 mengirim JSON ke broker/layanan tersebut; JavaScript website menerima pesan lalu meneruskannya ke `window.applyData(...)`.

Contoh bentuk pesan JSON yang dapat dipublikasikan oleh ESP32:

```json
{
  "v": 13.1,
  "i": 2.1,
  "p": 27.51,
  "e": 184.6,
  "ok": true,
  "rssi": -57,
  "lat": 42,
  "soc": null,
  "blue": true,
  "yel": false,
  "buz": false
}
```

Setelah memilih broker dan menyiapkan alamat, port WebSocket, kredensial, serta topic, adapter MQTT dapat ditambahkan ke script dashboard. Callback pesan cukup memanggil:

```js
window.applyData(JSON.parse(messagePayload));
```

Jangan menaruh username/password broker di repository publik. Gunakan kredensial/token dengan izin terbatas dan aturan akses yang sesuai.

## Parameter baterai

Di bagian atas script `index.html`, ubah:

```js
const BATT_WH = 120;
const V_EMPTY = 11.8;
const V_FULL = 13.6;
```

Nilai di atas merupakan nilai awal contoh untuk sistem baterai nominal 12 V, bukan nilai universal. Rentang tegangan harus disesuaikan dengan jenis baterai, konfigurasi seri, dan titik pengukuran. Perkiraan SOC secara linear dari tegangan hanya pendekatan sederhana; karakteristik tegangan-SOC baterai tidak selalu linear. Jika perangkat mengirim SOC aktual, isi properti `soc` dengan angka 0–100.

## Catatan integrasi dengan rangkaian INA226

Kode hardware awal menghitung daya dari `ina226.getBusPower()` dan energi kumulatif dari daya positif. Dashboard menampilkan data `e` sebagai energi masuk/akumulasi positif sesuai data yang diterima. Makna nilai tersebut bergantung pada posisi INA226 di rangkaian. Pastikan arah arus dan lokasi sensor (sisi keluaran SCC atau sisi baterai) dikonfirmasi sebelum menyebutnya sebagai produksi PV.
