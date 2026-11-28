<div align="center">

# Laporan Praktikum 1–3
## Workshop DevOps — DevSecOps, Docker Engine, dan Docker Compose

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

- [Bab 1 — Pengantar DevSecOps](#bab-1--pengantar-devsecops)
- [Bab 2 — Docker Engine dan Image](#bab-2--docker-engine-dan-image)
- [Bab 3 — Docker Compose Multi-Container](#bab-3--docker-compose-multi-container)

---

## Bab 1 — Pengantar DevSecOps

### Praktikum 1: Menyiapkan Lingkungan Lab

![Membuat direktori lab](images/bab-1-3/01-direktori-lab.png)

> **Analisis.** Perintah `mkdir -p ~/devsecops-lab/{app,policy,reports,sbom,keys}` menyiapkan lima folder kerja sekaligus. Pembagiannya sudah mencerminkan alur DevSecOps: `app` untuk kode aplikasi, `policy` untuk aturan keamanan, `reports` untuk hasil pemindaian sebagai evidence, `sbom` untuk daftar komponen perangkat lunak, dan `keys` untuk kunci penandatanganan artefak.

![docker version dan docker compose version](images/bab-1-3/02-docker-version.png)

> **Analisis.** `docker version` menampilkan dua sisi arsitektur Docker. Sisi **Client** dan **Server** sama-sama Docker Engine Community 29.8.1 dengan API 1.56, sehingga tidak ada ketidakcocokan versi antara CLI dan daemon. Bagian Server juga memperlihatkan komponen di bawah daemon: `containerd` v2.3.5 sebagai *high-level runtime*, `runc` 1.5.1 sebagai *low-level runtime*, dan `docker-init` 0.19.0. Docker Compose v5.5.1 terpasang sebagai plugin. Output ini menjadi bukti versi tool yang dipakai selama praktikum, yang penting agar hasil dapat direproduksi.

![Versi tool pendukung dan SecurityOptions](images/bab-1-3/03-tool-security-options.png)

> **Analisis.** Tool pendukung sudah tersedia: git 2.39.5, OpenSSL 3.0.20, dan curl 7.88.1. Perintah `docker info --format '{{json .SecurityOptions}}'` menunjukkan daemon berjalan dengan tiga mekanisme keamanan bawaan: **AppArmor** (profil default), **seccomp** (profil builtin yang membatasi system call), dan **cgroupns** (namespace cgroup terpisah per container). Artinya, container yang dijalankan di host ini sudah mendapat lapisan isolasi dasar tanpa konfigurasi tambahan.

### Evaluasi dan Latihan Mandiri

**1. Mengapa DevSecOps tidak dapat direduksi menjadi penambahan scanner pada pipeline?**

DevSecOps tidak cukup diterapkan hanya dengan menambahkan alat pemindai keamanan (scanner) pada pipeline karena keamanan melibatkan manusia, proses, teknologi, dan kebijakan. Scanner membantu menemukan potensi kelemahan, tetapi tidak otomatis menentukan risiko terhadap bisnis, siapa yang bertanggung jawab memperbaikinya, dan apakah suatu rilis boleh dilanjutkan.

DevSecOps mengintegrasikan keamanan sepanjang siklus pengembangan, mulai dari perencanaan, penulisan kode, build, pengujian, deployment, hingga pemantauan aplikasi yang berjalan. Penerapannya membutuhkan kolaborasi antartim, aturan keamanan yang jelas, tindak lanjut temuan, serta bukti bahwa kontrol bekerja.

Sebagai contoh, scanner dapat menemukan dependensi yang rentan. Namun, apabila tidak ada penanggung jawab, tenggat perbaikan, dan aturan yang mengatur kelayakan rilis, temuan tersebut dapat diabaikan. Dengan demikian, keberadaan scanner belum membuktikan bahwa DevSecOps telah berjalan dengan baik.

**2. Evidence apa yang membedakan klaim kontrol dari kontrol yang benar-benar terverifikasi?**

Klaim kontrol merupakan pernyataan bahwa suatu pengamanan telah diterapkan. Kontrol yang terverifikasi memiliki bukti yang dapat diperiksa dan ditelusuri untuk menunjukkan bahwa pengamanan tersebut benar-benar dijalankan dan menghasilkan keputusan sesuai kebijakan.

| Klaim kontrol | Evidence atau bukti verifikasi |
|---|---|
| "Kode sudah diperiksa keamanannya." | Laporan pemindaian yang mencatat commit yang diperiksa, waktu pemeriksaan, versi tool, konfigurasi aturan, dan hasil temuan. |
| "Rilis yang melanggar kebijakan akan diblokir." | Konfigurasi security gate dan log pipeline yang menunjukkan rilis benar-benar dihentikan ketika kriteria pelanggaran terpenuhi. |
| "Image yang di-deploy telah diverifikasi." | Hasil verifikasi signature dan catatan deployment yang merujuk pada image digest yang sama. |
| "Komponen aplikasi telah diinventarisasi." | SBOM dalam format CycloneDX atau SPDX yang dikaitkan dengan versi artefak yang dirilis. |
| "Pengecualian risiko telah disetujui." | Dokumen waiver yang memuat alasan, pemilik risiko, pemberi persetujuan, kontrol kompensasi, dan tanggal kedaluwarsa. |

Evidence yang baik harus memiliki konteks yang memadai, seperti identitas artefak, commit, pipeline run, waktu, versi alat, serta keputusan pemeriksaan. Screenshot dapat menjadi pelengkap laporan, tetapi tidak cukup sebagai satu-satunya bukti karena informasi yang ditampilkan dapat terbatas dan sulit diproses ulang.

**3. Bagaimana shared responsibility memengaruhi ownership risiko dan tindak lanjut temuan?**

Shared responsibility berarti keamanan menjadi tanggung jawab bersama, tetapi setiap peran tetap memiliki tanggung jawab yang jelas. Prinsip ini tidak berarti semua orang melakukan seluruh pekerjaan keamanan atau setiap temuan menjadi tanggung jawab bersama tanpa pemilik tertentu.

| Peran | Tanggung jawab |
|---|---|
| Product owner atau pemilik risiko yang ditunjuk | Menilai dampak bisnis, menentukan prioritas, dan mengambil keputusan penerimaan risiko sesuai kewenangan. |
| Developer | Menerapkan secure coding dan memperbaiki kelemahan pada kode atau dependensi aplikasi. |
| Security engineer | Membantu memvalidasi temuan, menilai risiko, menyusun kebijakan, dan memberikan arahan perbaikan. |
| Platform engineer | Mengamankan lingkungan build, pipeline, dan registry. |
| Operator | Melakukan hardening, memantau sistem, dan menangani masalah keamanan operasional. |
| Auditor | Memeriksa kecukupan bukti penerapan kontrol. |

Shared responsibility juga membedakan pemilik risiko, yang bertanggung jawab terhadap keputusan risiko, dengan pelaksana perbaikan, yang mengerjakan tindakan teknis. Keduanya harus ditentukan agar temuan tidak diabaikan atau saling dilempar antartim.

Sebagai contoh, ketika ditemukan dependensi rentan, tim keamanan membantu menilai tingkat risikonya, developer memperbarui dependensi, dan pipeline memeriksa ulang hasil perbaikan. Apabila perbaikan harus ditunda, pihak yang berwenang perlu menyetujui waiver yang mencantumkan alasan, kontrol sementara, penanggung jawab, serta batas waktu. Temuan baru dinyatakan selesai setelah tersedia bukti bahwa perbaikannya efektif.

---

## Bab 2 — Docker Engine dan Image

### 1. Instalasi Docker Engine di Debian

![Instalasi Docker Engine](images/bab-1-3/04-instalasi-engine.png)

> **Analisis.** Instalasi dilakukan dari repository resmi Docker, bukan dari paket bawaan distro. Urutannya: memasang prasyarat (`ca-certificates`, `curl`, `gnupg`, `lsb-release`), mengunduh kunci GPG Docker ke `/etc/apt/keyrings/docker.gpg`, lalu menambahkan repository dengan opsi `signed-by` agar apt hanya menerima paket yang ditandatangani kunci tersebut. Setelah itu dipasang `docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`, dan `docker-compose-plugin`. Output menunjukkan sistem memakai Debian **bookworm** dengan mirror `kebo.pens.ac.id`. Langkah `usermod -aG docker $USER` memudahkan penggunaan Docker tanpa `sudo`, tetapi konsekuensinya setara memberi akses root (dibahas pada soal evaluasi nomor 3).

### 2. Menjalankan Container dan Dockerfile Custom Web Statis

![Menjalankan nginx dan image custom](images/bab-1-3/05-run-nginx.png)

> **Analisis.** `docker pull nginx:1.26` mengunduh image beserta seluruh layer-nya, lalu mencetak **digest** `sha256:41b194...`. Digest inilah identitas isi image yang tidak berubah, berbeda dengan tag. Container `web-public` dijalankan dari image tersebut dengan `-p 8080:80`. Output `docker ps` memperlihatkan dua container berjalan bersamaan: `web-public` (nginx:1.26) pada port 8080, dan `pens-app` dari image custom **`pens-web:1.0`** pada port 9090. Keduanya di-publish ke `0.0.0.0`, artinya dapat diakses dari semua interface jaringan host. Log nginx menunjukkan entrypoint menjalankan skrip konfigurasi lalu worker process mulai berjalan, menandakan server siap menerima request.

![Halaman default nginx di port 8080](images/bab-1-3/06-browser-nginx.png)

> **Analisis.** Mengakses `http://10.252.108.101:8080` menampilkan halaman **Welcome to nginx!**, yaitu konten bawaan image `nginx:1.26`. Ini membuktikan port mapping `8080→80` bekerja dan container dapat diakses dari luar VM. Label "Not secure" muncul karena koneksi masih HTTP biasa tanpa TLS.

![Halaman custom di port 9090](images/bab-1-3/07-browser-pens-web.png)

> **Analisis.** Port 9090 menampilkan halaman **Docker Lab PENS — Container berhasil berjalan.**, yaitu file `index.html` yang disalin ke image `pens-web:1.0` melalui instruksi `COPY`. Perbandingan kedua halaman ini menunjukkan bahwa image custom mewarisi Nginx dari base image, tetapi kontennya diganti oleh satu layer tambahan.

### Evaluasi dan Latihan Mandiri

**1. Mengapa penggunaan tag `latest` tidak dianjurkan untuk deployment yang harus reproducible?**

- **Alasan:** Tag `latest` bersifat *mutable* (dapat berubah sewaktu-waktu). Tag ini tidak menunjuk pada versi atau commit tertentu dari sebuah image, melainkan hanya merujuk pada pembaruan terakhir yang diunggah ke registry oleh maintainer.
- **Dampak terhadap reproducibility:** Jika deployment menggunakan tag `latest`, build atau deployment yang dilakukan hari ini bisa menghasilkan perilaku, dependensi, atau patch keamanan yang berbeda dengan deployment minggu depan. Untuk mencapai reproducibility (hasil yang konsisten dan dapat direproduksi), deployment harus menggunakan versi spesifik (misalnya `nginx:1.26.1`) atau, lebih baik lagi, image digest (hash SHA256) agar konten yang diambil selalu identik.

**2. Jelaskan peran containerd dan runc dalam arsitektur Docker.**

Dalam arsitektur modern, Docker daemon mendelegasikan tugas pengelolaan container ke lapisan bawah yang berstandar OCI (*Open Container Initiative*):

- **containerd** berperan sebagai *high-level container runtime*. Docker daemon (`dockerd`) berkomunikasi dengan containerd untuk mengelola seluruh lifecycle container, mulai dari transfer image, manajemen penyimpanan, setup jaringan, hingga pengawasan container (start, stop, pause, rm).
- **runc** berperan sebagai *low-level container runtime*. containerd memanggil runc untuk berinteraksi langsung dengan kernel Linux dalam membuat container. runc memanfaatkan fitur kernel seperti namespaces dan cgroups untuk menjalankan proses container sesuai OCI Runtime Specification, lalu keluar setelah proses container berjalan.

**3. Apa konsekuensi keamanan dari memasukkan user ke group `docker`?**

- **Konsekuensi keamanan:** Menambahkan akun pengguna reguler (non-root) ke group `docker` secara praktis memberikan hak setara root pada host tersebut.
- **Penjelasan:** Proses apa pun yang berjalan di bawah user anggota group `docker` dapat berkomunikasi langsung dengan socket Docker daemon (`/var/run/docker.sock`). Karena Docker daemon memiliki kendali penuh atas sistem, pengguna dapat menjalankan container dalam mode `--privileged` atau melakukan bind mount direktori akar host (`/`) ke dalam container, sehingga dapat membaca, mengubah, atau merusak seluruh file sistem host.

**4. Bandingkan layer image `nginx:1.26-alpine` dan image custom yang Anda buat.**

- **`nginx:1.26-alpine`** berfungsi sebagai base image yang sudah mencakup sistem operasi dasar Alpine Linux yang sangat ringan, library runtime dasar, serta binary Nginx beserta file konfigurasi default-nya. Image ini tersusun dari beberapa *read-only layer* turunan Alpine dan Nginx.
- **Image custom (`pens-web:1.0`)** dibangun di atas base image tersebut dengan menambahkan satu layer tambahan (melalui instruksi `COPY index.html`) yang berisi berkas web statis.
- **Keuntungan:** Berkat arsitektur *copy-on-write* dan sistem layering Docker, image custom tidak menduplikasi file OS Alpine maupun binary Nginx, melainkan hanya menumpuk layer baru yang sangat kecil untuk file `index.html`, sehingga ukuran total image tetap efisien.

**5. Kapan sebaiknya memilih VM daripada container?**

Pemilihan antara VM dan container bergantung pada kebutuhan isolasi, arsitektur, dan operasional.

- **Pilih Virtual Machine jika:**
  - Membutuhkan isolasi keamanan yang kuat dengan batas berbasis hypervisor, misalnya menjalankan workload multi-tenant yang tidak sepenuhnya dipercaya atau memitigasi potensi eksploitasi kernel.
  - Menjalankan aplikasi yang membutuhkan sistem operasi berbeda dengan host, misalnya guest OS Windows di atas hypervisor Linux atau sebaliknya.
  - Menggunakan *legacy workload* yang sulit atau tidak efisien untuk dikemas ke dalam proses tunggal berbasis container.
- **Pilih Container jika:**
  - Membangun arsitektur microservices, lingkungan dev/test, atau pipeline CI/CD yang membutuhkan waktu startup cepat (hitungan detik) dan overhead resource minimal.
  - Aplikasi dapat berjalan bersama di atas kernel sistem operasi host yang sama tanpa memerlukan kernel kustom sendiri.

### Catatan: Perbedaan `EXPOSE` dan `-p`

`EXPOSE` hanyalah metadata yang mendokumentasikan port aplikasi. Instruksi ini bersifat pasif dan tidak otomatis membuka port tersebut ke luar host. Sebaliknya, opsi `-p` adalah perintah aktif yang benar-benar memetakan alamat dan port host ke port container saat container dijalankan.

---

## Bab 3 — Docker Compose Multi-Container

### 1. Membuat Direktori Praktikum

![Membuat direktori bab-3](images/bab-1-3/08-direktori-bab3.png)

> **Analisis.** Direktori `~/docker-lab/bab-3` dibuat sebagai root proyek Compose. Nama folder ini juga menjadi nama project Compose (`bab-3`), sehingga semua resource yang dibuat nantinya berawalan `bab-3-` atau `bab-3_`.

### 2. Menulis `compose.yaml`

![File compose.yaml](images/bab-1-3/09-compose.png)

> **Analisis.** Stack terdiri dari tiga service dengan pembagian network yang sengaja dipisah:
> - **web** (`nginx:alpine`) hanya di-publish ke `127.0.0.1:8080`, memasang folder `html` dan `nginx.conf` secara read-only (`:ro`), dan hanya berada di network `frontend`.
> - **app** (dibangun dari `./app`) menerima konfigurasi database lewat environment variable, berada di dua network (`frontend` dan `backend`) sebagai penghubung, serta baru dijalankan setelah `db` **service_healthy**.
> - **db** (`postgres:16-alpine`) menyimpan data di named volume `pg-data` agar data bertahan walaupun container dihapus.
>
> Dengan desain ini, Nginx tidak dapat menjangkau database secara langsung karena tidak berada di network `backend`. Catatan keamanan: password database (`labpass123`) masih ditulis langsung di file. Untuk lingkungan nyata, nilai ini sebaiknya dipindahkan ke file `.env` yang tidak di-commit atau ke Docker secrets.

### 3. Membuat Aplikasi Flask

![app.py](images/bab-1-3/10-app-py.png)

![Endpoint /health](images/bab-1-3/11-health.png)

> **Analisis.** Fungsi `database_connection()` membaca parameter koneksi dari environment variable menggunakan `psycopg`, sehingga tidak ada kredensial yang ditulis di kode. Endpoint `/` menjalankan `SELECT version();` dan mengembalikan versi PostgreSQL dalam JSON; bila koneksi gagal, endpoint mengembalikan status `error` dengan kode **500**. Endpoint `/health` menjalankan `SELECT 1;` dan mengembalikan `healthy` (200) atau `unhealthy` (**503**). Kode 503 sengaja dipilih agar sistem pemantau dan proxy dapat membedakan "layanan belum siap" dari error aplikasi biasa.

### 4. Membuat Dockerfile Aplikasi

![Dockerfile aplikasi](images/bab-1-3/12-dockerfile.png)

> **Analisis.** Dockerfile memakai `python:3.12-slim` dan menyalin `requirements.txt` lebih dulu sebelum `app.py`. Urutan ini membuat layer `pip install` tetap ter-cache selama dependency tidak berubah, sehingga build ulang setelah mengubah kode menjadi cepat. Container berjalan sebagai user non-root `appuser` (UID 10001) dan aplikasi dilayani oleh `gunicorn` dengan 2 worker pada port 5000.

### 5. Membuat Konfigurasi Nginx

![nginx.conf di editor](images/bab-1-3/13-nginx-conf.png)

![Bagian akhir nginx.conf](images/bab-1-3/14-nginx-conf-akhir.png)

> **Analisis.** `upstream flask_backend` mengarah ke `app:5000`, yaitu nama service Flask yang di-resolve oleh DNS internal Compose. `location /` meneruskan request ke Flask sambil mengisi header `Host`, `X-Real-IP`, `X-Forwarded-For`, dan `X-Forwarded-Proto`. Batas waktu `proxy_connect_timeout 5s` dan `proxy_read_timeout 30s` mencegah Nginx menunggu terlalu lama bila backend macet. `location = /static.html` dilayani langsung oleh Nginx dari folder bind mount tanpa melewati Flask. Pada tangkapan editor pertama, isi konfigurasi terlihat tertempel dua kali (`}upstream flask_backend {` muncul di tengah file). Bila disimpan dalam kondisi itu, Nginx akan gagal start karena upstream terdefinisi ganda. Karena stack berjalan normal pada langkah berikutnya, duplikasi tersebut sudah dibersihkan sebelum file disimpan, sesuai bagian akhir file pada gambar kedua.

### 6. Membuat Halaman Statis (Opsional)

![static.html](images/bab-1-3/15-static-html.png)

> **Analisis.** Halaman `html/static.html` berisi judul "Docker Compose Bab 3" dan teks "Bind mount Nginx berhasil digunakan." Halaman ini dipakai untuk membuktikan bahwa file dari host terbaca oleh container Nginx melalui bind mount.

### 7. Memvalidasi Compose

![docker compose config](images/bab-1-3/16-compose-config.png)

![docker compose config --services](images/bab-1-3/17-config-services.png)

> **Analisis.** `docker compose config` menampilkan konfigurasi akhir yang sudah dinormalisasi: path build menjadi absolut (`/home/debian01/docker-lab/bab-3/app`), `depends_on` pada `app` memuat `condition: service_healthy` dan `required: true`, serta service `db` memiliki healthcheck `pg_isready -U labuser -d labdb` dengan interval 5 detik, timeout 5 detik, dan 5 kali percobaan. Healthcheck inilah yang menjadi dasar kondisi `service_healthy`. `config --services` mencantumkan tiga service (`db`, `app`, `web`), menandakan file valid. Output ini juga memperlihatkan password database secara terbuka, sehingga hasil `compose config` tidak boleh dibagikan sembarangan.

### 8. Menjalankan Stack

![docker compose up -d --build](images/bab-1-3/18-up-build.png)

> **Analisis.** Build selesai dalam 2,4 detik karena seluruh langkah Dockerfile (`[2/6]` sampai `[6/6]`) berstatus **CACHED** dari build sebelumnya. Base image dikunci melalui digest `python:3.12-slim@sha256:2f17fc04...`. Urutan startup sesuai dependensi: network `bab-3_backend` dan `bab-3_frontend` dibuat, `db-1` mencapai **Healthy** (6,2 detik), baru kemudian `app-1` (6,3 detik) dan `web-1` (6,5 detik) dijalankan. Ini membuktikan `depends_on` dengan `service_healthy` benar-benar menahan aplikasi sampai database siap.

### 9. Menguji Aplikasi

![Pengujian dengan curl](images/bab-1-3/19-curl.png)

> **Analisis.** Tiga pengujian membuktikan seluruh jalur berfungsi:
> - `curl http://localhost:8080/` mengembalikan versi **PostgreSQL 16.15** dengan pesan "Nginx, Flask, dan PostgreSQL berhasil terhubung", artinya request melewati Nginx → Flask → PostgreSQL.
> - `curl -i .../health` mengembalikan **HTTP/1.1 200 OK** dengan `{"status":"healthy"}`; header `Server: nginx/1.31.6` menunjukkan respons dikirim melalui Nginx.
> - `curl .../static.html` mengembalikan isi HTML dari bind mount tanpa melibatkan Flask.

### 10. Memeriksa Log

![docker compose logs](images/bab-1-3/20-logs.png)

> **Analisis.** Log gabungan memperlihatkan kondisi ketiga service:
> - **db**: `Database directory appears to contain a database; Skipping initialization` menunjukkan volume `pg-data` sudah berisi data dari run sebelumnya, jadi data bertahan antar-run. PostgreSQL 16.15 mendengarkan di port 5432.
> - **app**: gunicorn 23.0.0 berjalan di `0.0.0.0:5000` dengan dua worker (pid 7 dan 8).
> - **web**: muncul pesan `can not modify /etc/nginx/conf.d/default.conf (read-only file system?)`. Pesan ini bukan error, melainkan bukti bahwa mount konfigurasi benar-benar read-only.

### 11. Hasil di Browser

![Endpoint utama di browser](images/bab-1-3/21-browser-root.png)

![static.html di browser](images/bab-1-3/22-browser-static.png)

![Endpoint health di browser](images/bab-1-3/23-browser-health.png)

> **Analisis.** Ketiga endpoint memberikan hasil yang sama dengan pengujian `curl`: endpoint utama menampilkan JSON versi PostgreSQL, `/static.html` menampilkan halaman "Docker Compose Bab 3", dan `/health` menampilkan `{"status":"healthy"}`. Halaman dibuka melalui `10.252.108.101:8080`, padahal `compose.yaml` mengikat port ke `127.0.0.1`. Ini menandakan akses dilakukan melalui tunnel atau binding sempat diubah saat pengujian. Untuk konfigurasi akhir, binding ke `127.0.0.1` tetap dipertahankan agar layanan tidak terbuka ke jaringan.

### Evaluasi dan Latihan Mandiri

**1. Mengapa user-defined bridge lebih baik daripada default bridge untuk aplikasi multi-container?**

User-defined bridge lebih baik untuk aplikasi multi-container karena menyediakan isolasi jaringan yang lebih jelas dan memungkinkan container saling berkomunikasi menggunakan nama service/container melalui DNS. Hal ini membuat konfigurasi lebih mudah dan terstruktur dibandingkan default bridge, terutama ketika aplikasi terdiri dari beberapa container seperti frontend, backend, dan database.

**2. Apa risiko bind mount terhadap keamanan host?**

Bind mount memiliki risiko keamanan karena memberikan container akses langsung ke file atau direktori pada host. Jika container berhasil dikompromikan, penyerang dapat membaca, mengubah, atau menghapus file host yang di-mount, terutama jika menggunakan akses `rw`. Oleh karena itu, bind mount sebaiknya hanya digunakan pada direktori yang memang diperlukan dan menggunakan mode `ro` jika container hanya perlu membaca data.

**3. Apa perbedaan `docker compose down` dan `docker compose down -v`?**

`docker compose down` menghentikan dan menghapus container serta network yang dibuat Compose, tetapi volume tetap dipertahankan sehingga data seperti database tidak hilang. Sedangkan `docker compose down -v` juga menghapus volume yang digunakan Compose, sehingga data di dalamnya ikut terhapus. Karena itu, `down -v` harus digunakan dengan hati-hati, terutama jika terdapat database.

**4. Kapan `depends_on` dengan healthcheck lebih tepat daripada `depends_on` biasa?**

`depends_on` dengan healthcheck lebih tepat ketika sebuah service harus benar-benar siap digunakan sebelum service lain dijalankan. `depends_on` biasa hanya mengatur urutan startup container, tetapi tidak menjamin service sudah siap menerima koneksi. Dengan healthcheck, misalnya pada PostgreSQL menggunakan `pg_isready`, aplikasi dapat menunggu sampai database benar-benar sehat sebelum mulai melakukan koneksi.

**5. Bagaimana strategi backup volume untuk database produksi?**

Untuk backup volume database produksi, sebaiknya menggunakan mekanisme backup bawaan database seperti `pg_dump` untuk PostgreSQL, kemudian menyimpan hasil backup di lokasi yang berbeda dari server utama. Backup sebaiknya dilakukan secara otomatis dengan jadwal dan retensi tertentu, diamankan dengan enkripsi serta akses terbatas, dan yang paling penting diuji restore secara berkala untuk memastikan backup benar-benar dapat digunakan ketika terjadi kerusakan atau kehilangan data.
