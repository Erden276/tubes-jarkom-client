# Client Jaringan Komputer

Aplikasi client berbasis Command Line Interface (CLI) menggunakan Python untuk menguji fungsionalitas HTTP Web Server, HTTP Proxy Server, dan UDP Echo Server (QoS).

## Fitur Utama

1. **HTTP Client (TCP)**
   - Mendukung HTTP `GET` request.
   - Dapat digunakan untuk me-request file dari Web Server (Port 8000) atau melalui Proxy Server (Port 8080).
   - Menghitung **Waktu Respon (Response Time)** untuk mendemonstrasikan efektivitas Proxy Caching.
   - Menampilkan HTTP Headers dan opsi untuk menyimpan file (body) yang diunduh.

2. **UDP QoS Client**
   - Mengirim serangkaian paket *Ping* ke UDP Echo Server (Port 9000).
   - Mengukur metrik *Quality of Service (QoS)*:
     - Round Trip Time (RTT) per paket.
     - Rata-rata RTT.
     - Persentase *Packet Loss*.

## Persyaratan
- Python 3.x
- Tidak ada library eksternal yang diperlukan (Hanya menggunakan library bawaan seperti `socket`, `time`, dan `sys`).

## Cara Penggunaan

1. Pastikan Web Server dan Proxy Server sudah berjalan di terminal terpisah:
   ```bash
   python webserver.py
   python "proxy (1).py"
   ```

2. Jalankan `client.py`:
   ```bash
   python client.py
   ```

3. Ikuti menu interaktif di layar:
   - Pilih **1** untuk melakukan request HTTP ke Web/Proxy Server.
   - Pilih **2** untuk melakukan pengujian QoS menggunakan UDP ping.
   - Pilih **3** untuk keluar dari program.
