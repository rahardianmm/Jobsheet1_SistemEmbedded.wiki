**JUDUL**
DASAR PEMROGRAMAN ESP32 UNTUK PEMROSESAN DATA INPUT/OUTPUT ANALOG DAN DIGITAL

**TUJUAN**
1) Mahasiswa dapat memahami dan mengoperasikan GPIO pada ESP32.
2) Mahasiswa dapat memahami dan melakukan pengolahan data untuk input/output analog dan digital.
3) Mahasiswa dapat melakukan optimalisasi pembacaan sensor analog menggunakan metode regresi linear.

**ALAT DAN BAHAN**
1) ESP32
2) Breadboard
3) Kabel jumper
4) Potensiometer 10k Ohm (1)
![esp321](https://user-images.githubusercontent.com/118638741/202875624-ed5b251e-3e2d-4120-b7aa-7a4f32c6b585.png)

6) LED (5) dan Push Button (3)
7) Multimeter
8) Resistor 330,1K, 10K Ohm (@ 3)

**TEORI SINGKAT**
ESP-32 adalah mikrokontroler yang dikenalkan oleh Espressif System merupakan penerus dari mikrokontroler ESP8266. Pada mikrokontroler ini sudah
tersedia modul WiFi dalam chip sehingga sangat mendukung untuk membuat sistem aplikasi Internet of Things. Perbedaan antara ESP32 dengan ESP8266
adalah pada bagian prosesornya. ESP32 sudah Dual-Core 32 bit, jelas lebih cepat ESP32 secara kinerja. Selain itu modul ini juga mempunyai bluetooth, satu fitur yang tidak ada di ESP8266.
Gambar 5.1 merupakan susuan pin pada modul ESP32. Pada pin out tersebut terdiri dari :
• 18 ADC (Analog Digital Converter)
• 2 DAC (Digital Analog Converter)
• 16 PWM (Pulse Width Modulation)
• 10 Sensor sentuh
• 2 jalur antarmuka UART
• pin antarmuka I2C, I2S, dan SPI
![esp321](https://user-images.githubusercontent.com/118638741/202875674-187b4754-64b6-4023-9e1e-dc9992e520f3.png)

