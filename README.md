# 🌱 Sistem Penyiraman Otomatis (ESP32 + Blynk)

Project IoT penyiraman otomatis berbasis ESP32 dengan monitoring menggunakan aplikasi Blynk.

## 🛠 Komponen yang Digunakan
- ESP32
- Sensor Kelembapan Tanah
- DHT11
- LCD I2C 16x2
- Relay 2 Channel
- Water Pump
- Selang Air
- Kabel Jumper
- Breadboard
- Baterai 18650
- Aplikasi Blynk

## 🚀 Fitur Sistem
- Monitoring kelembaban tanah via Blynk
- Monitoring suhu & kelembaban udara
- Kontrol manual pompa dari aplikasi
- Mode otomatis jika tanah kering
- Tampilan data pada LCD

## 🔌 Virtual Pin Blynk
- V0 : Persentase Soil Moisture
- V1 : Kontrol Manual Pompa
- V2 : Suhu
- V3 : LED Status Pompa
- V4 : Kelembaban Udara

## 📡 Cara Kerja Sistem
1. Sensor soil moisture membaca kelembaban tanah.
2. Jika < 50%, pompa otomatis menyala.
3. Data dikirim ke aplikasi Blynk melalui WiFi.
4. User bisa mengontrol pompa secara manual dari aplikasi.
