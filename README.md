# 01Studio CanMV K230 — Setup CanMV IDE, MicroPython, dan Kamera AI

<!-- hwthinker-store-links -->

## Beli boardnya & tutorial lengkap

**Board yang dipakai di repo ini tersedia di HwThinker Store:**

- [01Studio CanMV-K230 Dual Core 64 bit RISC-V 6-TOPS 6T NPU AI…](https://hwthinker.com/produk/5ad4bf8a-3ea3-46f5-bbf4-bcb74201f127)
- [CanMV K230 AI Dual Core 64 bit RISC-V 6-TOPS 6T NPU Development Board…](https://hwthinker.com/produk/1f293780-bba1-4a9c-a547-aa91c3d274b7)

**Tutorial lengkap — langkah bergambar, troubleshooting, dan kode yang sudah diuji:**

- [01Studio CanMV K230 — Setup CanMV IDE, MicroPython, dan Kamera AI](https://hwthinker.com/tutorials/01studio-canmv-k230)

Butuh bantuan pemasangan? Sapa kami lewat live chat di [hwthinker.com](https://hwthinker.com) — barang dikirim dari Surabaya, sudah diuji sebelum dikemas.

<!-- /hwthinker-store-links -->


![intro3](./assets/intro3-canmv-k230.jpg)

Temukan inovasi terkini dengan 01Studio CanMV K230, modul AI vision berbasis chip K230 terbaru dari Canaan Technology, yang memiliki performa hingga 13,7 kali lipat lebih kuat dibandingkan pendahulunya, K210! Dengan ukuran yang hanya sebesar kartu nama, modul ini dirancang untuk memudahkan Anda mengeksplorasi berbagai aplikasi AI vision.

Berbeda dengan board ESP32 yang diprogram lewat Arduino IDE, K230 menjalankan **MicroPython** dan diprogram lewat **CanMV IDE K230**. Firmware-nya tidak di-flash ke chip, melainkan ditulis ke **kartu microSD** — jadi langkah awalnya agak berbeda. Panduan ini membawa Anda dari kartu SD kosong sampai board menyalakan LED, menampilkan gambar kamera di IDE, dan berjalan mandiri tanpa komputer.

## Spesifikasi Singkat

| Bagian    | Keterangan                                                   |
| --------- | ------------------------------------------------------------ |
| SoC       | Canaan K230, dual-core 64-bit RISC-V (CPU1 1,6 GHz + CPU0 800 MHz) |
| NPU       | 6 TOPS, mendukung INT8 & INT16                               |
| RAM       | 1 GB / 2 GB LPDDR4 (tergantung varian)                       |
| Penyimpanan | microSD hingga 512 GB — firmware ikut tinggal di sini      |
| Kamera    | 3 antarmuka CSI; sensor bawaan GC2093 (standar) atau OV5647  |
| Tampilan  | MIPI LCD (DSI 4-lane) atau HDMI, hingga 1920×1080            |
| Jaringan  | Wi-Fi 2,4 GHz (antena onboard) + Ethernet                    |
| I/O       | 5× UART, 5× I2C, 1× I2S, 6× PWM, 2× USB 2.0                  |
| Daya      | 5V @ 1A lewat Type-C                                         |
| Dimensi   | 85 × 56 × 15 mm, ±31 gram                                    |

> **Catatan**
> K210 dan K230 memakai IDE, firmware, dan API yang **berbeda**. Contoh kode CanMV K210 tidak jalan apa adanya di K230 — pastikan Anda mengunduh berkas yang bertuliskan K230.

## Yang Perlu Disiapkan

- Board 01Studio CanMV K230
- Kartu microSD 8 GB ke atas (Class 10 / U1 disarankan) — **isinya akan terhapus total**
- Card reader microSD
- Kabel USB Type-C yang bisa mengalirkan data (bukan kabel charge-only)
- Komputer Windows / Linux / macOS
- Opsional: modul kamera GC2093 dan LCD MIPI kalau ingin lanjut ke bagian machine vision

## 1. Unduh Firmware CanMV

Firmware K230 berupa berkas *image* kartu SD, bukan berkas `.bin` seperti ESP32.

1. Buka halaman rilis resmi: <https://github.com/kendryte/canmv_k230/releases>
2. Unduh arsip yang namanya diawali **`CanMV-K230_micropython`** (berekstensi `.gz`). Pilih varian yang cocok dengan board Anda — untuk 01Studio CanMV K230 pakai berkas bertanda `01studio`.
3. Ekstrak arsipnya sampai Anda mendapat berkas **`sysimage-sdcard.img`**. Berkas inilah yang ditulis ke kartu SD.

Kalau Anda punya paket resource resmi 01Studio, berkas `.img`-nya juga tersedia di folder `03-Firmware & Image` (di dalam arsip RAR) sehingga tidak perlu mengunduh dari GitHub.

> **Catatan**
> `kendryte/k230_canmv` (urutan katanya kebalik) adalah repo **lama yang sudah di-archive** — pengembangannya sudah pindah total ke `kendryte/canmv_k230`.

## 2. Tulis Image ke Kartu microSD

Isi kartu akan ditimpa seluruhnya, jadi pindahkan dulu data pentingnya.

### Windows — Rufus

1. Tancapkan kartu microSD lewat card reader.
2. Jalankan **Rufus** (tersedia juga di folder `01-Tools\01-Windows\image burn tool` pada paket resource 01Studio).
3. Di **Device**, pilih drive kartu SD Anda. Pastikan benar — salah pilih berarti hard disk lain yang tertimpa.
4. Klik **SELECT**, arahkan ke berkas `sysimage-sdcard.img`.
5. Klik **START**, lalu tunggu sampai statusnya **READY**.

Kalau Rufus menawarkan mode penulisan, pilih **DD Image mode**. balenaEtcher juga bisa dipakai dan langkahnya serupa: *Flash from file* → *Select target* → *Flash*.

### Linux / macOS — `dd`

Cari dulu nama device kartu SD-nya, jangan menebak:

```bash
lsblk        # Linux, mis. /dev/sdb — bukan /dev/sdb1
diskutil list # macOS, mis. /dev/disk4
```

Lepas kaitan (unmount) partisinya, lalu tulis image-nya:

```bash
sudo umount /dev/sdX*
sudo dd if=sysimage-sdcard.img of=/dev/sdX bs=4M status=progress conv=fsync
sync
```

Ganti `/dev/sdX` dengan device kartu SD Anda. Perintah `dd` tidak minta konfirmasi dan tidak bisa dibatalkan — periksa dua kali sebelum menekan Enter.

## 3. Pasang CanMV IDE K230

CanMV punya IDE sendiri, turunan OpenMV IDE, lengkap dengan editor, terminal REPL, dan jendela pratinjau kamera.

1. Unduh **CanMV IDE K230** dari halaman unduhan 01Studio (<https://wiki.01studio.cc/en/docs/canmv_k230/download/>). Pada paket resource resmi, installer-nya ada di folder `01-Tools\01-Windows\CanMV IDE K230`.
2. Jalankan installer dan ikuti wizard-nya sampai selesai.
3. Kalau ikonnya tidak muncul di desktop, cari **"CanMV"** di menu Start — nama aplikasinya **CanMV IDE K230**.
4. Buka aplikasinya untuk memastikan instalasi berhasil.

## 4. Nyalakan Board

1. Pastikan board **tidak terhubung daya**, lalu masukkan kartu microSD yang sudah ditulis tadi.
2. Sambungkan board ke komputer dengan kabel Type-C.
3. Tunggu beberapa detik sampai boot selesai.

Board sudah menyala dengan benar kalau:

- Muncul drive baru bernama **CanMV** di File Explorer, dan
- Muncul port COM baru di Device Manager (di Linux: `/dev/ttyACM0`).

Kalau keduanya tidak muncul, tekan tombol **RESET** di board. Kalau masih belum, lihat bagian **Pemecahan Masalah** di akhir panduan ini.

> **Catatan**
> Jangan mencabut atau memasang kartu SD saat board menyala — kartunya berisiko rusak.

## 5. Program Pertama: LED Onboard

K230 punya banyak fungsi yang berbagi pin fisik yang sama, jadi sebelum sebuah pin dipakai sebagai GPIO, fungsinya harus dipilih dulu lewat **FPIOA** (*Field Programmable Input and Output Array*). Ini langkah yang tidak ada di dunia Arduino, dan paling sering terlewat oleh pemula.

LED biru onboard terhubung ke **GPIO52**; LED menyala saat pin diberi logika tinggi.

1. Buka CanMV IDE K230.
2. Klik ikon **connect** (bentuk rantai/plug) di kiri bawah, lalu pilih port board Anda.
3. Buat berkas baru, tempelkan kode berikut, lalu klik tombol **Run** (segitiga hijau).

```python
from machine import Pin, FPIOA
import time

# GPIO52 dipakai bersama beberapa fungsi lain — pilih dulu fungsinya sebagai GPIO
fpioa = FPIOA()
fpioa.set_function(52, FPIOA.GPIO52)

LED = Pin(52, Pin.OUT)  # objek LED: GPIO52, sebagai keluaran

while True:
    LED.value(1)   # logika tinggi (3,3V) — LED menyala; sama dengan LED.on()
    time.sleep(0.5)
    LED.value(0)   # logika rendah (0V) — LED padam; sama dengan LED.off()
    time.sleep(0.5)
```

LED biru akan berkedip tiap setengah detik. Hentikan program dengan tombol **Stop** di IDE.

Untuk sekadar menyalakan tanpa berkedip, cukup dua baris terakhir sebelum loop:

```python
LED.value(1)  # menyalakan LED
```

## 6. Uji Kamera dan Pratinjau di IDE

Inilah yang membedakan K230 dari board mikrokontroler biasa: gambar kamera bisa langsung diintip di jendela pratinjau IDE lewat `Display.VIRT` — tanpa perlu LCD terpasang.

```python
import time, os, sys
from media.sensor import *
from media.display import *
from media.media import *

sensor = Sensor()
sensor.reset()
sensor.set_framesize(Sensor.FHD)        # resolusi 1920x1080
sensor.set_pixformat(Sensor.RGB565)     # format piksel

# Display.VIRT + to_ide=True: gambar dikirim ke jendela pratinjau CanMV IDE
Display.init(Display.VIRT, sensor.width(), sensor.height(), to_ide=True)
MediaManager.init()                     # siapkan sumber daya multimedia
sensor.run()

clock = time.clock()

while True:
    clock.tick()
    img = sensor.snapshot()             # ambil satu frame
    Display.show_image(img)             # tampilkan di pratinjau IDE
    print(clock.fps())                  # laju frame, tercetak di terminal IDE
```

Yang dikerjakan tiap modul:

| Modul          | Perannya                                                                 |
| -------------- | ------------------------------------------------------------------------ |
| `Sensor`       | Inisialisasi kamera dan pengambilan frame — `reset()`, `set_framesize()`, `snapshot()` |
| `Display`      | Keluaran gambar; `Display.VIRT` untuk pratinjau IDE, atau LCD/HDMI kalau terpasang |
| `MediaManager` | Mengatur alokasi memori dan sumber daya multimedia; wajib dipanggil sekali sebelum `sensor.run()` |
| `time.clock()` | Penghitung laju frame — `tick()` memulai, `fps()` membaca hasilnya        |

Setelah kamera jalan, contoh-contoh machine vision di wiki (deteksi warna, QR code, AprilTag, deteksi wajah, YOLOv8) tinggal menumpang pada kerangka yang sama: ambil `img` dari `snapshot()`, olah, lalu tampilkan.

## 7. Menjalankan Kode Tanpa Komputer

Selama board tersambung ke IDE, kode berjalan dari komputer. Supaya board jalan sendiri begitu diberi daya:

1. Sambungkan board ke IDE, buka kode yang ingin dipakai.
2. Simpan ke board dengan nama **`main.py`** di folder `CanMV\sdcard`.
3. Putuskan koneksi IDE (klik ikon connect sekali lagi).
4. Tekan tombol **RESET**. Kode langsung berjalan.

Urutan boot-nya: `boot.py` dijalankan lebih dulu kalau ada, baru `main.py`. Kalau `boot.py` berisi `while True`, `main.py` tidak akan pernah dieksekusi — karena itu umumnya cukup pakai `main.py` saja.

Kalau `main.py` mengimpor pustaka Python lain, salin pustaka itu ke folder yang sama.

## Struktur Berkas di Board

Saat menyala, board tampil sebagai drive dengan dua folder utama:

| Folder    | Isinya                                                                 |
| --------- | ---------------------------------------------------------------------- |
| `sdcard`  | Pustaka MicroPython dan contoh program resmi di `sdcard/examples/`     |
| `data`    | Sisa ruang kartu SD, bebas dipakai untuk kode, gambar, audio, atau video |

Contoh di `sdcard/examples/` kadang tertinggal versi dibanding wiki, jadi kalau ada yang tidak jalan, bandingkan dengan kode di wiki resmi.

## Pemecahan Masalah

**Drive CanMV dan port COM tidak muncul sama sekali.** Tekan tombol RESET dulu. Kalau tetap kosong, penyebab tersering ada tiga: kabel Type-C yang hanya bisa mengecas, image yang gagal ditulis, atau kartu SD yang tidak kompatibel. Coba kabel lain, tulis ulang image, dan kalau perlu ganti kartu SD dengan merek berbeda.

**Kartu SD sudah ditulis tapi board tidak boot.** Pastikan berkas yang Anda tulis benar-benar `sysimage-sdcard.img` hasil ekstraksi, bukan berkas `.gz`-nya. Pastikan juga varian firmware-nya untuk board 01Studio, bukan varian board K230 pabrikan lain.

**Setelah ditulis, kartu SD di Windows terlihat cuma beberapa MB atau minta diformat.** Ini normal: image membuat beberapa partisi bergaya Linux yang tidak dikenali Windows. Jangan diformat — masukkan saja ke board.

**IDE gagal connect padahal port COM ada.** Tutup semua aplikasi lain yang memakai port serial itu (serial monitor, PuTTY). Pastikan Anda memakai CanMV IDE **K230**, bukan CanMV IDE untuk K210.

**LED tidak menyala.** Pastikan `fpioa.set_function(52, FPIOA.GPIO52)` dipanggil sebelum membuat objek `Pin` — tanpa itu pin masih memegang fungsi bawaannya dan perintah GPIO tidak berpengaruh.

**Pratinjau kamera hitam atau program berhenti di `sensor.reset()`.** Periksa kabel fleksibel kamera: arah pemasangan dan kuncian konektornya. Pastikan juga `MediaManager.init()` dipanggil sebelum `sensor.run()`.

**Program sebelumnya masih jalan sendiri saat board dinyalakan.** Ada `main.py` yang tertinggal di `sdcard`. Sambungkan board ke komputer, lalu hapus atau ganti nama berkas itu.

## Referensi

- **Wiki resmi 01Studio CanMV K230**: <https://wiki.01studio.cc/en/docs/canmv_k230/>
- **Getting Started (pemasangan image & IDE)**: <https://wiki.01studio.cc/en/docs/canmv_k230/getting_start/image>
- **Rilis firmware CanMV K230**: <https://github.com/kendryte/canmv_k230/releases>
- **Dokumentasi Kendryte K230 CanMV**: <https://www.kendryte.com/k230_canmv/en/main/>
