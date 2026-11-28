<div align="center">

# Laporan Praktikum 4
## Workshop DevOps — Web Service, Reverse Proxy, dan TLS

<img src="images/logo-pens.png" alt="Logo PENS" width="160">

**Disusun oleh Kelompok 1**

| Nama | NRP |
|---|---|
| Andi Muhammad Ammar Arsyad | 3124600036 |
| Daffi' Achmad Wijayanto | 3124600047 |
| Yusuf Ramadhani Arianto | 3124600056 |

**Dosen Pengampu:** Dr. Ferry Astika Saputra, S.T., M.Sc.

</div>

---

## Daftar Isi

- [A. Visualisasi](#a-visualisasi)
- [B. Praktikum](#b-praktikum)
- [C. Catatan Kuliah](#c-catatan-kuliah)

---

## A. Visualisasi

### 1. Web Service sebagai Boundary

![Web service sebagai boundary](images/bab-4/01-vis-boundary.png)

> **Analisis.** Diagram ini menggambarkan reverse proxy sebagai satu-satunya pintu masuk (*boundary*) dari jaringan publik ke dalam network internal Docker. Client publik tidak pernah berbicara langsung dengan web app, database, atau auth service; semua request melewati reverse proxy terlebih dahulu. Karena posisinya di depan, fungsi-fungsi lintas layanan seperti terminasi TLS, penambahan header keamanan, logging akses, dan routing ditempatkan di proxy. Dengan begitu, service di belakangnya tidak perlu dibuka ke host, dan permukaan serangan (*attack surface*) cukup dijaga di satu titik.

### 2. HTTP, Routing, dan Header Terpercaya

![HTTP, routing, dan header terpercaya](images/bab-4/02-vis-routing-header.png)

> **Analisis.** Diagram ini menunjukkan alur sebuah request HTTP dari client hingga backend. Sebelum diteruskan, reverse proxy memvalidasi sumber IP dan menormalisasi URI agar path seperti `/api/../` atau encoding ganda tidak dipakai untuk mengakali aturan routing. Request yang valid diteruskan ke web app/backend, sedangkan request yang tidak dapat dilayani ditangani sebagai **gagal terkendali** dengan kode status yang jelas: `404 Not Found`, `405 Method Not Allowed`, `413 Payload Too Large`, `502 Bad Gateway`, atau `503 Service Unavailable`. Inti dari "header terpercaya" adalah bahwa header seperti `X-Forwarded-For` dan `X-Forwarded-Proto` hanya boleh dipercaya bila diisi oleh proxy, bukan dikirim langsung oleh client, karena header dari client mudah dipalsukan.

### 3. TLS dan Siklus Hidup Sertifikat

![TLS dan siklus hidup sertifikat](images/bab-4/03-vis-tls.png)

> **Analisis.** Diagram ini memperlihatkan urutan koneksi aman: (1) client mengirim request HTTP biasa, (2) reverse proxy mengalihkan (*redirect*) ke HTTPS, lalu (3) terjadi TLS handshake. Reverse proxy berperan sebagai titik **terminasi TLS**; setelah dekripsi selesai, request diteruskan ke backend, baik terenkripsi ulang maupun plaintext di network internal. Di sisi kanan terlihat tiga komponen siklus hidup sertifikat: *private key*, sertifikat (self-signed untuk lab, CA tepercaya dengan hostname valid untuk produksi), serta validasi dan pengujian (cek rotasi, tolak cipher usang, uji kegagalan hostname). Catatan pentingnya: kunci dan sertifikat dipasang sebagai *runtime secret* atau mount read-only, bukan dimasukkan ke image atau repository.

### 4. Availability, Health Check, dan Failure Mode

![Availability, health check, dan failure mode](images/bab-4/04-vis-availability.png)

> **Analisis.** Diagram ini menjelaskan bahwa ketersediaan layanan tidak cukup dinilai dari status container. Health check memeriksa backend secara berkala, dan orkestrasi Compose memakai hasilnya (misalnya `depends_on: condition: service_healthy`) untuk menentukan kapan proxy boleh mulai mengirim trafik. Bila backend gagal, kegagalan tersebut harus tercatat (*logging fault*), baik dari sisi backend maupun dari sisi reverse proxy yang menerima respons gagal. Dengan begitu, failure mode seperti backend belum siap atau crash dapat dideteksi dan dijelaskan, bukan hanya terlihat sebagai halaman error di sisi pengguna.

### 5. Implikasi Rekayasa dan Tata Kelola Perubahan

![Implikasi rekayasa dan tata kelola perubahan](images/bab-4/05-vis-tata-kelola.png)

> **Analisis.** Diagram ini menunjukkan alur perubahan konfigurasi yang terkendali. Tim DevSecOps menulis perubahan sebagai **konfigurasi sebagai kode** (dengan pemisahan konfigurasi dasar dan per-environment serta pencatatan versi), lalu perubahan melewati review dan testing sebelum diterapkan ke reverse proxy. Setiap penerapan didokumentasikan untuk audit, dan tersedia **proses rollback** yang mengembalikan nilai efektif konfigurasi ke versi sebelumnya bila perubahan bermasalah. Tujuannya agar perubahan pada komponen sepenting reverse proxy dapat ditelusuri, diuji, dan dibatalkan dengan aman.

---

## B. Praktikum

### 1. Direktori Kerja

![Membuat direktori kerja](images/bab-4/06-direktori.png)

> **Analisis.** Perintah `mkdir -p ~/docker-lab/bab-4/{apache/sites,nginx/conf,certs,logs/nginx,app}` membuat seluruh struktur folder sekaligus memakai *brace expansion*. Setiap folder punya peran yang terpisah: `apache/sites` untuk konten statis, `nginx/conf` untuk konfigurasi proxy, `certs` untuk sertifikat TLS, `logs/nginx` untuk log akses dan error, serta `app` untuk aplikasi Flask. Pemisahan ini memudahkan mount yang sempit dan read-only pada tahap berikutnya.

### 2. Sertifikat TLS Laboratorium

![Membuat sertifikat TLS self-signed](images/bab-4/07-sertifikat-tls.png)

> **Analisis.** Sertifikat dibuat dengan `openssl req -x509 -nodes -days 365 -newkey rsa:2048`, yaitu sertifikat self-signed dengan kunci RSA 2048 bit yang berlaku 365 hari. Opsi `-subj "/CN=localhost/O=DevSecOps Docker Lab"` mengisi identitas sertifikat, dan `-addext "subjectAltName=DNS:localhost,IP:127.0.0.1"` menambahkan SAN, karena browser modern memvalidasi hostname dari SAN, bukan dari CN. Setelah dibuat, `chmod 600 certs/lab.key` membatasi private key agar hanya bisa dibaca pemiliknya, sedangkan `chmod 644 certs/lab.crt` membiarkan sertifikat publik dapat dibaca. Deretan titik dan tanda plus pada output adalah proses pembangkitan bilangan prima untuk kunci RSA, bukan error.

### 3. File `compose.yaml`

![File compose.yaml](images/bab-4/08-compose.png)

> **Analisis.** Stack terdiri dari tiga service pada satu network `web-net`:
> - **proxy** (`nginx:alpine`) adalah satu-satunya service yang mem-publish port, dan hanya ke `127.0.0.1` (`8080→80` dan `8443→443`). Konfigurasi, sertifikat, dan folder log dipasang lewat bind mount; konfigurasi dan sertifikat bersifat read-only (`:ro`).
> - **apache-web** (`httpd:2.4-alpine`) menyajikan konten statis dari `apache/sites` secara read-only dan tidak membuka port ke host.
> - **flask-app** dibangun dari `./app` dan memiliki healthcheck Python yang memanggil `http://127.0.0.1:5000/health` setiap 5 detik.
>
> Bagian `depends_on` membuat proxy baru dijalankan setelah apache-web **started** dan flask-app **healthy**, sehingga proxy tidak meneruskan trafik ke backend yang belum siap.

### 4. File `nginx/conf/default.conf`

![Konfigurasi Nginx](images/bab-4/09-nginx-conf.png)

> **Analisis.** Konfigurasi Nginx mendefinisikan dua `upstream`: `apache_backend` (`apache-web:80`) dan `flask_backend` (`flask-app:5000`), yang dijangkau dengan nama service melalui DNS internal Docker.
> - Server pada port **80** hanya bertugas mengalihkan semua request ke HTTPS dengan `return 301 https://$host:8443$request_uri`.
> - Server pada port **443** memakai `ssl_certificate` dan `ssl_certificate_key` dari folder `certs`, dan hanya mengizinkan `TLSv1.2` dan `TLSv1.3`.
> - Tiga header keamanan ditambahkan pada semua respons: `X-Content-Type-Options: nosniff` (mencegah browser menebak tipe konten), `X-Frame-Options: DENY` (mencegah clickjacking), dan `Referrer-Policy: no-referrer`.
> - `location /` diteruskan ke Apache dan `location /api/` ke Flask, masing-masing dengan header `Host`, `X-Real-IP`, `X-Forwarded-For`, dan `X-Forwarded-Proto` yang diisi oleh proxy.

### 5. File `apache/sites/index.html`

![Halaman Apache](images/bab-4/10-apache-index.png)

> **Analisis.** Halaman HTML sederhana berjudul "Apache di Belakang Nginx" dengan tautan ke `/api/`. Halaman ini menjadi penanda yang mudah dikenali: bila teks ini muncul di browser melalui port 8443, berarti request berhasil melewati Nginx lalu dilayani oleh Apache.

### 6. File `app/requirements.txt`

![requirements.txt](images/bab-4/11-requirements.png)

> **Analisis.** Dependency Flask dipin ke versi tertentu (`Flask==3.1.2` dan `gunicorn==23.0.0`). Pinning versi membuat build dapat direproduksi dan mencegah perubahan perilaku akibat versi baru yang terpasang tanpa disadari.

### 7. File `app/app.py`

![app.py](images/bab-4/12-app-py.png)

> **Analisis.** Aplikasi Flask memiliki dua endpoint. Endpoint `/` mengembalikan JSON berisi `status`, nama service, pesan, dan nilai header `X-Forwarded-Proto` yang diterima dari proxy; nilai ini dipakai untuk membuktikan bahwa client sebenarnya terhubung melalui HTTPS. Endpoint `/health` mengembalikan `{"status": "healthy"}` dengan kode 200 dan dipakai oleh healthcheck Compose.

### 8. File `app/Dockerfile`

![Dockerfile](images/bab-4/13-dockerfile.png)

> **Analisis.** Image dibangun dari `python:3.12-slim`, memasang dependency dengan `--no-cache-dir` agar ukuran image lebih kecil, lalu membuat user sistem `appuser` dengan UID 10001 dan beralih ke user tersebut (`USER appuser`). Dengan begitu proses aplikasi tidak berjalan sebagai root. Aplikasi dijalankan dengan `gunicorn` (2 worker) pada port 5000, bukan dengan development server Flask, sehingga lebih layak untuk melayani trafik.

### 9. Validasi

![Daftar file proyek](images/bab-4/14-find-files.png)

> **Analisis.** Perintah `find . -maxdepth 3 -type f | sort` memastikan seluruh delapan file yang dibutuhkan sudah ada di tempat yang benar: konten Apache, tiga file aplikasi, pasangan sertifikat dan kunci, `compose.yaml`, dan konfigurasi Nginx.

![docker compose config](images/bab-4/15-compose-config.png)

> **Analisis.** `docker compose config` menampilkan konfigurasi efektif setelah Compose memproses file. Hasilnya menegaskan beberapa hal penting: seluruh bind mount sudah menjadi path absolut, mount konfigurasi dan sertifikat bernilai `read_only: true`, port proxy terikat ke `host_ip: 127.0.0.1`, dan ketiga service berada di network `bab-4_web-net` dengan driver `bridge`.

![docker compose config --services](images/bab-4/16-config-services.png)

> **Analisis.** `docker compose config --services` mencantumkan tiga service: `apache-web`, `flask-app`, dan `proxy`. Ini memastikan file Compose valid dan tidak ada service yang salah ketik atau terlewat.

### 10. Build dan Menjalankan Stack

![docker compose up -d --build](images/bab-4/17-build-up.png)

> **Analisis.** `docker compose up -d --build` membangun image `bab-4-flask-app` dalam enam tahap (dari `FROM` sampai `useradd`); tahap terlama adalah `pip install` (±28 detik). Setelah build selesai, network `bab-4_web-net` dibuat, `flask-app` mencapai status **Healthy**, lalu `apache-web` dan `proxy` dijalankan. Urutan ini sesuai dengan `depends_on` di `compose.yaml`.

![docker compose ps dan logs](images/bab-4/18-ps-logs.png)

> **Analisis.** `docker compose ps` menunjukkan ketiga container Up, dengan `flask-app` berstatus **healthy**. Kolom PORTS membuktikan hanya proxy yang terpublikasi ke host (`127.0.0.1:8080->80` dan `127.0.0.1:8443->443`); Apache (`80/tcp`) dan Flask (`5000/tcp`) hanya dapat dijangkau dari dalam network. Pada log terlihat peringatan Apache `AH00558` tentang `ServerName` yang tidak diatur; peringatan ini tidak berbahaya. Log Nginx juga memuat pesan `can not modify /etc/nginx/conf.d/default.conf (read-only file system?)`, yang justru membuktikan bahwa mount konfigurasi benar-benar read-only.

### 11. Pengujian Cepat

![curl HTTP dan HTTPS](images/bab-4/19-curl-http-https.png)

> **Analisis.** Request ke `http://localhost:8080/` dijawab **301 Moved Permanently** dengan `Location: https://localhost:8443/`, membuktikan redirect HTTP ke HTTPS berjalan. Request ke `https://localhost:8443/` (opsi `-k` karena sertifikat self-signed) dijawab **200 OK** dengan isi halaman Apache, dan respons memuat ketiga header keamanan: `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, dan `Referrer-Policy: no-referrer`.

![curl API dan openssl](images/bab-4/20-curl-api-openssl.png)

> **Analisis.** Endpoint `/api/` mengembalikan JSON dari Flask dengan `"forwarded_proto":"https"`, yang berarti Flask menerima informasi dari proxy bahwa client terhubung melalui HTTPS. Endpoint `/api/health` mengembalikan `{"status":"healthy"}` dengan header keamanan yang sama. Pemeriksaan `openssl s_client` menunjukkan koneksi memakai **TLSv1.3** dengan cipher `TLS_AES_256_GCM_SHA384` dan pertukaran kunci X25519. Pesan `verify error: self-signed certificate` adalah hasil yang diharapkan di lab, karena sertifikat tidak ditandatangani CA tepercaya.

### 12. Pemeriksaan Isolasi

![Pemeriksaan isolasi network](images/bab-4/21-isolasi.png)

> **Analisis.** `docker network inspect bab-4_web-net` menunjukkan network bertipe `bridge` dengan subnet `172.18.0.0/16`, berisi tiga container: `flask-app` (172.18.0.2), `apache-web` (172.18.0.3), dan `proxy` (172.18.0.4). Perintah `docker compose exec proxy wget -qO- http://apache-web/` berhasil mengambil halaman Apache dari dalam container proxy. Ini membuktikan bahwa backend dapat dijangkau oleh proxy melalui nama service, walaupun tidak dibuka ke host.

### 13. Log

![Log container dan Nginx](images/bab-4/22-log.png)

> **Analisis.** Log Apache mencatat request dari `172.18.0.4` (alamat container proxy), bukan dari IP client asli, karena Apache hanya melihat koneksi dari Nginx. Sebaliknya, `logs/nginx/access.log` mencatat seluruh pengujian sebelumnya dari `172.18.0.1` (gateway network): `HEAD /` dengan status 301, `GET /` dengan 200, serta `GET /api/` dan `GET /api/health` dengan 200, semuanya memakai `curl/7.88.1`. Pencatatan di proxy inilah yang membuat proxy menjadi titik audit untuk semua akses. `error.log` hanya berisi pesan `notice` saat worker Nginx mulai, tanpa error.

### 14. Menjalankan di Browser

![Halaman Apache di browser](images/bab-4/23-browser-apache.png)

![API Flask di browser](images/bab-4/24-browser-api.png)

![Health check di browser](images/bab-4/25-browser-health.png)

> **Analisis.** Ketiga halaman dibuka dari browser melalui `https://10.252.108.101:8443`: halaman Apache, endpoint `/api/` (dengan `"forwarded_proto":"https"`), dan `/api/health` (`{"status":"healthy"}`). Browser menampilkan peringatan **Not secure** karena sertifikat self-signed tidak dipercaya browser; koneksi tetap terenkripsi, tetapi identitas server belum terverifikasi. Perlu dicatat bahwa `compose.yaml` mengikat port ke `127.0.0.1`, sehingga akses dari alamat `10.252.108.101` menandakan port sempat dibuka ke interface lain atau diakses melalui tunnel. Untuk konfigurasi akhir, port sebaiknya tetap terikat ke `127.0.0.1` dan akses jarak jauh dilakukan melalui SSH tunnel.

### 15. Clean Up

![docker compose down](images/bab-4/26-cleanup.png)

> **Analisis.** `docker compose down` menghapus ketiga container (`proxy`, `apache-web`, `flask-app`) dan network `bab-4_web-net`. File pada bind mount di host, seperti sertifikat, konfigurasi, dan log, tidak ikut terhapus.

---

## C. Catatan Kuliah

1. **Perbedaan proses dan trap.** Proses adalah program yang sedang dieksekusi oleh sistem operasi, sedangkan trap adalah mekanisme *software interrupt* yang dipicu oleh kejadian di dalam proses tersebut.
2. **Analogi proses dan trap.** Analoginya seperti jam: proses adalah jamnya, sedangkan thread adalah jarumnya. Misalnya, ketika jarum detik sudah mencapai 60 detik, kejadian itu memicu jarum menit berubah.
3. **TLS.** *Transport Layer Security* adalah protokol keamanan kriptografi standar yang mengenkripsi data yang dikirimkan antara dua perangkat atau aplikasi melalui jaringan internet agar aman dari penyadapan.
4. **Slowloris.** Sebuah tool sekaligus jenis serangan DoS (*Denial of Service*) yang dirancang untuk melumpuhkan server web target dengan menggunakan bandwidth yang sangat minimal.
5. **Header HTTP sangat mudah dipalsukan.** Contohnya maraknya website dengan domain akademik yang ternyata berisi konten judi online.
6. **Readiness.** Saat men-deploy aplikasi, harus dipastikan *readiness*-nya, yaitu kesiapan menerima trafik dan memastikan semua dependency seperti database sudah terhubung. Status container yang running tidak menjamin aplikasi siap digunakan.
