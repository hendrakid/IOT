# Checklist Smart Lock Servo Berbaterai

Dokumen ini berlaku untuk varian ESP32-C3 standalone dengan actuator servo SG90, baterai 18650 satu sel, TP4056, dan modul step-up mini compact. Modul ini menggantikan MT3608 untuk instalasi tersebut; spesifikasi listrik pastinya masih perlu diverifikasi dari dokumentasi modul.

## Komponen Terverifikasi dari Foto

- [x] ESP32-C3 Super Mini
- [x] Servo micro SG90
- [x] Baterai Li-ion 18650 LGM 3.7 V, 2000 mAh
- [x] Modul charger TP4056 dengan terminal B+, B-, OUT+, dan OUT-
- [x] Modul step-up mini boost compact (`Modul Step Up Mini Boost.png`), ukuran foto sekitar 22 × 10 × 3 mm; polaritas input/output dan pad selector A/B/C terlihat
- [ ] Verifikasi model, fungsi selector A/B/C, tegangan keluaran, batas arus, dan proteksi modul mini dari datasheet/sumber produk; foto saja tidak memastikan spesifikasinya
- [ ] MT3608 (`MT3608 Adjustable Step-Up Boost DC-DC Converter 2A.jpeg`) tetap menjadi referensi/alternatif lama, bukan modul yang dipakai pada setup standalone terbaru
- [x] Reed switch dua kabel
- [x] MFRC522, buzzer, touch sensor, dan komponen indikator sesuai wiring reference

Foto hardware berada di `.github/hardware pics/`.

## Arsitektur Daya

```text
USB 5 V charger
      |
      v
TP4056 IN (micro-USB)
TP4056 B+ / B- <----> 18650 (+ / -)
TP4056 OUT+ / OUT-
      |
      v
Mini boost input (+ / -)
Mini boost output (+ / -) ---- regulated 5.0 V rail
      |                    |
      |                    +--> SG90 VCC (red)
      +------------------------> ESP32-C3 VIN/5V

ESP32-C3 GND ---- boost output (-) ---- SG90 GND (brown/black)
ESP32-C3 GPIO2 --------------------- SG90 SIG (orange/yellow)
```

### Pengaturan Wajib

- [x] Hubungkan baterai ke `B+` dan `B-`, bukan ke `OUT+` dan `OUT-`.
- [x] Gunakan TP4056 `OUT+` dan `OUT-` sebagai input boost mini agar fitur proteksi tetap berada di jalur beban, jika board TP4056 yang dipakai memang menyediakan output terproteksi.
- [x] Identifikasi pad input/output dan fungsi selector A/B/C dari dokumentasi modul mini; jangan menebak berdasarkan tampilan.
- [x] Ukur output tanpa beban dengan multimeter, pastikan polaritas dan set ke 5.0 V sebelum menyambungkan ESP32 atau servo; ukur ulang saat servo bergerak.
- [x] Verifikasi tegangan tetap stabil, suhu aman, dan kemampuan arus mencukupi saat servo start/bergerak. Rating arus modul belum diketahui.
- [x] Jangan masukkan 5 V ke pin ESP32 `3V3`.
- [x] Jangan memberi SG90 tegangan 3.3 V.
- [x] Satukan GND TP4056, boost mini, ESP32-C3, reed switch, dan servo.
- [ ] Tambahkan kapasitor elektrolit sekitar 470-1000 uF dekat rail 5 V servo.
- [x] Tambahkan saklar utama dan fuse/polyfuse pada jalur baterai jika dipasang permanen.

## Catatan TP4056 dan Charging

- Pastikan terminal pada modul sesuai label `B+`, `B-`, `OUT+`, dan `OUT-` sebelum diberi daya.
- Gunakan charger USB 5 V yang stabil dan kabel yang layak.
- TP4056 dasar bukan power-path/load-sharing yang ideal. Jangan mengandalkan sistem untuk mengoperasikan servo dan mengisi baterai secara bersamaan tanpa pengujian atau rangkaian power-path tambahan.
- Jangan mengisi baterai yang menggembung, bocor, rusak, atau panas berlebih.
- Jangan menghubungkan charger dengan polaritas terbalik.
- Hentikan pengujian bila baterai, TP4056, atau boost mini menjadi panas tidak normal.

## Firmware

- [ ] Salin `firmware/include/config.h.example` menjadi `firmware/include/config.h`.
- [ ] Set `ACTUATOR_TYPE` ke `ACTUATOR_SERVO`.
- [ ] Set `POWER_SOURCE` ke `POWER_SOURCE_BATTERY`.
- [ ] Set `SERVO_ANGLE_LOCKED` dan `SERVO_ANGLE_UNLOCKED` setelah mekanik dipasang.
- [ ] Pastikan `SERVO_PIN` adalah GPIO2 pada ESP32-C3.
- [ ] Pastikan `REED_SWITCH_PIN` adalah GPIO3 pada ESP32-C3.
- [ ] Pastikan relay dan solenoid tidak terpasang pada varian servo.
- [ ] Pastikan whitelist lokal berisi UID darurat yang diizinkan saat API tidak tersedia.
- [ ] Pastikan telemetry mengirim `power_source`, `battery_voltage`, dan `battery_percent`.
- [ ] Tambahkan kebijakan low-battery sebelum deployment produksi; pembacaan baterai saat ini belum otomatis menolak unlock.

## Uji Bench Tanpa Beban Pintu

- [ ] ESP32 boot dan servo berada di sudut lock.
- [ ] Servo bergerak ke sudut unlock tanpa reset atau brownout.
- [ ] Reed switch terbaca `closed` ketika magnet berdekatan.
- [ ] Reed switch terbaca `open` ketika magnet dijauhkan.
- [ ] Setelah unlock dan pintu tetap tertutup, servo kembali lock setelah timeout.
- [ ] Setelah pintu dibuka, servo menunggu reed kembali closed sebelum lock.
- [ ] Kartu tidak terdaftar tetap menyebabkan lock.
- [ ] API/WiFi gagal tetap menyebabkan lock kecuali UID ada di whitelist lokal.

## Uji Sistem Berbeban

- [ ] Servo mampu menggerakkan mekanisme kunci tanpa macet.
- [ ] Tegangan rail 5 V tetap stabil saat servo start dan stall singkat.
- [ ] ESP32 tidak reset selama minimal 20 siklus buka-tutup.
- [ ] Reed switch tetap terbaca benar ketika pintu bergetar.
- [ ] Servo tetap lock saat kabel reed dilepas atau sensor gagal.
- [ ] Tegangan baterai terukur pada kondisi penuh, normal, dan hampir habis.
- [ ] Charger berhenti pada akhir pengisian dan tidak menyebabkan panas berlebih.
- [ ] Estimasi lama operasi dicatat dari baterai penuh sampai batas low-battery.
- [ ] Casing memisahkan baterai dari bagian mekanik yang bergerak dan sumber panas.

## Batasan Saat Ini

- Kapasitas baterai 2000 mAh tidak otomatis berarti runtime tertentu; arus WiFi, servo, beban mekanik, dan efisiensi boost mini harus diukur.
- Label MT3608 `2A` hanya berlaku untuk modul MT3608 dan bukan jaminan arus keluaran kontinu; rating modul pengganti belum diketahui.
- Tegangan baterai hanya dimonitor dan dikirim melalui MQTT. Firmware belum menerapkan cutoff atau penolakan unlock berbasis low-battery.
- Spesifikasi output, rating arus, dan proteksi modul mini belum terverifikasi; jangan menganggapnya setara MT3608 atau siap untuk beban servo tanpa pengujian.
- Penggunaan sambil charging memerlukan verifikasi tambahan karena TP4056 standar tidak menyediakan power-path yang ideal.
- Jangan menyatakan perangkat siap dipasang permanen sebelum seluruh bagian `Uji Sistem Berbeban` lulus.
