<img width="720" height="1280" alt="rangkaian jpg" src="https://github.com/user-attachments/assets/386c9066-375a-4181-b5ea-54c8ba3379a4" />


https://github.com/user-attachments/assets/52ca9a0c-db23-4797-a9a5-85a6c05ff16f

# Smart Parking Assist System (Radar Parkir)

Sistem bantuan parkir berbasis mikrokontroler Arduino yang mengukur jarak objek menggunakan sensor ultrasonik HC-SR04, lalu menampilkan informasi jarak serta status parkir pada LCD I2C 16x2, indikator LED *traffic light* (Hijau, Kuning, Merah), dan *buzzer*.

## Komponen yang digunakan
* Mikrokontroler Arduino (misalnya Arduino Uno)
* Sensor Ultrasonik HC-SR04
* LCD 16x2 dengan modul I2C (alamat `0x27`)
* Modul LED *Traffic Light* / LED Merah, Kuning, dan Hijau
* Buzzer
* Kabel Jumper & Breadboard

## Cara Kerja
1. **Inisialisasi:** Saat dinyalakan, LCD menampilkan `"RADAR PARKIR"` dan `"SIAP..."` selama 1 detik.
2. **Pengukuran Jarak:** Sensor HC-SR04 mengirimkan pulsa ultrasonik dan menghitung jarak objek dalam satuan sentimeter (`cm`), lalu menampilkannya di baris pertama LCD.
3. **Indikator Status & Peringatan:**
   * **Jarak > 30 cm (atau `0`):** Status `"AMAN"`, LED **Hijau** menyala, *buzzer* mati.
   * **Jarak > 15 cm hingga 30 cm:** Status `"HATI-HATI"`, LED **Kuning** menyala, dan *buzzer* berbunyi terputus-putus (*beep* singkat).
   * **Jarak ≤ 15 cm:** Status `"STOP!! MENTOK!"`, LED **Merah** menyala, dan *buzzer* menyala terus sebagai tanda bahaya/batas berhenti.

## Pengkabelan / Pin
* **HC-SR04 TRIG** -> Pin `9` Arduino
* **HC-SR04 ECHO** -> Pin `10` Arduino
* **LED Merah (`R Traffic`)** -> Pin `3` Arduino
* **LED Kuning (`Y Traffic`)** -> Pin `4` Arduino
* **LED Hijau (`G Traffic`)** -> Pin `5` Arduino
* **Buzzer (`I/O Buzzer`)** -> Pin `6` Arduino
* **LCD I2C (`SDA` & `SCL`)** -> Pin `A4` (`SDA`) dan `A5` (`SCL`) pada Arduino Uno (serta `VCC` ke `5V` dan `GND` ke `GND`)
