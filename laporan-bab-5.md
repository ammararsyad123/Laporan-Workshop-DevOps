<div align="center">

# Laporan Praktikum 5
## Workshop DevOps — Database PostgreSQL dalam Container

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

- [A. Latar Belakang](#a-latar-belakang)
- [B. Praktikum](#b-praktikum)
- [C. Verifikasi dan Skenario Pengujian](#c-verifikasi-dan-skenario-pengujian)
- [D. Permasalahan dan Solusi](#d-permasalahan-dan-solusi)
- [E. Rekomendasi Perbaikan untuk Production-like Environment](#e-rekomendasi-perbaikan-untuk-production-like-environment)

---

## A. Latar Belakang

Perkembangan arsitektur perangkat lunak modern mendorong penggunaan teknologi container, seperti Docker, untuk menjalankan berbagai layanan, termasuk sistem database relasional seperti PostgreSQL. Berbeda dengan layanan *stateless* yang dapat dihentikan dan diganti kapan saja, database menuntut perlakuan khusus karena data merupakan aset operasional utama yang harus dijaga keberlangsungannya. Menjalankan database di dalam container membawa tantangan tersendiri, terutama dalam memisahkan siklus hidup data dari umur container itu sendiri. Oleh karena itu, pengelolaan persistensi data melalui mekanisme volume yang tepat menjadi sangat krusial untuk mencegah kehilangan data ketika container didaur ulang atau mengalami kegagalan sistem.

Secara teknis, implementasi database dalam container mencakup proses inisialisasi yang terstruktur, manajemen integritas, dan ketersediaan layanan secara berkelanjutan. Fasilitas seperti *init script* (melalui `docker-entrypoint-initdb.d`) memungkinkan otomasi pembentukan skema dan pengisian data awal, tetapi pengembang harus memahami bahwa skrip ini hanya dieksekusi saat volume data masih kosong. Selain itu, PostgreSQL di dalam Docker tetap mempertahankan prinsip operasional database relasional secara penuh, seperti kepatuhan transaksi ACID (*Atomicity, Consistency, Isolation, Durability*) dan manajemen konkurensi. Penggunaan antarmuka administrasi seperti pgAdmin serta healthcheck yang akurat juga diperlukan untuk memastikan arsitektur yang dibangun tidak hanya berjalan secara teori, tetapi juga siap menerima koneksi secara stabil.

Pada akhirnya, keberhasilan menjalankan layanan database tidak hanya diukur dari status container yang aktif, melainkan dari kesiapan tata kelola, keamanan, dan strategi pemulihan bencana (*disaster recovery*). Aspek keamanan seperti penerapan hak akses minimal (*least privilege*), perlindungan secret (menghindari password dalam bentuk plaintext), dan isolasi jaringan merupakan lapisan pertahanan yang mutlak diperlukan dalam operasional harian. Lebih dari itu, siklus kelola data mewajibkan pengujian backup dan restore (misalnya menggunakan `pg_dump` dan `pg_restore`) secara berkala. Tujuannya adalah memastikan layanan database yang dibangun memiliki integritas, kerahasiaan, ketersediaan, dan kemampuan pemulihan (*recoverability*) yang dapat diandalkan ketika diterapkan pada lingkungan produksi.

---

## B. Praktikum

### 1. Membuat Direktori Bab 5

![Membuat direktori](images/bab-5/01-direktori.png)

> **Analisis.** `mkdir -p ~/docker-lab/bab-5/{init,backup,pgadmin,scripts}` menyiapkan empat folder: `init` untuk skrip SQL inisialisasi, `backup` untuk hasil dump, `pgadmin` untuk konfigurasi server pgAdmin, dan `scripts` untuk skrip backup/restore.

### 2. Membuat `.env.example`, `.env`, dan `.gitignore`

![Membuat .env dan memeriksa permission](images/bab-5/02-env-ls.png)

> **Analisis.** File `.env.example` dibuat sebagai template tanpa nilai rahasia sebenarnya, lalu disalin menjadi `.env`. Perintah `chmod 600 .env` membatasi file kredensial agar hanya dapat dibaca dan ditulis pemiliknya. Hasil `ls -la` membuktikan perbedaannya: `.env` berpermission `-rw-------`, sedangkan `.env.example` tetap `-rw-r--r--` karena aman untuk dibagikan.

![Isi .gitignore](images/bab-5/03-gitignore.png)

> **Analisis.** `.gitignore` mengecualikan `.env`, `backup/*.dump`, `backup/*.sha256`, dan `backup/*.log`. Dengan begitu kredensial dan dump database (yang berisi data asli) tidak ikut masuk repository Git.

### 3. Membuat `compose.yaml`

![Membuka compose.yaml](images/bab-5/04-nano-compose.png)

![Isi compose.yaml](images/bab-5/05-compose.png)

> **Analisis.** Stack terdiri dari dua service pada network `data-net`:
> - **postgres-db** (`postgres:16-alpine`) mengambil nama database, user, dan password dari variabel `.env` (`${POSTGRES_DB}` dan seterusnya), sehingga tidak ada nilai rahasia yang ditulis di `compose.yaml`. Data disimpan di named volume `pg-data`, folder `init` dipasang read-only ke `/docker-entrypoint-initdb.d`, dan port hanya dibuka ke `127.0.0.1:5432`. Healthcheck memakai `pg_isready` dengan interval 5 detik, 10 kali percobaan, dan `start_period` 10 detik. Penulisan `$${POSTGRES_USER}` (dua tanda dolar) membuat variabel dievaluasi di dalam container, bukan oleh Compose.
> - **pgadmin** (`dpage/pgadmin4:latest`) dibuka di `127.0.0.1:5050`, memakai volume `pgadmin-data`, memasang `servers.json` secara read-only, dan baru dijalankan setelah `postgres-db` **service_healthy**.
>
> Keduanya memakai `restart: unless-stopped` agar otomatis hidup kembali bila crash. Catatan: image pgAdmin masih memakai tag `latest`, yang sebaiknya dipin ke versi tertentu agar reproducible.

### 4. Membuat `init/01-schema.sql` dan `pgadmin/servers.json`

![Membuka 01-schema.sql](images/bab-5/06-nano-schema.png)

![Isi 01-schema.sql](images/bab-5/07-schema-sql.png)

> **Analisis.** Skrip membuat tabel `students` (dengan `id BIGSERIAL PRIMARY KEY`, `nrp` yang `UNIQUE NOT NULL`, `name`, dan `created_at` berdefault waktu sekarang), mengisi dua data awal, lalu membuat index `idx_students_name` pada kolom `name`. Penggunaan `IF NOT EXISTS` dan `ON CONFLICT (nrp) DO NOTHING` membuat skrip **idempoten**: aman dijalankan ulang tanpa error atau data ganda. File ini otomatis dijalankan PostgreSQL saat container pertama kali dibuat, yaitu ketika volume `pg-data` masih kosong.

![Membuka servers.json](images/bab-5/08-nano-servers.png)

![Isi servers.json](images/bab-5/09-servers-json.png)

> **Analisis.** `servers.json` mendaftarkan server PostgreSQL ke pgAdmin secara otomatis, sehingga tidak perlu ditambahkan manual lewat antarmuka web. Server bernama "PostgreSQL Bab 5" dalam grup "Laboratorium DevSecOps", dengan `Host` diisi **`postgres-db`** (nama service, bukan `localhost`), port 5432, database `labdb`, user `labuser`, dan `SSLMode: prefer`. Password sengaja tidak ditulis di file ini, sehingga pgAdmin memintanya saat pertama kali terhubung.

### 5. Membuat Script Backup dan Restore

![Membuka backup.sh](images/bab-5/10-nano-backup.png)

![Isi backup.sh](images/bab-5/11-backup-sh.png)

> **Analisis.** `scripts/backup.sh` diawali `set -Eeuo pipefail` agar skrip langsung berhenti bila ada perintah yang gagal, variabel yang belum didefinisikan, atau pipe yang error. Skrip memastikan `.env` ada, memuat variabelnya, lalu menjalankan `pg_dump` di dalam container dengan format **custom** serta opsi `--no-owner` dan `--no-privileges` agar dump dapat direstore ke database lain tanpa bergantung pada role asal. Nama file memakai timestamp UTC (`labdb-YYYYMMDDTHHMMSSZ.dump`). Setelah itu `test -s` memastikan file tidak kosong, dan `sha256sum` membuat file checksum untuk verifikasi keutuhan.

![Membuka restore-test.sh](images/bab-5/12-nano-restore.png)

![Isi restore-test.sh](images/bab-5/13-restore-sh.png)

> **Analisis.** `scripts/restore-test.sh` menerima path file dump sebagai argumen dan menolak berjalan bila argumen kosong atau file berukuran nol. Bila ada file `.sha256`, checksum diverifikasi terlebih dahulu. Restore dilakukan ke database terpisah `labdb_restore_test`: database lama dihapus (`dropdb --if-exists`), dibuat ulang (`createdb`), lalu diisi dengan `pg_restore`. Pendekatan ini menguji backup tanpa menyentuh database utama `labdb`.

### 6. Permission dan Validasi (Perintah B)

![Permission dan validasi](images/bab-5/14-validasi.png)

![docker compose config --services](images/bab-5/15-config-services.png)

> **Analisis.** `chmod +x` membuat kedua skrip dapat dieksekusi. `find` mencantumkan delapan file proyek, termasuk `.env` yang memang ada secara lokal walaupun tidak di-commit. `docker compose config` menampilkan konfigurasi setelah variabel `.env` disisipkan; di sini terlihat nilai sebenarnya seperti `PGADMIN_DEFAULT_EMAIL: admin@example.local`. Karena output ini memuat kredensial, hasil `compose config` tidak boleh disimpan ke repository atau dibagikan. `config --services` mengonfirmasi dua service: `postgres-db` dan `pgadmin`.

### 7. Menjalankan Stack (Perintah C)

![docker compose up, ps, dan logs](images/bab-5/16-up-ps-logs.png)

> **Analisis.** `docker compose up -d` menarik image pgAdmin (54,3 detik), membuat network `bab-5_data-net` serta volume `bab-5_pg-data` dan `bab-5_pgadmin-data`. `postgres-db` mencapai **Healthy** lalu `pgadmin` dijalankan. Log pertama PostgreSQL berisi proses inisialisasi cluster baru (locale `en_US.utf8`, encoding UTF8), yang menandakan volume masih kosong sehingga init script ikut dijalankan. Namun `docker compose ps` menunjukkan **pgadmin berstatus `Restarting (1)`**. Penyebabnya ditemukan pada tahap verifikasi: email `admin@example.local` ditolak oleh pgAdmin (lihat bagian D nomor 7).

### 8. Uji Schema dan Data Awal (Perintah D)

![Uji schema dan data awal](images/bab-5/17-uji-schema.png)

> **Analisis.** `\dt` menampilkan satu tabel, `public.students`, milik `labuser`. Query `SELECT` mengembalikan dua baris awal (`31230001 Mahasiswa Satu` dan `31230002 Mahasiswa Dua`) dengan `created_at` yang sama persis, karena keduanya dimasukkan dalam satu perintah `INSERT` oleh init script. Ini membuktikan `01-schema.sql` benar-benar dijalankan saat inisialisasi.

### 9. Uji Persistensi Volume (Perintah E)

![Uji persistensi volume](images/bab-5/18-persistensi.png)

> **Analisis.** Data ketiga (`31230003 Mahasiswa Tiga`) dimasukkan dengan hasil `INSERT 0 1`. Stack kemudian dihentikan dengan `docker compose down`, yang menghapus kedua container dan network, lalu dijalankan kembali dengan `up -d`. Query setelahnya tetap mengembalikan **3 baris**. Ini membuktikan data tersimpan di volume `pg-data`, bukan di filesystem container, sehingga bertahan walaupun container dihapus dan dibuat ulang.

### 10. Backup (Perintah F)

![Backup database](images/bab-5/19-backup.png)

> **Analisis.** `./scripts/backup.sh` mencetak dua baris `[PASS]`: file `labdb-20261006T062410Z.dump` dan checksum-nya. `ls -lh` menunjukkan ukuran dump **3,4K** (tidak kosong) dan file checksum 101 byte. `sha256sum --check` memberikan hasil **OK**, artinya isi dump sama persis dengan saat checksum dibuat.

### 11. Restore Test (Perintah G)

![Restore test](images/bab-5/20-restore.png)

> **Analisis.** Dump terbaru dipilih otomatis dengan `find ... | sort | tail -n 1`, lalu checksum-nya diverifikasi (**OK**). Pesan `NOTICE: database "labdb_restore_test" does not exist, skipping` wajar karena ini restore pertama dan `dropdb --if-exists` tidak menemukan database untuk dihapus. Hasil restore menunjukkan `total_students = 3` dan `[PASS] Restore berhasil`, lalu query ke `labdb_restore_test` mengembalikan ketiga mahasiswa yang sama dengan sumber.

### 12. Monitoring Dasar

![Monitoring dasar](images/bab-5/21-monitoring.png)

> **Analisis.** Beberapa pemeriksaan kesehatan dijalankan:
> - `docker compose ps`: `postgres-db` **Up (healthy)**, tetapi `pgadmin` masih `Restarting (1)`.
> - Log PostgreSQL berisi `Database directory appears to contain a database; Skipping initialization`, yang menegaskan bahwa init script tidak dijalankan ulang karena volume sudah berisi data. Ada juga `database system was shut down` diikuti `ready to accept connections`, menandakan shutdown sebelumnya berlangsung bersih.
> - `pg_isready` menjawab `accepting connections`, dan `SELECT version()` mengembalikan PostgreSQL 16.15.
> - `docker volume ls` menampilkan `bab-5_pg-data`, `bab-5_pgadmin-data`, dan `bab-3_pg-data` dari praktikum sebelumnya, karena volume tidak terhapus oleh `compose down` biasa.

### 13. Cleanup (Perintah I)

![Cleanup](images/bab-5/22-cleanup.png)

> **Analisis.** Database uji `labdb_restore_test` dihapus terlebih dahulu dengan `dropdb --if-exists`, lalu `docker compose down` menghapus container dan network. Volume sengaja tidak dihapus (tanpa opsi `-v`), sehingga data `labdb` tetap aman untuk praktikum berikutnya.

---

## C. Verifikasi dan Skenario Pengujian

### 1. `docker compose config`

![Verifikasi docker compose config](images/bab-5/23-v-config.png)

![Verifikasi config --services](images/bab-5/24-v-services.png)

Pengujian ini dilakukan untuk memastikan bahwa file `compose.yaml` memiliki struktur dan sintaks yang benar. Perintah `docker compose config` digunakan untuk menampilkan hasil konfigurasi Docker Compose setelah variabel dari file `.env` diproses. Apabila tidak terdapat pesan error, konfigurasi dapat digunakan untuk menjalankan service.

Selain itu, perintah `docker compose config --services` digunakan untuk melihat daftar service yang berhasil dikenali oleh Docker Compose. Dari hasil pengujian terlihat terdapat dua service, yaitu `postgres-db` dan `pgadmin`. Hal ini menunjukkan bahwa konfigurasi service pada file Compose sudah berhasil dibaca dengan benar.

> **Analisis.** Konfigurasi efektif juga menunjukkan port pgAdmin terikat ke `host_ip: 127.0.0.1` dan bind mount `servers.json` bernilai `read_only: true`.

### 2. PostgreSQL Berstatus Healthy

![PostgreSQL healthy](images/bab-5/25-v-healthy.png)

> **Analisis.** `postgres-db` berstatus **Up (healthy)** 13 detik setelah dijalankan, dengan port hanya terbuka di `127.0.0.1:5432`. Status healthy berasal dari healthcheck `pg_isready`, bukan sekadar status container yang berjalan.

### 3. Tabel `students` dan Data Awal Tersedia

![Tabel students tersedia](images/bab-5/26-v-tabel.png)

> **Analisis.** Tabel `students` tersedia dengan tiga baris. Dua baris pertama memiliki `created_at` yang sama (dari init script), sedangkan baris ketiga memiliki waktu berbeda (06:23:02) karena dimasukkan manual pada uji persistensi.

### 4. pgAdmin Terhubung Lewat Hostname `postgres-db`

![Login pgAdmin ditolak dengan email .local](images/bab-5/27-v-pgadmin-login.png)

![pgAdmin terhubung ke PostgreSQL](images/bab-5/28-v-pgadmin-browser.png)

> **Analisis.** Gambar pertama memperlihatkan pesan **"Email/Username is not valid"**, yaitu bukti bahwa email `admin@example.local` ditolak pgAdmin. Setelah email diganti menjadi `admin@example.com`, pgAdmin dapat diakses. Pada Object Explorer, grup "Laboratorium DevSecOps" berisi server "PostgreSQL Bab 5" yang terdaftar otomatis dari `servers.json`, dengan dua database dan skema `public`. Ini membuktikan pgAdmin terhubung ke PostgreSQL melalui hostname service `postgres-db` di network `data-net`.

### 5. Data Tetap Ada Setelah `down` dan `up`

![Data dilihat dari pgAdmin](images/bab-5/29-v-persistensi-pgadmin.png)

> **Analisis.** Query `SELECT * FROM students` di Query Tool pgAdmin mengembalikan **3 baris** (total rows: 3), termasuk data `Mahasiswa Tiga` yang ditambahkan sebelum stack dihentikan. Struktur kolom juga terlihat sesuai skema: `id` bigint sebagai primary key, `nrp` character varying(20), `name` text, dan `created_at` timestamp with time zone.

### 6. Backup Berukuran > 0 dan Checksum Valid

![Ukuran backup](images/bab-5/30-v-backup-size.png)

![Checksum valid](images/bab-5/31-v-checksum.png)

> **Analisis.** File dump berukuran 3,4K (lebih dari nol) dan `sha256sum --check` menghasilkan **OK**. Kedua syarat ini harus terpenuhi agar backup dianggap layak diuji restore.

### 7. Restore Berhasil ke `labdb_restore_test`

![Restore berhasil](images/bab-5/32-v-restore.png)

> **Analisis.** Skrip restore memverifikasi checksum, membuat database `labdb_restore_test`, memulihkan dump, lalu menghitung `total_students = 3` dan mencetak `[PASS] Restore berhasil ke database: labdb_restore_test`.

### 8. Isi Hasil Restore Sama dengan Sumber

![Perbandingan sumber dan restore](images/bab-5/33-v-restore-sama.png)

![diff sumber dan restore](images/bab-5/34-v-diff.png)

> **Analisis.** Isi tabel di `labdb` (sumber) dan `labdb_restore_test` (hasil restore) ditampilkan berdampingan, dan keduanya berisi tiga baris yang sama. Perbandingan kemudian dibuat otomatis dengan `diff` terhadap output `psql -At` (tanpa header dan format tabel) dari kedua database. Karena `diff` tidak menemukan perbedaan, perintah setelah `&&` dijalankan dan mencetak `[PASS] Data sumber dan restore identik`. Cara ini lebih kuat daripada membandingkan secara visual karena hasilnya dapat diulang dan diotomasi.

### 9. Credential dan Dump Tidak Masuk Git

![git init](images/bab-5/35-v-git-init.png)

![git status](images/bab-5/36-v-git-status.png)

![git check-ignore](images/bab-5/37-v-check-ignore.png)

> **Analisis.** Setelah `git init`, `git status --short` hanya menampilkan `.env.example`, `.gitignore`, `compose.yaml`, `init/`, `pgadmin/`, dan `scripts/` sebagai file baru. File `.env` dan isi folder `backup/` tidak terlihat. `git check-ignore -v` memastikan alasannya secara eksplisit: `.env` diabaikan oleh baris 1 `.gitignore`, file `.dump` oleh baris 2, dan file `.sha256` oleh baris 3. Dengan demikian credential dan dump database dipastikan tidak ikut masuk Git. Branch juga diganti menjadi `main` dengan `git branch -m main`.

---

## D. Permasalahan dan Solusi

### 1. PostgreSQL dan pgAdmin tidak dapat saling terhubung

**Permasalahan:** Pada saat konfigurasi pgAdmin, koneksi ke PostgreSQL dapat gagal apabila hostname yang digunakan adalah `localhost`. Hal ini terjadi karena PostgreSQL dan pgAdmin berjalan pada container yang berbeda. Di dalam container pgAdmin, `localhost` mengarah ke container pgAdmin itu sendiri, bukan ke container PostgreSQL.

**Solusi:** Menggunakan nama service Docker, yaitu `postgres-db`, sebagai hostname PostgreSQL pada konfigurasi `servers.json`. Kedua service juga ditempatkan pada network Docker yang sama, yaitu `data-net`, sehingga dapat berkomunikasi menggunakan nama service.

### 2. Data database berpotensi hilang ketika container dihentikan atau dibuat ulang

**Permasalahan:** Container bersifat sementara. Apabila data PostgreSQL hanya disimpan di dalam filesystem container, data dapat hilang ketika container dihapus atau dibuat ulang.

**Solusi:** Menggunakan Docker named volume `pg-data` yang dipasang pada direktori penyimpanan PostgreSQL `/var/lib/postgresql/data`. Dengan cara tersebut, data tersimpan di luar siklus hidup container. Pada pengujian praktikum, data yang ditambahkan tetap tersedia setelah menjalankan `docker compose down` dan `docker compose up -d`.

### 3. Init script tidak dijalankan kembali ketika container PostgreSQL direstart

**Permasalahan:** File `init/01-schema.sql` hanya dijalankan ketika volume data PostgreSQL masih kosong. Jika volume `pg-data` sudah pernah diinisialisasi, perubahan pada file SQL tidak otomatis dijalankan kembali.

**Solusi:** Memahami bahwa folder `/docker-entrypoint-initdb.d` hanya digunakan untuk proses inisialisasi pertama. Untuk pengujian ulang dari awal, volume dapat dihapus apabila data praktikum memang tidak diperlukan. Untuk penggunaan yang lebih serius, perubahan struktur database sebaiknya menggunakan mekanisme *migration*.

### 4. Backup belum tentu valid walaupun file backup berhasil dibuat

**Permasalahan:** File hasil `pg_dump` dapat saja terbentuk tetapi kosong atau rusak. Jika hanya melihat keberadaan file, belum dapat dipastikan bahwa backup benar-benar dapat digunakan.

**Solusi:** Script `backup.sh` memeriksa bahwa file backup berukuran lebih dari nol menggunakan `test -s`, kemudian membuat checksum SHA-256. Backup tersebut selanjutnya diuji dengan proses restore ke database terpisah, yaitu `labdb_restore_test`.

### 5. Restore berisiko menimpa database utama

**Permasalahan:** Apabila proses restore langsung dilakukan ke database utama `labdb`, kesalahan dalam file backup atau proses restore dapat mengganggu data yang sedang digunakan.

**Solusi:** Restore dilakukan ke database terpisah bernama `labdb_restore_test`. Setelah proses restore selesai, isi tabel diperiksa dan dibandingkan dengan database sumber. Dengan cara ini, backup dapat diuji tanpa merusak database utama.

### 6. Password dan file backup berisiko masuk ke repository Git

**Permasalahan:** File `.env` mengandung kredensial PostgreSQL dan pgAdmin, sedangkan folder `backup/` berisi dump database. Jika file tersebut masuk ke repository, informasi sensitif atau data database dapat terekspos.

**Solusi:** Menambahkan `.env`, file `.dump`, checksum, dan file log backup ke `.gitignore`. Pada praktikum juga dilakukan pengecekan menggunakan `git status` dan `git check-ignore` untuk memastikan credential dan dump tidak masuk repository.

### 7. Container pgAdmin terus-menerus restart

**Permasalahan:** Setelah `docker compose up -d`, `docker compose ps` menunjukkan pgAdmin berstatus `Restarting (1)`, sementara PostgreSQL sudah healthy. Halaman login pgAdmin juga menampilkan pesan "Email/Username is not valid". Penyebabnya adalah nilai `PGADMIN_DEFAULT_EMAIL=admin@example.local`: pgAdmin versi terbaru memvalidasi format email dan menolak domain khusus seperti `.local`, sehingga proses setup awal gagal dan container keluar dengan kode 1, lalu di-restart terus oleh kebijakan `restart: unless-stopped`.

**Solusi:** Mengganti nilai `PGADMIN_DEFAULT_EMAIL` di `.env` menjadi alamat dengan domain yang valid, yaitu `admin@example.com`, lalu menjalankan ulang stack. Setelah itu pgAdmin dapat diakses dan login berhasil sebagai `admin@example.com`. Bila volume `pgadmin-data` sudah sempat terisi konfigurasi yang gagal, volume tersebut perlu dihapus terlebih dahulu agar setup awal diulang. Pelajaran dari masalah ini: status container perlu selalu diperiksa dengan `docker compose ps` dan `docker compose logs`, bukan hanya dari pesan `Started` saat `up`.

---

## E. Rekomendasi Perbaikan untuk Production-like Environment

Pada praktikum Bab 5, kredensial seperti password PostgreSQL dan password default pgAdmin masih disimpan sebagai plaintext di file `.env` dan diteruskan ke container sebagai environment variable, sehingga nilainya ikut tampil pada `docker compose config` dan `docker inspect`. Untuk demonstrasi hal ini masih dapat diterima, tetapi untuk produksi tidak boleh dilakukan karena kredensial berpotensi bocor dan disalahgunakan pihak yang tidak bertanggung jawab.

**Solusi:** Simpan password database sebagai Docker/Compose secret (file runtime) dan berikan ke PostgreSQL melalui variabel `POSTGRES_PASSWORD_FILE`, bukan `POSTGRES_PASSWORD` plaintext di `compose.yaml` atau environment variable.

```yaml
services:
  postgres-db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: labdb
      POSTGRES_USER: labuser
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

```bash
mkdir -p secrets
openssl rand -base64 24 > secrets/db_password.txt
chmod 600 secrets/db_password.txt
echo "secrets/" >> .gitignore
```

**Alasan:**

1. Password tidak tertanam di Dockerfile, image layer, maupun repository, dan tidak muncul pada `docker inspect` atau daftar environment proses, sehingga risiko kebocoran lebih kecil dibanding environment variable.
2. Secret dipasang sebagai file di `/run/secrets/` yang hanya dapat dibaca oleh service yang diberi akses.
3. Password acak yang kuat dan file secret yang dikecualikan dari version control memenuhi prinsip pengelolaan credential pada bab ini.

Selain itu, image `dpage/pgadmin4:latest` sebaiknya dipin ke versi tertentu, dan pgAdmin cukup dijalankan saat dibutuhkan (atau diakses melalui SSH tunnel), karena antarmuka administrasi database merupakan target serangan yang bernilai tinggi.
