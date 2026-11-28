<div align="center">

# Laporan Praktikum 6
## Workshop DevOps — Centralized Logging dengan Fluent Bit dan PostgreSQL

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
- [B. Praktikum 6](#b-praktikum-6)
- [C. Evaluasi dan Latihan Mandiri](#c-evaluasi-dan-latihan-mandiri)
- [D. Skenario Logging pada Aplikasi PMB](#d-skenario-logging-pada-aplikasi-pmb)
- [E. Hasil Verifikasi Skenario PMB](#e-hasil-verifikasi-skenario-pmb)
- [F. Permasalahan dan Solusi](#f-permasalahan-dan-solusi)
- [G. Analisis Celah Keamanan](#g-analisis-celah-keamanan)
- [H. Jawaban Pertanyaan Analitis Skenario PMB](#h-jawaban-pertanyaan-analitis-skenario-pmb)
- [I. Perbedaan Prometheus dan Fluent Bit](#i-perbedaan-prometheus-dan-fluent-bit)
- [J. Kesimpulan](#j-kesimpulan)

---

## A. Latar Belakang

Aplikasi modern umumnya tidak lagi berjalan sebagai satu program tunggal, melainkan sebagai kumpulan service yang masing-masing berjalan di dalam container. Setiap container menulis log-nya sendiri ke stdout, sehingga ketika terjadi gangguan, tim operasi harus membuka log dari banyak tempat dan mencocokkannya secara manual. Cara ini lambat, mudah salah, dan log akan ikut hilang ketika container dihapus atau dibuat ulang. Karena itu dibutuhkan **centralized logging**, yaitu mekanisme yang mengumpulkan log dari seluruh service ke satu backend penyimpanan agar dapat ditelusuri, dikorelasikan, dan dianalisis secara terpusat.

Pada praktikum ini centralized logging dibangun menggunakan **Fluent Bit** sebagai collector dan **PostgreSQL** sebagai backend penyimpanan. Docker mengirimkan log setiap container melalui logging driver `fluentd` ke Fluent Bit, kemudian Fluent Bit menyangga (*buffer*) log tersebut di filesystem dan meneruskannya ke tabel `logs.fluentbit` dengan kolom `data` bertipe JSONB. Agar log mudah dianalisis, aplikasi menulis **structured log** dalam format JSON yang memuat field konsisten seperti `timestamp`, `service`, `severity`, `event`, dan `request_id`. Field `request_id` berfungsi sebagai *correlation ID* yang memungkinkan satu transaksi ditelusuri melintasi beberapa service.

Selain aspek fungsional, centralized logging juga membawa tanggung jawab keamanan. Log tidak boleh memuat password, cookie, token, maupun data pribadi; pipeline harus diuji ketahanannya ketika collector atau database log tidak tersedia; dan hasil investigasi harus didasarkan pada bukti yang dapat diverifikasi. Oleh karena itu, selain praktikum dasar, laporan ini juga memuat skenario logging pada aplikasi **Portal PMB (Penerimaan Mahasiswa Baru)**: alur normal, injeksi kegagalan berupa timeout dependency, pemulihan, serta pengujian ketahanan pipeline log, disertai analisis celah keamanan dan perbandingan Fluent Bit dengan Prometheus sebagai dua pilar observability yang berbeda.

---

## B. Praktikum 6

### 1. Menyiapkan `.env`

![File .env](images/bab-6/01-env.png)

File `.env.example` berisi daftar variabel lingkungan yang dibutuhkan stack, lalu disalin menjadi `.env` yang dibaca otomatis oleh Docker Compose. Dengan cara ini nilai konfigurasi tidak ditulis langsung di `compose.yaml`, sehingga file Compose dapat dibagikan tanpa ikut membagikan credential.

- `POSTGRES_DB`, `POSTGRES_USER`, dan `POSTGRES_PASSWORD`: nama database, user admin, dan password yang dibuat image PostgreSQL saat inisialisasi pertama.
- `FLUENTBIT_DB_USER` dan `FLUENTBIT_DB_PASSWORD`: akun khusus yang dipakai Fluent Bit untuk menulis log. Akun ini dipisahkan dari admin agar Fluent Bit hanya mendapat hak yang ia butuhkan (*least privilege*).

Password pada contoh hanya untuk laboratorium. Pada lingkungan nyata nilai ini harus dibuat acak dan file `.env` tidak boleh dibagikan.

### 2. Menyiapkan `.gitignore`

![File .gitignore](images/bab-6/02-gitignore.png)

File `.gitignore` mencegah file sensitif atau file hasil runtime ikut masuk ke repository Git:

- `.env`: berisi password database dan akun Fluent Bit.
- `*.log`: file log lokal yang dapat memuat data operasional.
- `reports/`: folder hasil pengujian dan evidence yang dibuat saat praktikum.

### 3. File `compose.yaml`

![File compose.yaml](images/bab-6/03-compose.png)

File `compose.yaml` mendefinisikan seluruh service praktikum. Service **postgres-db** berperan sebagai backend penyimpanan log:

- `image: postgres:16-alpine` memakai PostgreSQL 16 berbasis Alpine yang berukuran kecil.
- `environment` mengambil nilai dari `.env` melalui sintaks `${VARIABEL}`. Variabel `FLUENTBIT_DB_USER` dan `FLUENTBIT_DB_PASSWORD` diteruskan agar dapat dibaca oleh script inisialisasi.
- `volumes`: `pg-data` menyimpan data PostgreSQL di luar siklus hidup container, sedangkan folder `./init` dipasang read-only (`:ro`) ke `/docker-entrypoint-initdb.d` agar script di dalamnya dijalankan otomatis saat volume masih kosong.
- `networks`: `logging-net` menempatkan database pada network yang sama dengan Fluent Bit sehingga Fluent Bit dapat menghubunginya memakai nama service `postgres-db`.
- `healthcheck` menjalankan `pg_isready` setiap 5 detik, dengan timeout 5 detik, maksimal 12 kali percobaan, dan masa tunggu awal 10 detik. Tanda `$$` dipakai agar Compose tidak mengganti variabel tersebut, sehingga yang dibaca adalah variabel di dalam container.
- `restart: unless-stopped` membuat container dijalankan ulang otomatis bila berhenti tanpa sengaja.

Service **fluent-bit** berperan sebagai collector log:

- Memakai image `fluent/fluent-bit:4.2.8` dengan versi yang dikunci agar hasil praktikum dapat direproduksi.
- File `fluent-bit.conf` dipasang read-only, dan volume `flb-storage` dipakai sebagai buffer filesystem di `/var/log/flb-storage` sehingga antrean log tidak hilang ketika container dibuat ulang.
- Port `24224` (input forward, tujuan logging driver Docker) dan `2020` (HTTP monitoring) hanya dibuka pada `127.0.0.1`, sehingga tidak dapat diakses dari luar host.

Bagian berikutnya pada file yang sama mendefinisikan tiga service generator (`generator-auth`, `generator-api`, `generator-worker`) berbasis `alpine:3.20`. Ketiganya mencetak baris JSON ke stdout lalu selesai, dan memakai logging driver `fluentd` untuk mengirim log ke `127.0.0.1:24224`. Tag yang dihasilkan berbentuk `docker.<nama-container>`, seperti yang terlihat pada hasil query PostgreSQL.

### 4. Menginisiasi Logging

![Script init/01-init-logging.sh](images/bab-6/04-init-logging.png)

Script `init/01-init-logging.sh` dijalankan otomatis oleh image PostgreSQL saat database pertama kali dibuat. Tugasnya menyiapkan akun, schema, dan tabel yang akan diisi Fluent Bit:

- `set -Eeuo pipefail` membuat script langsung berhenti bila ada perintah gagal, variabel belum didefinisikan, atau salah satu bagian pipeline gagal.
- Baris `: "${VARIABEL:?pesan}"` memastikan keempat variabel wajib sudah terisi. Jika belum, script berhenti dengan pesan yang jelas, misalnya `POSTGRES_USER belum diatur`.
- `psql --set=ON_ERROR_STOP=1` menghentikan eksekusi SQL pada error pertama. Nama user dan password dikirim sebagai variabel psql (`--set=fb_user`, `--set=fb_password`), bukan disambung langsung ke teks SQL.
- `SELECT format('CREATE ROLE %I LOGIN PASSWORD %L', ...)` lalu `\gexec` membuat role Fluent Bit hanya jika belum ada (`WHERE NOT EXISTS`). `%I` dan `%L` meng-quote identifier dan literal dengan aman sehingga terhindar dari SQL injection.
- `CREATE SCHEMA logs` dan tabel `logs.fluentbit` dengan tiga kolom: `tag` (asal log), `time` (waktu record), dan `data` bertipe JSONB (isi log beserta metadata container). Struktur ini sesuai dengan format yang ditulis plugin output `pgsql` milik Fluent Bit.
- Index `idx_fluentbit_time` (urut menurun) mempercepat pencarian log terbaru, dan `idx_fluentbit_tag` mempercepat filter berdasarkan sumber log.

Bagian selanjutnya pada script yang sama membuat view `logs.recent_logs` untuk melihat log terbaru dan memberikan hak akses yang dibutuhkan akun Fluent Bit. Script ini hanya berjalan sekali, yaitu saat volume `pg-data` masih kosong.

### 5. Menyiapkan Konfigurasi Fluent Bit

![File fluent-bit.conf](images/bab-6/05-fluent-bit-conf.png)

File `fluent-bit/fluent-bit.conf` mengatur jalur log dari input sampai output. Isinya terbagi menjadi tiga bagian:

- **`[SERVICE]`** (pengaturan global): `Flush 1` mengirim data ke output setiap 1 detik; `Daemon Off` agar Fluent Bit tetap berjalan di foreground sebagai proses utama container; `storage.path` menentukan lokasi buffer di disk; `storage.sync normal` dan `storage.checksum on` menjaga keutuhan chunk; `storage.backlog.mem_limit 10M` membatasi memori saat memuat ulang backlog; dan `HTTP_Server On` pada port 2020 menyediakan endpoint health dan metrics.
- **`[INPUT] forward`**: menerima log dari logging driver Docker pada port 24224. `Mem_Buf_Limit 10M` membatasi pemakaian memori, dan `storage.type filesystem` membuat data disangga di disk, tidak hanya di memori.
- **`[OUTPUT] pgsql`**: `Match *` mengirim semua tag ke PostgreSQL di host `postgres-db` port 5432, memakai akun Fluent Bit, ke tabel `fluentbit` (berada di schema `logs`). `storage.total_limit_size 256M` membatasi ukuran antrean di disk untuk output ini.
- **`[OUTPUT] stdout`**: mencetak salinan log dalam format `json_lines` ke log container Fluent Bit sebagai alat bantu debugging.

Konfigurasi ini tidak menyetel `Retry_Limit`, sehingga Fluent Bit memakai nilai bawaan, yaitu satu kali percobaan ulang. Dampaknya terlihat pada pengujian buffering di akhir bagian ini.

### 6. File `queries/analysis.sql`

![File queries/analysis.sql](images/bab-6/06-analysis-sql.png)

File `queries/analysis.sql` berisi query untuk menganalisis log yang tersimpan:

- `\pset pager off` dan `\timing on` membuat hasil tampil langsung tanpa pager dan menampilkan durasi setiap query.
- **Query 1** menghitung total event beserta waktu event pertama dan terakhir, untuk mengetahui jumlah dan rentang waktu data.
- **Query 2** menghitung jumlah log per tag, untuk memastikan setiap service benar-benar mengirim log.
- **Query 3** menampilkan metadata dari Docker logging driver: `container_name` (tanda `/` di depannya dihapus dengan `replace`), `source` (stdout atau stderr), dan potongan 160 karakter pertama isi log.
- **Query 4** mencari log dengan severity ERROR. Isi log aplikasi masih berupa teks JSON di dalam field `log`, sehingga pencarian dilakukan dengan pola `ILIKE '%"severity":"ERROR"%'`.

### 7. File `scripts/generate-logs.sh`

![Script generate-logs.sh](images/bab-6/07-generate-logs-sh.png)

Script `scripts/generate-logs.sh` menjalankan pipeline dan menghasilkan log uji:

- `cd "$(dirname "$0")/.."` memindahkan direktori kerja ke root proyek sehingga script dapat dipanggil dari folder mana pun.
- Script memeriksa keberadaan `.env` dan berhenti dengan pesan `[FAIL]` bila file tersebut tidak ada.
- `docker compose up -d postgres-db fluent-bit` menyalakan database dan collector terlebih dahulu, karena logging driver membutuhkan Fluent Bit yang sudah siap menerima koneksi.
- Perulangan `for attempt in {1..30}` memanggil endpoint health Fluent Bit setiap 2 detik (maksimal sekitar 60 detik). Jika sampai percobaan ke-30 belum siap, script berhenti dengan pesan error.
- `docker compose up -d --force-recreate` membuat ulang ketiga generator. Generator selesai setelah mencetak log, sehingga perlu dibuat ulang agar berjalan kembali setiap kali script dijalankan.

### 8. File `scripts/test-buffering.sh`

![Script test-buffering.sh](images/bab-6/08-test-buffering-sh.png)

Script `scripts/test-buffering.sh` menguji apakah log tetap tersimpan ketika database log tidak tersedia:

- `set -a; source .env; set +a` memuat semua variabel dari `.env` sebagai environment variable agar dapat dipakai oleh perintah `psql`.
- Fungsi `count_rows()` menghitung jumlah baris di `logs.fluentbit`. Opsi `--tuples-only` dan `--no-align` membuat keluaran hanya berupa angka sehingga dapat disimpan ke variabel.
- Script mencatat jumlah awal (`before`), menghentikan `postgres-db`, lalu menjalankan ulang ketiga generator selama 25 detik. Selama periode ini Fluent Bit tidak dapat menulis ke database dan harus menyangga log di buffer.
- Bagian akhir script menyalakan kembali `postgres-db`, menunggu, lalu menampilkan jumlah record sesudah pemulihan dan selisihnya terhadap jumlah awal.

### 9. Memberi Izin Eksekusi dan Memvalidasi Berkas

```bash
chmod +x init/01-init-logging.sh
chmod +x scripts/generate-logs.sh scripts/test-buffering.sh
bash -n init/01-init-logging.sh
bash -n scripts/generate-logs.sh
bash -n scripts/test-buffering.sh
docker compose config --quiet
```

![Izin eksekusi dan validasi](images/bab-6/09-chmod-validasi.png)

Langkah ini memastikan semua berkas siap dijalankan sebelum stack dinyalakan:

- `chmod +x` memberi izin eksekusi pada script inisialisasi dan kedua script pengujian. Tanpa izin ini script tidak dapat dijalankan langsung, dan script di `docker-entrypoint-initdb.d` tidak akan dieksekusi.
- `bash -n` memeriksa sintaks script tanpa menjalankannya, sehingga kesalahan penulisan seperti tanda kutip atau blok `if` yang tidak tertutup dapat ditemukan lebih awal.
- `docker compose config --quiet` memvalidasi struktur `compose.yaml` setelah variabel dari `.env` dimasukkan.

Semua perintah selesai tanpa pesan apa pun, yang berarti tidak ditemukan kesalahan sintaks maupun konfigurasi.

### 10. Validasi Konfigurasi Fluent Bit tanpa Menjalankan Seluruh Stack

```bash
docker compose run --rm --no-deps fluent-bit \
  --dry-run \
  --config=/fluent-bit/etc/fluent-bit.conf
```

![Dry-run Fluent Bit](images/bab-6/10-dry-run.png)

Perintah ini menguji konfigurasi Fluent Bit tanpa menyalakan seluruh stack:

- `docker compose run --rm` membuat container sementara dari service `fluent-bit` dan menghapusnya setelah selesai.
- `--no-deps` mencegah Compose ikut menyalakan service lain, seperti PostgreSQL.
- `--dry-run` membuat Fluent Bit hanya membaca dan memeriksa file konfigurasi, lalu keluar tanpa mulai memproses log.

Pada percobaan pertama Docker mengunduh image `fluent/fluent-bit:4.2.8`, kemudian Fluent Bit menampilkan pesan `configuration test is successful`. Artinya seluruh section, parameter, dan plugin pada `fluent-bit.conf` valid.

### 11. Menjalankan Pipeline dan Menghasilkan Log

```bash
./scripts/generate-logs.sh
sleep 25
docker compose ps --all
```

![Menjalankan pipeline](images/bab-6/11-generate-logs-ps.png)

Setelah `./scripts/generate-logs.sh` dijalankan, Docker mengunduh image `postgres:16-alpine` dan `alpine:3.20`. Container `postgres-db` mencapai status Healthy, `fluent-bit` berstatus Started, lalu ketiga generator dibuat dan dijalankan.

Perintah `sleep 25` memberi waktu agar generator selesai mencetak log dan Fluent Bit sempat mengirimkannya ke PostgreSQL. Hasil `docker compose ps --all` menunjukkan:

- `fluent-bit` berstatus Up dengan port `127.0.0.1:2020` dan `127.0.0.1:24224`.
- `postgres-db` berstatus Up (healthy).
- Ketiga generator berstatus **Exited (0)**. Ini kondisi normal, karena generator memang dirancang berhenti setelah selesai mencetak log, dan kode keluar 0 berarti selesai tanpa error. Opsi `--all` diperlukan agar container yang sudah berhenti tetap ditampilkan.

### 12. Memeriksa Monitoring Fluent Bit

```bash
curl -fsS http://127.0.0.1:2020/api/v1/health
```

![Endpoint health Fluent Bit](images/bab-6/12-health.png)

Endpoint HTTP Fluent Bit pada port 2020 merespons dengan informasi build: versi 4.2.8, edisi Community, dan daftar `flags` berisi fitur yang dikompilasi, misalnya `FLB_HAVE_METRICS`, `FLB_HAVE_TLS`, dan `FLB_HAVE_IN_STORAGE_BACKLOG`. Respons ini membuktikan bahwa HTTP server Fluent Bit aktif dan proses collector berjalan, sehingga endpoint ini dapat dipakai untuk pengecekan kesehatan.

```bash
curl -fsS http://127.0.0.1:2020/api/v1/metrics
```

![Endpoint metrics Fluent Bit](images/bab-6/13-metrics.png)

Endpoint `/api/v1/metrics` menampilkan metrik internal Fluent Bit dalam format JSON:

- `input.forward.0`: jumlah record dan byte yang diterima dari logging driver Docker. `storage_backlog.1` menunjukkan data backlog dari buffer disk.
- `output.pgsql.0` dan `output.stdout.1`: `proc_records` dan `proc_bytes` (data yang berhasil dikirim), `errors` (jumlah kegagalan), `retries` dan `retries_failed` (percobaan ulang dan yang gagal), serta `dropped_records` (record yang dibuang).

Semua nilai bernilai 0. Metrik Fluent Bit disimpan di memori dan dihitung ulang dari nol setiap kali proses Fluent Bit dimulai, misalnya setelah container dibuat ulang atau di-restart, sehingga log yang dikirim oleh proses sebelumnya tidak ikut terhitung. Jadi nilai 0 tidak berarti database belum berisi log; metrik hanya menggambarkan aktivitas sejak proses Fluent Bit yang sedang berjalan dimulai. Metrik `retries_failed` dan `dropped_records` adalah indikator terpenting untuk mendeteksi kehilangan log, sehingga layak dipantau terus-menerus.

### 13. Memverifikasi Record PostgreSQL

![Jumlah record per tag](images/bab-6/14-count-tag.png)

Query `SELECT tag, count(*) FROM logs.fluentbit GROUP BY tag` menunjukkan ketiga generator (`docker.bab-6-generator-api-1`, `-auth-1`, dan `-worker-1`) masing-masing memiliki 40 record. Artinya log dari ketiga sumber berhasil melewati seluruh jalur: stdout container, logging driver, Fluent Bit, hingga PostgreSQL.

![View logs.recent_logs](images/bab-6/15-recent-logs.png)

Perintah `TABLE logs.recent_logs` menampilkan isi view log terbaru. Setiap baris memuat waktu, tag, nama container, sumber (stdout), dan potongan isi log. Isi log berupa JSON terstruktur dengan field yang konsisten, misalnya `{"service":"worker","severity":"ERROR","event":"retry_test","attempt":20}`. Struktur ini memungkinkan log difilter per service, severity, atau event tanpa parsing teks yang rumit.

### 14. Menguji Buffering dan Pemulihan

![Hasil test-buffering.sh](images/bab-6/16-test-buffering-hasil.png)

Hasil `./scripts/test-buffering.sh`:

- Jumlah awal record adalah **120**. Container `postgres-db` dihentikan, lalu ketiga generator dijalankan selama 25 detik.
- Setelah `postgres-db` dinyalakan kembali, jumlah record menjadi **125**. Kenaikannya hanya 5 record, padahal ketiga generator mencetak jauh lebih banyak event selama periode tersebut.

Log Fluent Bit menjelaskan penyebabnya. Pesan `could not translate host name "postgres-db"` muncul karena container yang dihentikan juga dihapus dari DNS internal Docker. Setelah itu muncul pesan `chunk '...flb' cannot be retried`, yang berarti chunk tersebut dibuang, bukan disimpan untuk dikirim kemudian.

Kehilangan ini terjadi karena output `pgsql` tidak menyetel `Retry_Limit`, sehingga hanya ada satu kali percobaan ulang. Buffer filesystem 256 MB tidak menolong, karena chunk dibuang sebelum database pulih. Perbaikannya adalah menambahkan `Retry_Limit no_limits` pada output `pgsql`. Temuan yang sama terbukti kembali pada skenario aplikasi PMB (bagian D, Tahap D). Pengujian ini menunjukkan bahwa pipeline belum menjamin pengiriman log ketika backend tidak tersedia.

---

## C. Evaluasi dan Latihan Mandiri

### 1. Apa risiko kehilangan log ketika Fluent Bit tidak tersedia?

- **Kehilangan visibilitas (*blind spot*)**: kehilangan evidence (bukti) atau jejak aktivitas aplikasi. Jika pada saat yang sama terjadi crash atau insiden keamanan pada container, tidak ada data riwayat untuk melakukan troubleshooting atau audit karena log tidak sampai ke storage (PostgreSQL).
- **Efek backpressure pada aplikasi**: jika Docker logging driver dikonfigurasi secara *blocking* (menunggu log terkirim) dan Fluent Bit mati, container aplikasi bisa mengalami hang atau tertahan karena gagal menulis log ke stdout/stderr.
- **Buffer penuh dan data drop**: jika menggunakan mode asinkron dengan buffer, memori atau disk host dapat penuh oleh tumpukan log yang antre. Jika batas buffer tercapai, log lama atau baru akan dibuang (*dropped*) secara permanen.

### 2. Mengapa structured logging lebih mudah dianalisis dibanding plain text logging?

- **Tidak memerlukan parsing teks (regex) yang rumit**: plain text berupa untaian kalimat panjang. Untuk mencari "tingkat error" atau "nama user", analis harus membuat regular expression yang mudah rusak jika format spasi atau kalimat diubah sedikit saja oleh developer.
- **Field yang konsisten (key-value)**: structured logging (seperti JSON) menyimpan data dalam format objek. Setiap informasi memiliki kunci yang jelas, misalnya `"severity": "ERROR"` atau `"container": "nginx"`.
- **Performa indexing dan query**: format terstruktur memungkinkan database (seperti PostgreSQL dengan tipe data JSONB) mengindeks field tertentu. Hal ini mempercepat pencarian, pemfilteran, dan agregasi (seperti menghitung jumlah error dalam 1 jam terakhir) dibandingkan pencarian kata pada teks mentah.

### 3. Kapan PostgreSQL tidak lagi cocok sebagai log storage utama?

PostgreSQL adalah database relasional yang dirancang untuk transaksi ACID (*Atomicity, Consistency, Isolation, Durability*), bukan untuk aliran data log yang sangat masif. PostgreSQL menjadi tidak cocok ketika:

- **Volume log sangat besar (skala produksi tinggi)**: sistem menerima ribuan hingga jutaan baris log per detik (*high write throughput*). PostgreSQL akan memakan terlalu banyak CPU dan operasi I/O disk untuk mengelola indeks (seperti GIN index untuk JSONB), sehingga performanya menurun drastis.
- **Kebutuhan retensi yang sangat panjang**: menyimpan log bergiga-giga atau bertera-tera di database relasional memakan biaya penyimpanan yang sangat mahal.
- **Solusi pengganti**: untuk lingkungan produksi dengan beban masif, alat yang dirancang khusus untuk log analitik seperti Elasticsearch/OpenSearch, Grafana Loki, atau ClickHouse jauh lebih efisien dalam hal kompresi dan kecepatan pencarian log.

### 4. Apa perbedaan log untuk observability dan log forensik?

- **Log observability**: tujuannya menjaga operasional dan keandalan sistem. Digunakan oleh tim engineer/DevOps untuk debugging, melacak letak error, latensi request, dan performa aplikasi (contoh: log HTTP 500, durasi query lambat). Data ini biasanya memiliki retensi pendek (dihapus setelah beberapa hari atau minggu) karena informasi lama cepat menjadi tidak relevan.
- **Log forensik (security/audit)**: tujuannya pelacakan insiden keamanan dan investigasi kepatuhan (*compliance*). Digunakan oleh tim keamanan untuk menjawab 5W1H: siapa yang mengakses, kapan, pada data apa, dan apa hasil keputusannya (contoh: log login gagal, perubahan hak akses). Log forensik bersifat *immutable* (tidak boleh diubah), aksesnya sangat dibatasi (*read-only*), sering diberi checksum untuk menjamin integritasnya, dan disimpan sangat lama (berbulan-bulan hingga bertahun-tahun).

### 5. Buat query SQL untuk menampilkan jumlah log per menit dalam 10 menit terakhir

```sql
SELECT date_trunc('minute', time) AS menit,
       count(*)                   AS jumlah_log
FROM logs.fluentbit
WHERE time >= (now() AT TIME ZONE 'UTC') - INTERVAL '10 minutes'
GROUP BY menit
ORDER BY menit;
```

Kolom `time` bertipe `TIMESTAMP WITHOUT TIME ZONE` dan diisi Fluent Bit dalam UTC, sehingga pembanding `now()` dikonversi dulu ke UTC agar rentang 10 menit tidak bergeser karena zona waktu. `date_trunc('minute', ...)` mengelompokkan record per menit, lalu `count(*)` menghitung jumlah log di setiap kelompok.

---

## D. Skenario Logging pada Aplikasi PMB

Sesuai deskripsi tugas Bab 6, pipeline centralized logging diterapkan pada aplikasi laboratorium **Portal PMB** (paket `PMB_DevSecOps_Lab_Bab06_v1.0.0`). Seluruh akun dan data pada aplikasi ini bersifat sintetis. Narasi skenarionya: portal menerima keluhan bahwa sebagian pendaftaran macet, padahal semua container terlihat hidup. Tim operasi harus membuktikan sumber gangguan menggunakan event yang tersimpan pada centralized log, bukan berdasarkan asumsi dari status container.

### 1. Arsitektur Aplikasi

Aplikasi terdiri atas enam service yang didefinisikan pada `compose.yaml`:

| Service | Fungsi | Akses host |
|---|---|---|
| `registration-api` | UI web, sesi, CSRF, validasi formulir, dan penyimpanan pendaftaran | `127.0.0.1:8080` |
| `auth-service` | Autentikasi akun lab (PBKDF2-SHA256, 310.000 iterasi) | Internal |
| `verification-worker` | Memverifikasi pendaftaran secara asinkron; mensimulasikan retry dan timeout | Internal |
| `app-db` | PostgreSQL untuk data transaksi (tabel `registrations`) | Internal |
| `fluent-bit` | Collector, buffer filesystem, dan routing log | `127.0.0.1:24224`, `127.0.0.1:2020` |
| `log-db` | PostgreSQL untuk log (tabel `logs.fluentbit`, kolom JSONB) | Internal |

**Alur log:** ketiga service aplikasi menulis satu baris JSON per event ke stdout melalui fungsi `emit_event()` pada `app/common.py`. Fungsi `redact()` mengganti nilai field yang namanya mengandung kata `password`, `token`, `cookie`, `session`, `secret`, atau `authorization` menjadi `[REDACTED]`. Docker logging driver `fluentd` mengirim baris tersebut ke Fluent Bit dengan tag `pmb.<nama-container>`, lalu Fluent Bit menyimpannya ke `log-db`. Setiap request HTTP diberi `request_id` (header `X-Request-ID`) yang diteruskan ke `auth-service`, disimpan pada tabel `registrations`, dan dipakai kembali oleh worker sehingga event lintas service dapat dikorelasikan.

### 2. Persiapan Lingkungan

Praktikum dijalankan pada WSL 2 (Ubuntu) dengan Docker Engine 29.8.0 dan Docker Compose v5.5.1. Proyek disalin ke home WSL agar permission file berlaku dengan benar, kemudian dijalankan:

```bash
cp -r /mnt/e/devops/pmb-devsecops-lab ~/ && cd ~/pmb-devsecops-lab
./scripts/setup.sh     # membuat .env dengan credential acak
./scripts/validate.sh  # validasi sintaks script, YAML, dan unit test redaction
docker compose up -d --build
docker compose ps
```

Pada percobaan pertama, halaman `127.0.0.1:8080` justru menampilkan aplikasi lab lain ("Docker Compose Lab") karena container `lab-web` dari project `compose-app` masih memakai port 8080. Project lama tersebut dihentikan dengan `docker compose -p compose-app down`.

![Gambar 1](images/bab-6/17-pmb-port-8080.png)

*Gambar 1. Port 8080 masih dipakai container `lab-web` dari project lain*

Setelah itu port `registration-api` dan `fluent-bit` tetap tidak terpublikasi ke host. Penyebabnya, kedua network pada `compose.yaml` (`app-net` dan `logging-net`) didefinisikan dengan `internal: true`, sedangkan Docker tidak mempublikasikan port untuk container yang hanya terhubung ke network internal. Akibatnya portal tidak dapat dibuka dan logging driver tidak dapat mengirim log ke `127.0.0.1:24224`. Masalah ini diatasi tanpa mengubah `compose.yaml` dengan menambahkan file `compose.override.yaml`:

![Gambar 2](images/bab-6/18-pmb-ports-kosong.png)

*Gambar 2. Kolom PORTS `registration-api` dan `fluent-bit` belum terpasang ke host*

```yaml
services:
  registration-api:
    networks: [app-net, edge-net]
  fluent-bit:
    networks: [logging-net, edge-net]
networks:
  edge-net: {}
```

```text
$ docker compose up -d --force-recreate
$ docker compose ps --format 'table {{.Service}}\t{{.Ports}}'
SERVICE            PORTS
fluent-bit         127.0.0.1:2020->2020/tcp, 127.0.0.1:24224->24224/tcp
registration-api   127.0.0.1:8080->8080/tcp, 8081/tcp
```

![Gambar 3](images/bab-6/19-pmb-login.png)

*Gambar 3. Halaman login Portal PMB berhasil diakses*

> **Analisis Gambar 3.** Setelah `compose.override.yaml` diterapkan, browser pada `127.0.0.1:8080` menampilkan halaman login Portal PMB, bukan lagi aplikasi lab lain seperti pada Gambar 1. Ini membuktikan dua hal sekaligus: port 8080 sudah tidak bentrok, dan `registration-api` sudah terpublikasi ke host melalui network `edge-net`. Port tetap terikat ke `127.0.0.1`, sehingga portal hanya dapat diakses dari laptop sendiri.

Pemeriksaan awal menunjukkan log ketiga service sudah tersimpan di `log-db`:

```text
               tag                 | count
-----------------------------------+-------
 pmb.pmb-lab-verification-worker-1 |     1
 pmb.pmb-lab-registration-api-1    |    74
 pmb.pmb-lab-auth-service-1        |    37
```

### 3. Tahap A — Baseline (Alur Normal)

Mode insiden `none` digunakan untuk merekam kondisi sehat sebagai pembanding. Script `demo-normal.sh` melakukan login, mengambil token CSRF, mengirim formulir, lalu menampilkan status transaksi:

```text
$ ./scripts/demo-normal.sh
[PASS] Portal PMB siap
[INFO] Request ID: REQ-93eaaaffc6e14cd9b7343a9f90c38490
              public_id               |  status  | attempt | failure_code
--------------------------------------+----------+---------+--------------
 9c1beaef-5e48-487a-9890-f7f1d011a5ae | VERIFIED |       1 |
[PASS] Demo normal selesai. Status yang diharapkan: VERIFIED.
```

Urutan event baseline: `registration_submitted` (registration-api), `verification_started`, kemudian `verification_completed` (verification-worker) dengan selang sekitar 1–2 detik.

![Gambar 4](images/bab-6/20-pmb-status.png)

*Gambar 4. Halaman Status menampilkan transaksi SUBMITTED dan VERIFIED*

> **Analisis Gambar 4.** Halaman Status (mode insiden `none`) menampilkan dua pendaftaran. Pendaftaran `9c1beaef` dengan Request ID `REQ-93eaaaff...` sudah **VERIFIED** dengan 1 percobaan; ini transaksi baseline dari `demo-normal.sh`. Pendaftaran `01622787` yang baru dikirim masih **SUBMITTED** dengan 0 percobaan, karena worker memverifikasi secara asinkron sehingga ada jeda sebelum status berubah (pada Tahap C pendaftaran ini terlihat sudah VERIFIED). Kolom Request ID di halaman ini sama dengan yang tercatat di centralized log, sehingga transaksi dari sisi pengguna dapat dicocokkan dengan event dari sisi sistem (`registration_submitted` → `verification_started` → `verification_completed`).

### 4. Tahap B — Failure Injection (Timeout Dependency)

Mode `timeout` diaktifkan dan pendaftaran baru dikirim melalui `demo-incident.sh`. Investigasi dilakukan hanya dengan database transaksi dan centralized log, tanpa membaca kode aplikasi.

```text
$ ./scripts/demo-incident.sh
[INFO] Request ID: REQ-e50791fcfa034b2d8789884e23bf3dab
              public_id               | status | attempt |  failure_code
--------------------------------------+--------+---------+----------------
 ae125130-0698-484a-b99b-6d26deac9bd6 | FAILED |       3 | VERIFY-TIMEOUT
```

Request ID tersebut kemudian dimasukkan ke `queries/incident-analysis.sql`:

```bash
RID=REQ-e50791fcfa034b2d8789884e23bf3dab
sed "s/REQ-GANTI-DENGAN-NILAI-AKTUAL/$RID/" queries/incident-analysis.sql \
  | docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" \
      -d "$LOG_DB_NAME" --file=/dev/stdin
```

Hasil query no. 3 (jumlah WARN/ERROR per service) menunjukkan sumber gangguan berada pada `verification-worker`:

```text
       service       | severity | total
---------------------+----------+-------
 verification-worker | WARN     |     3
 registration-api    | WARN     |     1
 verification-worker | ERROR    |     1
```

Hasil query no. 4 merekonstruksi kronologi transaksi insiden:

| Waktu (UTC) | Service | Event | Severity | Attempt | Kode |
|---|---|---|---|---|---|
| 06:43:58 | registration-api | `registration_submitted` | INFO | | |
| 06:43:58 | verification-worker | `verification_started` | INFO | | |
| 06:43:58 | verification-worker | `verification_retry` | WARN | 1 | |
| 06:43:59 | verification-worker | `verification_retry` | WARN | 2 | |
| 06:44:00 | verification-worker | `verification_retry` | WARN | 3 | |
| 06:44:01 | verification-worker | `dependency_timeout` | ERROR | 3 | `VERIFY-TIMEOUT` |

**Kesimpulan Tahap B:** `auth-service`, `registration-api`, dan `app-db` bekerja normal karena event dari ketiganya berstatus INFO dan transaksi berhasil tersimpan. Gangguan muncul ketika worker memanggil dependency `document-verifier`, yang gagal tiga kali hingga batas retry tercapai, sehingga status transaksi menjadi `FAILED` / `VERIFY-TIMEOUT`. Selama insiden seluruh container tetap Up (healthy), yang membuktikan bahwa status container tidak cukup untuk menilai kesehatan fungsi bisnis. Query no. 6 (pemeriksaan secret) menghasilkan 0 baris, artinya tidak ada password, cookie, atau token pada log.

### 5. Tahap C — Recovery

```text
$ ./scripts/set-incident.sh none
[PASS] Mode insiden: none
$ ./scripts/demo-normal.sh
[INFO] Request ID: REQ-71a56554598548afbc6cfb3aeb90dd57
 b9b569ee-09c8-4c7e-abce-206edd486898 | VERIFIED | 1 |

              public_id               |  status  | attempt |  failure_code
--------------------------------------+----------+---------+----------------
 9c1beaef-5e48-487a-9890-f7f1d011a5ae | VERIFIED |       1 |
 01622787-411a-4f00-9a9f-ad44f5f0934a | VERIFIED |       1 |
 ae125130-0698-484a-b99b-6d26deac9bd6 | FAILED   |       3 | VERIFY-TIMEOUT
 b9b569ee-09c8-4c7e-abce-206edd486898 | VERIFIED |       1 |
```

Transaksi baru kembali `VERIFIED`, sedangkan transaksi insiden tetap `FAILED`. Hal ini terjadi karena worker hanya mengambil pendaftaran berstatus `SUBMITTED` (`WHERE status = 'SUBMITTED' ... FOR UPDATE SKIP LOCKED`), sehingga transaksi yang sudah gagal tidak pernah diproses ulang. Untuk sistem nyata diperlukan retry terkontrol dengan *exponential backoff* dan *dead-letter queue* agar transaksi gagal dapat ditinjau lalu dijalankan ulang secara sengaja.

### 6. Tahap D — Resilience Logging

Pengujian ini membuktikan apakah log yang dibuat saat `log-db` mati tetap tersimpan setelah backend pulih.

```text
$ docker compose exec -T log-db psql ... -c "SELECT count(*) FROM logs.fluentbit;"
 count: 1022
$ docker compose stop log-db && ./scripts/demo-normal.sh
[INFO] Request ID: REQ-14ef81ac091e4ec8a7865ed79600b476 -> VERIFIED
$ docker compose logs --tail 30 fluent-bit
[error] [output:pgsql:pgsql.0] could not translate host name "log-db" to address
[ warn] [engine] failed to flush chunk '1-1793084636.231951931.flb', retry in 8 seconds
[error] [engine] chunk '1-1793084629.79405336.flb' cannot be retried
$ docker compose start log-db
 count: 1032
```

Jumlah record memang bertambah (1022 menjadi 1032), tetapi pesan `cannot be retried` menunjukkan Fluent Bit membuang chunk. Pemeriksaan berdasarkan request ID membuktikan event transaksi tersebut hilang:

```text
$ ... WHERE data->>'log' LIKE '%REQ-14ef81ac091e4ec8a7865ed79600b476%'
 event | time
-------+------
(0 rows)
```

Penyebabnya, output `pgsql` pada `fluent-bit.conf` tidak mengatur `Retry_Limit` sehingga memakai nilai bawaan, yaitu satu kali retry. Konfigurasi kemudian diperbaiki dan pengujian diulang:

```bash
sed -i '/storage.total_limit_size 256M/a\    Retry_Limit           no_limits' \
  fluent-bit/fluent-bit.conf && docker compose restart fluent-bit
```

```text
$ ... WHERE data->>'log' LIKE '%REQ-4f3c7e8f0e2b4b81abbba8cdc965828d%' GROUP BY 1
         event          | count
------------------------+-------
 http_request           |     1
 registration_submitted |     1
 verification_completed |     1
```

Setelah perbaikan, tiga event berhasil terkirim tanpa duplikasi, namun `verification_started` tetap tidak ada. Penelusuran dua sisi menunjukkan bahwa event tersebut ditulis oleh worker, tetapi tidak pernah diterima Fluent Bit:

```text
$ docker compose logs verification-worker | grep 4f3c7e8f
{"timestamp":"2026-10-27T07:15:11.094Z","service":"verification-worker",
 "event":"verification_started","request_id":"REQ-4f3c7e8f..."}
$ docker compose logs fluent-bit | grep verification_started | grep 4f3c7e8f
(kosong)
```

Dugaan kuat penyebabnya adalah koneksi logging driver worker ke Fluent Bit yang terputus saat Fluent Bit di-restart. Worker hanya menulis log ketika ada pekerjaan, sehingga event pertamanya setelah restart terkirim melalui koneksi lama yang sudah mati; dengan `fluentd-async: true`, kegagalan ini tidak dilaporkan. `registration-api` tidak terdampak karena healthcheck menghasilkan log setiap ±5 detik sehingga koneksinya segera tersambung ulang.

| Uji | Request ID | Event di log-db | Penyebab |
|---|---|---|---|
| Konfigurasi awal | `REQ-14ef81...` | 0 dari 4 | Chunk dibuang karena `Retry_Limit` bawaan = 1 |
| `Retry_Limit no_limits` | `REQ-4f3c7e...` | 3 dari 4, tanpa duplikasi | `verification_started` hilang di Docker logging driver (async) setelah koneksi terputus |

### 7. Verifikasi dan Evidence

```text
$ ./scripts/verify.sh
[PASS] Fluent Bit siap
[PASS] Portal PMB siap
[INFO] Pendaftaran: 5
[INFO] Record log: 1037
[PASS] Service sehat, transaksi tersedia, log tersimpan, dan pemeriksaan secret bersih.
$ ./scripts/collect-evidence.sh
[PASS] Evidence dibuat di direktori reports/. File .env tidak disertakan.
```

Evidence pada direktori `reports/` berisi status container, metrik Fluent Bit, status transaksi tanpa nama dan email, hasil query investigasi, dan checksum konfigurasi. Evidence dibuat sebelum perubahan `Retry_Limit`, dan file `compose.override.yaml` tidak termasuk dalam checksum sehingga dicatat terpisah pada laporan ini.

---

## E. Hasil Verifikasi Skenario PMB

| Pemeriksaan | Kriteria PASS | Hasil | Bukti |
|---|---|---|---|
| Autentikasi | Login berhasil; tidak ada password atau cookie di log | PASS | `login_success` tercatat; query secret 0 baris |
| Pendaftaran | Record SUBMITTED terbentuk dengan request ID | PASS | Request ID tersimpan di `registrations` |
| Worker normal | Status menjadi VERIFIED | PASS | `REQ-93eaaa...`, `REQ-71a565...` |
| Mode timeout | Tiga retry dan VERIFY-TIMEOUT terlihat | PASS | Kronologi `REQ-e50791...` |
| Centralized log | Ketiga service muncul di `logs.fluentbit` | PASS | Tag registration-api, auth-service, worker |
| Recovery | Transaksi baru berhasil setelah mode none | PASS | `b9b569ee...` VERIFIED |
| Confidentiality | Query pemeriksaan secret nol temuan | PASS | Query no. 6: 0 baris |
| Resilience log | Backlog terkirim setelah log-db pulih | FAIL lalu sebagian | 0/4 event (awal), 3/4 event (setelah perbaikan) |

---

## F. Permasalahan dan Solusi

### 1. Port aplikasi dan Fluent Bit tidak terpublikasi ke host

- **Permasalahan:** network `app-net` dan `logging-net` bersifat `internal: true`. Docker tidak mempublikasikan port untuk container yang hanya terhubung ke network internal, sehingga portal tidak bisa dibuka dan log tidak terkirim ke `127.0.0.1:24224`.
- **Solusi:** menambahkan `compose.override.yaml` yang menghubungkan `registration-api` dan `fluent-bit` ke network non-internal `edge-net`. Konsekuensinya kedua service memperoleh akses keluar (*egress*), sehingga isolasinya sedikit lebih longgar daripada desain awal.

### 2. Port 8080 dipakai aplikasi lain

- **Permasalahan:** container `lab-web` dari praktikum sebelumnya (project `compose-app`) masih berjalan dan memakai `0.0.0.0:8080`, sehingga browser menampilkan aplikasi yang salah.
- **Solusi:** memeriksa pemakaian port dengan `docker ps`, lalu menghentikan project lama dengan `docker compose -p compose-app down` (tanpa `--volumes` agar datanya tidak terhapus).

### 3. `apt update` macet di WSL

- **Permasalahan:** koneksi ke `archive.ubuntu.com` tidak berjalan, kemungkinan karena apt mencoba IPv6 yang tidak tersedia di WSL.
- **Solusi:** memaksa apt menggunakan IPv4 dengan opsi `-o Acquire::ForceIPv4=true`, atau mengganti mirror ke `id.archive.ubuntu.com`.

### 4. Log hilang saat log-db tidak tersedia

- **Permasalahan:** output `pgsql` tidak mengatur `Retry_Limit`, sehingga chunk dibuang setelah satu kali retry gagal. Seluruh event transaksi `REQ-14ef81...` tidak tercatat walaupun transaksinya VERIFIED.
- **Solusi:** menambahkan `Retry_Limit no_limits` pada output `pgsql`. Setelah perbaikan, 3 dari 4 event yang dibuat selama log-db mati berhasil terkirim tanpa duplikasi; event yang tersisa hilang di lapisan Docker logging driver (lihat poin 5).

### 5. Event hilang di Docker logging driver

- **Permasalahan:** dengan `fluentd-async: true`, event `verification_started` hilang tanpa pesan error setelah koneksi ke Fluent Bit terputus. Masalah ini tidak dapat diperbaiki dari konfigurasi Fluent Bit.
- **Solusi:** untuk lingkungan produksi, log dibaca dari file JSON milik Docker menggunakan input `tail` atau agen per host, dan setiap event diberi ID unik agar kehilangan maupun duplikasi dapat dideteksi.

### 6. Urutan event dalam detik yang sama tidak akurat

- **Permasalahan:** kolom `time` pada `logs.fluentbit` hanya berpresisi detik, sehingga event `registration_submitted`, `verification_started`, dan `verification_retry` yang terjadi pada detik 06:43:58 urutannya tercampur.
- **Solusi:** mengurutkan berdasarkan timestamp aplikasi yang berpresisi milidetik, yaitu `ORDER BY (data->>'log')::jsonb->>'timestamp'`.

---

## G. Analisis Celah Keamanan

Berdasarkan pembacaan kode dan hasil pengujian, ditemukan beberapa kelemahan yang perlu ditangani sebelum arsitektur serupa dipakai pada lingkungan produksi:

| Celah | Penjelasan | Rekomendasi |
|---|---|---|
| Collector tanpa autentikasi | Port 24224 menerima log dari proses apa pun tanpa `shared_key`/TLS, sehingga log palsu dengan tag `pmb.*` dapat disisipkan (*log poisoning*). | Aktifkan `shared_key` dan TLS pada input forward. |
| `request_id` dapat dipalsukan | `normalize_request_id()` hanya memvalidasi format. Client dapat mengirim `X-Request-ID` milik transaksi lain sehingga kronologi tercampur. | Bangkitkan ID di server atau tandatangani ID dari gateway tepercaya. |
| Redaction berbasis nama field | `redact()` hanya memeriksa nama key; secret pada field bernama lain tetap bocor. | Tambahkan pemindaian pola nilai (regex token/secret). |
| Access log gunicorn tidak di-redact | Baris teks access log ikut masuk log-db, termasuk query string, dan tidak terbaca oleh query yang hanya memproses JSON. | Matikan access log atau ubah ke format JSON yang ter-redact. |
| Brute force tidak terdeteksi | Tidak ada rate limiting; `login_failed` mencatat IP container `registration-api`, bukan IP client. | Rate limiting, lockout, dan meneruskan IP client asli. |
| Fingerprint username lemah | SHA-256 tanpa salt dipotong 12 karakter dapat ditebak dengan kamus username. | Gunakan HMAC dengan kunci rahasia. |
| Logout tidak mencabut sesi | Sesi Flask disimpan di cookie bertanda tangan; cookie lama tetap berlaku setelah logout. | Sesi sisi server atau masa berlaku sesi. |
| Integritas log | Admin log-db dapat mengubah/menghapus log; `fluentbit_writer` memiliki hak CREATE dan SELECT melebihi kebutuhan. | Hak INSERT saja, hash chain, atau penyimpanan WORM. |
| Transaksi macet di PROCESSING | Jika worker crash setelah klaim, tidak ada *visibility timeout* untuk mengembalikan transaksi ke antrean. | Timeout klaim dan dead-letter queue. |
| Credential dan transport | Credential lewat environment (terlihat di `docker inspect`), HTTP tanpa TLS, `SESSION_COOKIE_SECURE=False`, image tanpa digest. | Docker secrets, TLS, secure cookie, pin digest image. |

---

## H. Jawaban Pertanyaan Analitis Skenario PMB

### 1. Mengapa status container Up tidak membuktikan fungsi bisnis sehat?

Healthcheck hanya memeriksa apakah proses merespons `/healthz` dan database dapat dihubungi. Pada Tahap B seluruh container berstatus Up (healthy), tetapi transaksi gagal dengan `VERIFY-TIMEOUT` karena dependency yang dipanggil worker bermasalah. Kesehatan bisnis harus dibuktikan dari hasil transaksi dan event log.

### 2. Apa perbedaan event time, waktu penerimaan collector, dan waktu penyimpanan database?

*Event time* adalah saat aplikasi menulis event (field `timestamp`, presisi milidetik). Waktu penerimaan adalah saat Fluent Bit menerima record dan menjadi kolom `time` (presisi detik). Waktu penyimpanan adalah saat record berhasil di-INSERT ke log-db, yang dapat tertunda lama ketika log-db mati dan chunk menunggu retry. Kronologi insiden harus disusun dari event time.

### 3. Mengapa nama dan email tidak dimasukkan ke structured log?

Log disalin ke banyak tempat, disimpan lebih lama, dan dapat dibaca lebih banyak pihak daripada database transaksi. Data pribadi cukup disimpan di `app-db`, sedangkan log memakai referensi seperti `user_ref` dan `registration_id` untuk korelasi, sesuai prinsip *data minimization*.

### 4. Apa risiko penggunaan `request_id` dari client tanpa validasi?

Penyerang dapat menyisipkan ID milik transaksi lain sehingga investigasi tercampur, membuat ID sangat panjang atau berisi karakter khusus untuk *log injection*, atau memakai ID yang sama berulang untuk menyamarkan aktivitas. Aplikasi ini sudah memvalidasi format, tetapi belum memvalidasi asal ID.

### 5. Apa yang terjadi bila buffer Fluent Bit mencapai batas 256 MB?

Ketika `storage.total_limit_size` tercapai, Fluent Bit membuang chunk paling lama agar chunk baru dapat masuk. Dengan `Retry_Limit no_limits` pun risiko kehilangan tetap ada, hanya berpindah ke kondisi buffer penuh. Karena itu pemakaian buffer dan metrik dropped records perlu dipantau dan diberi alert.

### 6. Bagaimana mendeteksi duplikasi record setelah retry?

Kelompokkan berdasarkan kombinasi `request_id`, `event`, dan timestamp aplikasi, lalu cari yang `count(*) > 1`. Pada Tahap D hasilnya masing-masing 1, jadi tidak ada duplikasi. Solusi yang lebih kuat adalah menambahkan `event_id` unik per event dan constraint UNIQUE di log-db.

### 7. Kapan PostgreSQL tidak lagi sesuai sebagai backend log utama?

Saat volume log mencapai ribuan event per detik, retensi panjang membuat tabel dan indeks GIN sangat besar, serta kebutuhan pencarian teks penuh dan retensi otomatis berbasis waktu meningkat. Pada kondisi itu backend khusus seperti Grafana Loki, OpenSearch, atau ClickHouse lebih tepat.

### 8. Kontrol apa yang harus ditambahkan sebelum dipakai di produksi?

TLS dan `shared_key` pada collector, `Retry_Limit` dan alert buffer, pengumpulan log dari file (input `tail`) alih-alih koneksi langsung per container, `event_id` unik, hak INSERT saja untuk writer, retensi otomatis, Docker secrets, rate limiting login, serta monitoring metrik pipeline dengan Prometheus.

---

## I. Perbedaan Prometheus dan Fluent Bit

Prometheus dan Fluent Bit sama-sama alat observability, tetapi menangani jenis data yang berbeda. Fluent Bit adalah collector dan router log: mengumpulkan event dari banyak sumber, memprosesnya, lalu mengirimkannya ke backend. Prometheus adalah sistem monitoring berbasis metrik: mengambil angka-angka deret waktu (*time series*) secara berkala, menyimpannya di database internal, dan menyediakan query serta alerting.

| Aspek | Fluent Bit | Prometheus |
|---|---|---|
| Jenis data utama | Log (event teks atau JSON); versi baru juga mendukung metrik dan trace | Metrik numerik deret waktu (counter, gauge, histogram) |
| Model pengumpulan | Push/forward: sumber mengirim ke Fluent Bit, lalu diteruskan ke output | Pull: Prometheus melakukan scrape ke endpoint HTTP `/metrics` |
| Peran | Collector, parser, filter, buffer, dan router | Pengumpul, penyimpanan (TSDB), query, dan evaluasi alert |
| Penyimpanan | Tidak menyimpan jangka panjang, hanya buffer sementara; butuh backend (PostgreSQL, Loki, Elasticsearch) | Menyimpan sendiri di TSDB lokal (retensi bawaan 15 hari) |
| Bahasa query | Tidak ada; query dilakukan di backend (pada lab ini SQL/JSONB) | PromQL, misalnya `rate()`, `sum by()`, `histogram_quantile()` |
| Alerting | Tidak ada bawaan | Alerting rules + Alertmanager |
| Pertanyaan yang dijawab | Apa yang terjadi secara rinci pada transaksi tertentu? (contoh: kronologi `REQ-e50791...`) | Seberapa sering, seberapa cepat, berapa banyak? (contoh: laju error per menit) |
| Kardinalitas | Cocok untuk data unik per event seperti `request_id` | Tidak cocok untuk label berkardinalitas tinggi seperti `request_id` |
| Ukuran data | Besar, karena setiap event disimpan utuh | Kecil, karena hanya angka per interval |

Keduanya saling melengkapi. Prometheus biasanya memberi tanda bahwa ada yang salah, misalnya laju error naik, lalu log dari Fluent Bit dipakai untuk menjelaskan penyebabnya pada request tertentu. Pada lab ini keduanya dapat langsung digabungkan karena Fluent Bit menyediakan endpoint metrik format Prometheus pada port 2020:

```yaml
# prometheus.yml
scrape_configs:
  - job_name: fluent-bit
    metrics_path: /api/v1/metrics/prometheus
    static_configs:
      - targets: ["fluent-bit:2020"]
```

```yaml
# alert-rules.yml
groups:
  - name: logging-pipeline
    rules:
      - alert: FluentBitLogLoss
        expr: |
          increase(fluentbit_output_retries_failed_total[5m]) > 0
          or increase(fluentbit_output_dropped_records_total[5m]) > 0
        labels: { severity: critical }
        annotations:
          summary: "Fluent Bit gagal mengirim atau membuang record log"
```

Metrik `retries_failed` bertambah ketika batas retry habis, yaitu kondisi `chunk cannot be retried` pada Tahap D, sedangkan `dropped_records` mencatat record yang dibuang. Dengan alert tersebut, kehilangan log yang ditemukan pada Tahap D akan langsung terdeteksi melalui metrik, alih-alih baru diketahui saat investigasi insiden. Ini menunjukkan bahwa pipeline logging sendiri juga perlu dimonitor.

---

## J. Kesimpulan

- Centralized logging dengan Fluent Bit dan PostgreSQL berhasil mengumpulkan log ketiga service aplikasi PMB, dan `request_id` terbukti efektif untuk merekonstruksi kronologi satu transaksi lintas service.
- Skenario timeout membuktikan bahwa status container healthy tidak menjamin fungsi bisnis berjalan; sumber gangguan (dependency pada `verification-worker`) hanya dapat dibuktikan melalui event log.
- Structured logging dengan redaction mencegah kebocoran secret; pemeriksaan secret menghasilkan nol temuan.
- Pipeline belum menjamin pengiriman log: konfigurasi awal membuang seluruh event saat log-db mati, dan setelah `Retry_Limit` diperbaiki masih ada event yang hilang di lapisan Docker logging driver. Hasil ini bukan *exactly-once* maupun *at-least-once delivery*, sehingga pipeline logging perlu dimonitor, salah satunya dengan Prometheus.
