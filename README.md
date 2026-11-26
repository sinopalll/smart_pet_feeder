# Smart Pet Feeder — NodeMCU ESP8266 + Blynk IoT

Pemberi pakan otomatis berbasis **ESP8266 (NodeMCU V3 CH340)** dengan kontrol dan monitoring via **Blynk IoT**. Tiga mode: *Manual*, *Smart* (berbasis berat), *Schedule* (berbasis waktu).

---

## Hardware

| Komponen | Pin NodeMCU | GPIO |
|---|---|---|
| HC-SR04 TRIG | D7 | 13 |
| HC-SR04 ECHO | D8 | 15 — **wajib voltage divider 5V→3.3V** |
| HX711 DT | D5 | 14 |
| HX711 SCK | D6 | 12 |
| Servo SG90 | D4 | 2 — **wajib catu daya 5V eksternal** |

> Servo **harus** menggunakan sumber 5V eksternal (bukan dari USB NodeMCU). Tanpa ini, ESP8266 akan brownout saat katup bergerak.

---

## Struktur Proyek

```
smart_pet_feeder/
├── include/
│   ├── config.h          ← Semua konstanta & pin (edit di sini untuk kalibrasi)
│   └── secrets.h         ← Kredensial Wi-Fi & Blynk (tidak masuk Git)
├── src/
│   ├── main.cpp          ← Firmware utama
│   ├── reset_eeprom/reset_eeprom.cpp   ← Utilitas wipe EEPROM
│   └── test_load_cell/test_load_cell.cpp ← Utilitas baca raw HX711
├── platformio.ini
└── README.md
```

---

## Setup Awal

### 1. Buat `include/secrets.h`

```cpp
#pragma once
#define SECRET_BLYNK_TOKEN  "your_token"
#define SECRET_WIFI_SSID    "your_ssid"
#define SECRET_WIFI_PASS    "your_password"
```

### 2. Sesuaikan `BLYNK_TEMPLATE_ID` & `BLYNK_TEMPLATE_NAME` di baris atas `src/main.cpp`

### 3. Sesuaikan konstanta fisik di `include/config.h`

Nilai berikut **wajib diukur ulang** saat berganti hardware:

| Konstanta | Nilai Saat Ini | Keterangan |
|---|---|---|
| `TINGGI_WADAH_CM` | `12.0` | Jarak sensor → dasar tabung **kosong** (cm) |
| `JARAK_MINIMAL_TABUNG_CM` | `2.0` | Blind spot sensor; ≤ nilai ini = 100% penuh |
| `SERVO_BUKA` | `80` | Sudut servo saat katup terbuka (°) |
| `DEFAULT_CALIBRATION` | `392.2` | Faktor kalibrasi HX711 |
| `TARGET_PORSI_GRAM` | `30.0` | Target berat pakan per siklus (g) |
| `MARGIN_JATUHAN_GRAM` | `5.0` | Tutup katup lebih awal; sisa jatuh bebas (g) |
| `BATAS_PIRING_PENUH_GRAM` | `30.0` | Tolak buka katup jika piring ≥ nilai ini (g) |
| `BATAS_BERAT_MINIMUM` | `5.0` | Smart Mode aktif jika berat piring < nilai ini (g) |

---

## Build & Upload

```bash
# Firmware utama
pio run -e nodemcu --target upload

# Kalibrasi load cell (baca raw HX711)
pio run -e test_load_cell --target upload

# Reset semua konfigurasi EEPROM
pio run -e reset_eeprom --target upload

# Serial monitor (semua environment)
pio device monitor
```

---

## Kalibrasi Load Cell

1. Upload `test_load_cell`, buka Serial Monitor.
2. Catat nilai rata-rata yang tampil (tanpa beban).
3. Isi ke `DEFAULT_CALIBRATION` di `config.h`.
4. Upload firmware utama (`nodemcu`).
5. Pastikan piring kosong → tekan **Tare (V7)** di Blynk → offset tersimpan ke EEPROM.

---

## Reset EEPROM

Jalankan jika konfigurasi korup atau setelah mengubah `struct Konfig` di `main.cpp`:

```bash
pio run -e reset_eeprom --target upload
```

Lakukan tare ulang (langkah 5 kalibrasi) setelah reset.

---

## Datastream Blynk

| Pin | Tipe | Fungsi |
|---|---|---|
| V0 | Integer | Sisa pakan tabung (0–100%) |
| V1 | Double | Berat pakan di piring (gram) |
| V2 | String | Status sistem real-time |
| V3 | Integer Push | Tombol beri pakan manual |
| V4 | String | Jadwal makan — format `HH:MM, HH:MM` (maks. 5) |
| V5 | Double | Offset zona waktu (jam) — `7.0` = WIB |
| V6 | Integer | Mode: `1`=Manual, `2`=Smart, `3`=Schedule |
| V7 | Integer Push | Tare / zeroing load cell |
| V8 | String | Alert error sensor |
| V9 | Integer | RSSI Wi-Fi (dBm) |

---

## Perilaku Sistem

**Mekanisme buka–tutup katup:**
1. `beriPakan()` cek tabung (V0 > 5%) dan piring (V1 < 30 g) sebelum buka.
2. Servo buka → `pantauPorsi()` cek berat setiap 150 ms.
3. Katup menutup saat pertambahan berat ≥ `TARGET - MARGIN` (25 g), **atau** setelah 5 detik (failsafe).
4. Jika HX711 error, fallback ke durasi tetap 500 ms.

eningkatan Sistem Notifikasi Blynk **Smart Mode** — cooldown 30 menit, maks. 6×/hari, menunggu NTP sync 2 menit setelah boot.

**Schedule Mode** — jadwal diperiksa setiap 15 detik; jika kondisi tidak memungkinkan (katup sibuk/tabung habis/piring penuh), dicoba lagi siklus berikutnya tanpa membuang slot.

**Alert sensor** — error ultrasonik/load cell hanya dikirim ke Blynk setelah **2 kegagalan berturut-turut** (~8 detik) untuk menghindari false alarm.

---

## EEPROM Layout

| Alamat | Isi | Ukuran |
|---|---|---|
| `0` | Offset load cell (`long`) | 4 byte |
| `8` | `struct Konfig` (magic `0xFEED0A03`) | ~40 byte |

> Perubahan pada `struct Konfig` di `main.cpp` membutuhkan `reset_eeprom` sebelum firmware baru digunakan.

---

## Catatan Developer

- **Wi-Fi:** Hindari captive portal (hotspot kampus/kafe) — Blynk tidak bisa terhubung.
- **NTP:** `configTime` diset UTC; offset waktu diterapkan manual via `cfg.zonaMenit`. Atur lewat V5 di Blynk.
- **Non-blocking:** Semua operasi berjalan via `BlynkTimer`. `jagaKoneksiBlynk()` skip reconnect saat katup terbuka.
- **Secrets:** `include/secrets.h` sudah di `.gitignore`. Jangan hardcode kredensial di file lain.
