<div align="center">

# Laporan Skenario PMB
## Workshop DevOps — Investigasi Insiden dan Resilience Logging pada Portal PMB

<img src="images/logo-pens.png" alt="Logo PENS" width="160">

**Disusun oleh**

| Nama | NRP |
|---|---|
| Andi Muhammad Ammar Arsyad | 3124600036 |

**Dosen Pengampu:** Dr. Ferry Astika Saputra, S.T., M.Sc.

</div>

---

## Daftar Isi

- [A. Latar Belakang dan Narasi](#a-latar-belakang-dan-narasi)
- [B. Lingkungan dan Arsitektur](#b-lingkungan-dan-arsitektur)
- [C. Integritas Paket dan Status Service](#c-integritas-paket-dan-status-service)
- [D. Tahap A — Baseline](#d-tahap-a--baseline)
- [E. Tahap B — Failure Injection](#e-tahap-b--failure-injection)
- [F. Tahap C — Recovery](#f-tahap-c--recovery)
- [G. Tahap D — Resilience Logging](#g-tahap-d--resilience-logging)
- [H. Evidence dan Unit Test](#h-evidence-dan-unit-test)
- [I. Hasil Verifikasi](#i-hasil-verifikasi)
- [J. Jawaban Pertanyaan Analitis](#j-jawaban-pertanyaan-analitis)
- [K. Keterbatasan Pengujian](#k-keterbatasan-pengujian)
- [L. Kesimpulan](#l-kesimpulan)

---

## A. Latar Belakang dan Narasi

Laporan ini mendokumentasikan pelaksanaan skenario **Portal PMB** (paket `PMB_DevSecOps_Lab_Bab06_v1.0.0`) secara mandiri di laptop sendiri, sebagai lanjutan praktikum centralized logging Bab 6. Seluruh akun dan data pada aplikasi ini bersifat sintetis.

Narasinya: Portal PMB menerima keluhan bahwa sebagian pendaftaran tidak selesai diproses, padahal seluruh container terlihat hidup. Sebagai tim operasi dan keamanan, tugas saya adalah membuktikan service mana yang menjadi sumber gangguan, yaitu autentikasi, API, database transaksi, atau worker. Bukti yang dipakai adalah **event pada centralized log** dan **database transaksi**, bukan asumsi dari status container atau membaca kode aplikasi.

Dibanding percobaan kelompok pada laporan Bab 6, percobaan mandiri ini sudah menerapkan perbaikan `Retry_Limit no_limits` pada Fluent Bit sejak awal, sehingga Tahap D dapat menguji apakah perbaikan tersebut benar-benar mencegah kehilangan log.

---

## B. Lingkungan dan Arsitektur

Praktikum dijalankan di WSL 2 pada host `LAPTOP-A5VB9OU5`, direktori `~/pmb-devsecops-lab`, pada 20 November 2026 (waktu log dalam UTC).

| Service | Image | Fungsi | Port ke host |
|---|---|---|---|
| `registration-api` | `pmb-lab-registration-api` | UI web, sesi, CSRF, formulir pendaftaran | `127.0.0.1:8080` |
| `auth-service` | `pmb-lab-auth-service` | Autentikasi akun lab | Internal |
| `verification-worker` | `pmb-lab-verification-worker` | Verifikasi asinkron, simulasi retry dan timeout | Internal |
| `app-db` | `postgres:16-alpine` | Database transaksi (`registrations`) | Internal |
| `fluent-bit` | `fluent/fluent-bit:4.2.8` | Collector, buffer filesystem, routing log | `127.0.0.1:24224`, `127.0.0.1:2020` |
| `log-db` | `postgres:16-alpine` | Database log (`logs.fluentbit`, JSONB) | Internal |

```mermaid
flowchart LR
    U["Browser / script demo"] --> R["registration-api"]
    R --> A["auth-service"]
    R --> D["app-db"]
    W["verification-worker"] --> D
    R -. "stdout JSON" .-> F["Fluent Bit"]
    A -. "stdout JSON" .-> F
    W -. "stdout JSON" .-> F
    F -->|"pgsql output + buffer filesystem"| L["log-db"]
```

Setiap service menulis satu baris JSON per event ke stdout. Docker logging driver `fluentd` meneruskannya ke Fluent Bit dengan tag `pmb.<nama-container>`, lalu Fluent Bit menyimpannya ke `log-db`. Header `X-Request-ID` diteruskan antarservice dan ikut disimpan di tabel `registrations`, sehingga satu transaksi dapat ditelusuri dari sisi pengguna sampai ke worker.

Konfigurasi Fluent Bit yang relevan untuk ketahanan log:

```ini
[SERVICE]
    storage.path              /var/log/flb-storage
    storage.sync              normal
    storage.checksum          on

[INPUT]
    Name          forward
    storage.type  filesystem

[OUTPUT]
    Name                     pgsql
    Match                    pmb.*
    Host                     log-db
    storage.total_limit_size 256M
    Retry_Limit              no_limits
```

---

## C. Integritas Paket dan Status Service

![MANIFEST dan compose ps](images/pmb/01-manifest-dan-compose-ps.png)

> **Analisis.** `sha256sum -c MANIFEST.sha256 | grep -v ': OK'` hanya menampilkan file yang **tidak** cocok dengan checksum paket asli. Hasilnya satu file, yaitu `fluent-bit/fluent-bit.conf`, karena file tersebut sengaja diubah dengan menambahkan `Retry_Limit no_limits`. Seluruh file lain identik dengan paket `v1.0.0`, sehingga perubahan pada lab ini dapat ditelusuri dan dibatasi ke satu baris konfigurasi.
>
> `docker compose ps -a` menunjukkan keenam container berstatus **Up 7 hours**. Lima di antaranya berstatus **healthy**; `fluent-bit` dan `verification-worker` tidak memiliki healthcheck sehingga hanya tampil `Up`. Container dibuat 3 minggu sebelumnya dan dijalankan kembali tanpa build ulang. Port yang terbuka ke host hanya `registration-api` (8080) dan `fluent-bit` (2020, 24224), semuanya terikat ke `127.0.0.1`; database tetap internal.

---

## D. Tahap A — Baseline

![Retry_Limit, verify.sh, dan demo-normal](images/pmb/02-verify-dan-demo-normal.png)

> **Analisis.** `grep -n 'Retry_Limit'` memastikan baris 30 `fluent-bit.conf` sudah berisi `Retry_Limit no_limits` sebelum pengujian dimulai. `./scripts/verify.sh` lalu mencetak `[PASS]` untuk Fluent Bit dan Portal PMB, mencatat **6 pendaftaran** dan **70.499 record log**, serta menyatakan pemeriksaan secret bersih.
>
> Pada mode insiden `none`, `demo-normal.sh` mengirim pendaftaran dengan Request ID `REQ-49509aa13e734209a4e96d80dfa5b9ef`. Hasilnya **VERIFIED** dengan 1 percobaan dan tanpa `failure_code`. Transaksi ini menjadi baseline perilaku sehat.

Kronologi baseline dari `queries/incident-analysis.sql` (query no. 4):

```text
        time         |       service       |       event_name       | severity | attempt
---------------------+---------------------+------------------------+----------+---------
 2026-11-20 17:25:11 | registration-api    | registration_submitted | INFO     |
 2026-11-20 17:25:11 | registration-api    | http_request           | INFO     |
 2026-11-20 17:25:12 | verification-worker | verification_started   | INFO     |
 2026-11-20 17:25:13 | verification-worker | verification_completed | INFO     | 1
```

**Baseline:** empat event, seluruhnya `INFO`, dengan waktu penyelesaian sekitar **2 detik** dari `registration_submitted` sampai `verification_completed`.

---

## E. Tahap B — Failure Injection

![demo-incident dan set-incident none](images/pmb/03-demo-incident-dan-recover.png)

> **Analisis.** `demo-incident.sh` mengaktifkan mode `timeout` secara internal (memanggil `set-incident.sh timeout`), mengirim pendaftaran baru, menunggu 8 detik, lalu membaca status dari `app-db`. Transaksi `REQ-96c50cee17cd48419a7e1a11e971b8af` berakhir **FAILED** dengan **3 percobaan** dan kode **`VERIFY-TIMEOUT`**. Sementara itu, seluruh container tetap `Up`. Mode kemudian dikembalikan ke `none` dengan `set-incident.sh none` (`UPDATE 1`, tercatat pukul 17:25:39 UTC).

Investigasi dilakukan hanya dengan centralized log melalui `queries/incident-analysis.sql`:

```bash
set -a && source .env && set +a
sed "s/REQ-GANTI-DENGAN-NILAI-AKTUAL/REQ-96c50cee17cd48419a7e1a11e971b8af/" queries/incident-analysis.sql \
  | docker compose exec -T log-db psql -U "$LOG_DB_ADMIN_USER" -d "$LOG_DB_NAME" --file=/dev/stdin
```

**Query no. 3 — jumlah WARN/ERROR per service:**

```text
       service       | severity | total
---------------------+----------+-------
 verification-worker | WARN     |     6
 verification-worker | ERROR    |     2
 registration-api    | WARN     |     1
```

Hampir seluruh `WARN` dan `ERROR` berasal dari `verification-worker`. Angka 6 WARN dan 2 ERROR mencakup dua kali percobaan insiden yang tersimpan di `log-db` (3 retry + 1 timeout per percobaan). Satu `WARN` pada `registration-api` berasal dari percobaan sebelumnya dan tidak terkait transaksi ini, karena kronologi di bawah tidak memuat event WARN dari API.

**Query no. 4 — kronologi transaksi insiden:**

```text
        time         |       service       |       event_name       | severity | attempt |   error_code
---------------------+---------------------+------------------------+----------+---------+----------------
 2026-11-20 17:25:27 | registration-api    | registration_submitted | INFO     |         |
 2026-11-20 17:25:27 | registration-api    | http_request           | INFO     |         |
 2026-11-20 17:25:27 | verification-worker | verification_started   | INFO     |         |
 2026-11-20 17:25:27 | verification-worker | verification_retry     | WARN     | 1       |
 2026-11-20 17:25:28 | verification-worker | verification_retry     | WARN     | 2       |
 2026-11-20 17:25:29 | verification-worker | verification_retry     | WARN     | 3       |
 2026-11-20 17:25:30 | verification-worker | dependency_timeout     | ERROR    | 3       | VERIFY-TIMEOUT
```

| Aspek | Baseline (`REQ-49509a...`) | Insiden (`REQ-96c50c...`) |
|---|---|---|
| Jumlah event | 4 | 7 |
| Service pertama yang WARN/ERROR | — | `verification-worker` (`verification_retry`) |
| Retry | 0 | 3 (interval ±1 detik) |
| Event akhir | `verification_completed` | `dependency_timeout` (ERROR) |
| Status transaksi | VERIFIED | FAILED / `VERIFY-TIMEOUT` |
| Durasi | ±2 detik | ±3 detik |

**Kesimpulan Tahap B:** `registration-api` dan `auth-service` bekerja normal: pendaftaran berhasil diterima, `login_success` tercatat, dan semua event dari keduanya `INFO`. `app-db` juga sehat karena transaksi tersimpan dan statusnya diperbarui. Gangguan dimulai di `verification-worker` saat memanggil dependency verifikasi dokumen: tiga kali retry gagal hingga batas tercapai, lalu worker mencatat `dependency_timeout` dan menandai transaksi `FAILED`.

Hasil query lain dari skrip yang sama:

- **Query no. 1:** distribusi event per tag: `registration-api` 47.118, `auth-service` 23.566, dan `verification-worker` 27. Jumlah besar pada API dan auth berasal dari healthcheck berkala, bukan transaksi pengguna.
- **Query no. 5:** volume log per menit stabil di 33–36 event, kecuali pukul **17:25** yang melonjak menjadi **71** event karena baseline, login, dan insiden terjadi di menit yang sama.
- **Query no. 6:** pemeriksaan pola secret (password, cookie, token) menghasilkan **0 baris**.
- **Query no. 7:** terdapat **48.740** record yang menjadi kandidat penghapusan berdasarkan kebijakan retensi.

---

## F. Tahap C — Recovery

![Transaksi baru VERIFIED setelah recovery](images/pmb/06-recovery-transaksi-baru-verified.png)

> **Analisis.** Setelah mode dikembalikan ke `none`, `demo-normal.sh` mengirim transaksi baru `REQ-cb0e2a8e581e41359b8b69410d22c973`, yang kembali **VERIFIED** dengan 1 percobaan. Ini membuktikan layanan pulih tanpa perlu me-restart container.

Transaksi insiden `REQ-96c50c...` **tetap `FAILED`**. Worker hanya mengambil pendaftaran berstatus `SUBMITTED`, sehingga transaksi yang sudah gagal tidak pernah diproses ulang secara otomatis. Perilaku ini mencegah retry tak terkendali, tetapi menyebabkan pendaftar terdampak tertahan sampai ada tindakan manual. Strategi yang diusulkan:

1. **Retry terkontrol** dengan *exponential backoff* dan jitter, misalnya jeda 1, 2, 4, lalu 8 detik dengan batas maksimum, agar dependency yang sedang lambat tidak dibanjiri request.
2. **Dead-letter queue (DLQ):** transaksi yang melewati batas retry dipindahkan ke antrean atau status khusus (misalnya `NEEDS_REVIEW`) beserta `failure_code` dan `request_id`.
3. **Reprocess yang disengaja:** operator meninjau DLQ dan memicu verifikasi ulang secara eksplisit setelah dependency pulih. Operasi ini dibuat idempoten agar transaksi yang sama tidak diverifikasi dua kali.

---

## G. Tahap D — Resilience Logging

Tujuan tahap ini adalah membuktikan bahwa event yang terjadi saat `log-db` mati tetap tersimpan setelah backend pulih.

### 1. Menghentikan `log-db` dan membuat transaksi

![Count awal, stop log-db, transaksi baru](images/pmb/07-buffering-count-awal-stop-logdb.png)

> **Analisis.** Jumlah record awal di `logs.fluentbit` adalah **70.777**. Setelah `docker compose stop log-db`, `demo-normal.sh` tetap berhasil dan transaksi `REQ-9d1483568d2f4e829b770a3e55dc86ec` menjadi **VERIFIED**. Artinya, kegagalan backend log tidak mengganggu fungsi bisnis, karena aplikasi hanya menulis ke stdout dan tidak bergantung langsung pada `log-db`.

### 2. Mengamati retry Fluent Bit

![Log Fluent Bit saat log-db mati](images/pmb/08-buffering-fluentbit-retry.png)

> **Analisis.** Log Fluent Bit memperlihatkan dua jenis pesan yang berulang:
> - `[error] [output:pgsql:pgsql.0] could not translate host name "log-db" to address`: container `log-db` berhenti sehingga namanya tidak lagi terdaftar di DNS internal Docker.
> - `[warn] [engine] failed to flush chunk '...flb', retry in 7/9/13 seconds`: chunk yang gagal dikirim **tidak dibuang**, tetapi dijadwalkan ulang dengan jeda yang bervariasi (*backoff* dengan jitter).
>
> Berbeda dengan percobaan sebelumnya pada laporan Bab 6, tidak ada pesan `chunk ... cannot be retried`. Ini membuktikan `Retry_Limit no_limits` bekerja: chunk tetap disimpan di buffer filesystem (`storage.type filesystem`) sampai berhasil dikirim. Log yang sama juga memuat event `verification_completed` untuk `REQ-9d1483...` melalui output `stdout`, sehingga event tersebut terbukti sudah diterima Fluent Bit walaupun belum tersimpan di database.

### 3. Menjalankan kembali `log-db`

![Start log-db dan count akhir](images/pmb/09-buffering-start-logdb-count-akhir.png)

> **Analisis.** Setelah `docker compose start log-db` dan jeda `sleep 20` agar Fluent Bit sempat menjalankan retry berikutnya, jumlah record menjadi **70.852**, bertambah **75 record**. Tambahan ini berisi backlog selama `log-db` mati (termasuk log healthcheck berkala dari `registration-api` dan `auth-service`) serta event transaksi uji.

### 4. Membuktikan backlog transaksi terkirim

![Event transaksi uji di log-db](images/pmb/10-buffering-backlog-terkirim.png)

> **Analisis.** Query berdasarkan Request ID `REQ-9d1483...` mengembalikan **4 event lengkap**: `verification_started`, `registration_submitted`, `http_request`, dan `verification_completed`. Jumlah dan jenisnya sama dengan baseline Tahap A, dan setiap event muncul tepat satu kali sehingga tidak terlihat duplikasi.
>
> Urutan `verification_started` yang tampil sebelum `registration_submitted` bukan berarti worker berjalan lebih dulu. Kolom `time` hanya beresolusi detik dan ketiga event terjadi pada detik yang sama (17:31:55), sehingga `ORDER BY time` tidak dapat menentukan urutan sebenarnya. Urutan yang akurat perlu diambil dari field `timestamp` milik aplikasi yang beresolusi milidetik.

| Uji | Konfigurasi | Event transaksi di `log-db` | Pesan Fluent Bit |
|---|---|---|---|
| Percobaan kelompok (laporan Bab 6) | `Retry_Limit` bawaan | 0 dari 4 | `chunk ... cannot be retried` |
| Percobaan mandiri (laporan ini) | `Retry_Limit no_limits` | **4 dari 4**, tanpa duplikasi | Hanya `retry in N seconds` |

### 5. Mengapa hasil ini belum membuktikan *exactly-once delivery*

Hasil 4 dari 4 event hanya membuktikan bahwa pada percobaan ini tidak ada event yang hilang atau ganda. Hal tersebut belum menjamin *exactly-once*, karena:

1. **Fluent Bit bersifat *at-least-once*.** Bila insert ke PostgreSQL sebenarnya berhasil tetapi koneksi terputus sebelum konfirmasi diterima, chunk yang sama akan dikirim ulang dan menghasilkan duplikasi. Tabel `logs.fluentbit` tidak memiliki *unique constraint* pada identitas event untuk mencegahnya.
2. **Ada jalur yang tidak dilindungi buffer.** Docker logging driver berjalan dengan `fluentd-async: true`. Bila Fluent Bit sendiri mati atau koneksinya putus, event dapat hilang sebelum masuk buffer, seperti `verification_started` yang hilang pada percobaan kelompok.
3. **Buffer memiliki batas.** Bila `log-db` mati cukup lama hingga buffer mencapai `storage.total_limit_size 256M`, chunk terlama akan dibuang.
4. **Satu percobaan bukan bukti statistik.** Pengujian hanya dilakukan sekali dengan downtime singkat.

---

## H. Evidence dan Unit Test

![collect-evidence](images/pmb/11-collect-evidence-reports.png)

> **Analisis.** `make test` gagal karena paket `make` belum terpasang di WSL. Masalah ini tidak berkaitan dengan aplikasi, sehingga test dijalankan langsung dengan perintah yang sama di dalam container. `./scripts/collect-evidence.sh` membuat lima file di `reports/`:
>
> | File | Isi |
> |---|---|
> | `compose-ps.txt` | Status seluruh container |
> | `config-sha256.txt` | Checksum file konfigurasi |
> | `fluent-bit-metrics.json` | Metrik internal Fluent Bit (input, output, retry) |
> | `incident-analysis.txt` | Hasil query investigasi |
> | `registration-status.txt` | Status transaksi tanpa nama dan email |
>
> Pesan `File .env tidak disertakan` memastikan kredensial tidak ikut masuk ke paket evidence.

![Unit test](images/pmb/12-unit-test-ok.png)

> **Analisis.** `docker compose run --rm --no-deps registration-api python -m unittest discover -s tests -v` menjalankan unit test di container sementara tanpa menyalakan dependency. Ketiga test lulus (`Ran 3 tests ... OK`):
> - `test_invalid_request_id_is_replaced`: Request ID dari client dengan format tidak valid diganti dengan ID baru.
> - `test_sensitive_fields_are_redacted`: field sensitif seperti password dan token diganti `[REDACTED]` sebelum ditulis ke log.
> - `test_valid_request_id_is_preserved`: Request ID yang valid dipertahankan agar korelasi antarservice tetap utuh.

Evidence terpisah yang disimpan sebagai file teks:

- [`04-incident-analysis-baseline-normal.txt`](evidence/pmb/04-incident-analysis-baseline-normal.txt): hasil `incident-analysis.sql` untuk Request ID baseline.
- [`05-incident-analysis-kronologi-insiden.txt`](evidence/pmb/05-incident-analysis-kronologi-insiden.txt): hasil `incident-analysis.sql` untuk Request ID insiden.

---

## I. Hasil Verifikasi

| Pemeriksaan | Kriteria PASS | Hasil | Bukti |
|---|---|---|---|
| Integritas paket | Hanya file yang sengaja diubah yang berbeda dari MANIFEST | **PASS** | Hanya `fluent-bit.conf` FAILED |
| Kesehatan service | Semua service Up, yang punya healthcheck berstatus healthy | **PASS** | `docker compose ps -a` |
| Baseline | Status VERIFIED, 4 event INFO | **PASS** | `REQ-49509a...` |
| Failure injection | 3 retry dan `VERIFY-TIMEOUT` terlihat di log | **PASS** | Kronologi `REQ-96c50c...` |
| Identifikasi sumber | Service pertama yang WARN/ERROR ditemukan dari log | **PASS** | `verification-worker` |
| Recovery | Transaksi baru VERIFIED setelah mode `none` | **PASS** | `REQ-cb0e2a...` |
| Confidentiality | Pemeriksaan secret 0 temuan | **PASS** | Query no. 6: 0 baris; `verify.sh` |
| Resilience logging | Backlog terkirim setelah `log-db` pulih | **PASS** | 70.777 → 70.852; 4/4 event `REQ-9d1483...` |
| Duplikasi | Tidak ada event ganda untuk transaksi uji | **PASS** | Setiap event muncul satu kali |
| Unit test | Semua test lulus | **PASS** | 3 tests OK |
| Evidence | Paket evidence dibuat tanpa `.env` | **PASS** | `collect-evidence.sh` |

---

## J. Jawaban Pertanyaan Analitis

### 1. Mengapa status container `Up` tidak membuktikan fungsi bisnis sehat?

Selama Tahap B, keenam container tetap `Up` dan yang memiliki healthcheck tetap `healthy`, tetapi transaksi pendaftaran gagal dengan `VERIFY-TIMEOUT`. Status `Up` hanya berarti proses berjalan, dan healthcheck hanya memeriksa endpoint seperti `/healthz`. Keduanya tidak menguji alur bisnis end-to-end, termasuk dependency eksternal yang dipanggil worker. Kesehatan fungsi bisnis harus diukur dari hasil transaksi dan event, misalnya rasio `verification_completed` terhadap `dependency_timeout`.

### 2. Apa perbedaan event time, waktu penerimaan collector, dan waktu penyimpanan database?

- **Event time** adalah field `timestamp` yang ditulis aplikasi saat kejadian (resolusi milidetik, misalnya `2026-11-20T17:31:56.905Z`).
- **Waktu penerimaan collector** adalah field `date` yang ditambahkan Fluent Bit saat record diterima dari logging driver.
- **Waktu penyimpanan database** adalah saat record benar-benar di-insert ke `log-db`.

Pada Tahap D, event transaksi uji terjadi pukul 17:31:55–56 tetapi baru tersimpan di database setelah `log-db` dijalankan kembali. Bila analisis memakai waktu penyimpanan, kronologi insiden akan bergeser. Karena itu rekonstruksi kejadian harus berpatokan pada event time.

### 3. Mengapa nama dan email tidak dimasukkan ke structured log?

Nama dan email adalah data pribadi. Log biasanya disimpan lebih lama, direplikasi ke lebih banyak sistem, dan diakses lebih banyak orang daripada database transaksi, sehingga risiko kebocorannya lebih besar. Untuk investigasi, `request_id` dan `registration_id` sudah cukup untuk menghubungkan log dengan transaksi; data pribadi tetap berada di database dengan kontrol akses yang lebih ketat. Prinsip ini sejalan dengan minimisasi data, dan evidence `registration-status.txt` juga sengaja tidak memuat nama dan email.

### 4. Apa risiko penggunaan `request_id` dari client tanpa validasi?

Client dapat mengirim `request_id` palsu, misalnya menyamai milik transaksi lain sehingga korelasi log menjadi kacau, atau mengirim string sangat panjang berisi karakter kontrol atau newline untuk menyuntikkan baris log palsu (*log injection*). Nilai tersebut juga dapat dipakai untuk mencemari query investigasi. Unit test `test_invalid_request_id_is_replaced` membuktikan aplikasi sudah memvalidasi format dan mengganti nilai yang tidak valid dengan ID baru.

### 5. Apa yang terjadi bila buffer Fluent Bit mencapai batas 256 MB?

`storage.total_limit_size 256M` membatasi ukuran buffer filesystem untuk output `pgsql`. Bila batas tercapai karena `log-db` mati terlalu lama, Fluent Bit akan membuang **chunk terlama** agar chunk baru dapat ditampung. Akibatnya log pada awal gangguan hilang, padahal bagian itu sering paling penting untuk investigasi. Mitigasinya adalah memantau ukuran buffer dan jumlah retry melalui metrik Fluent Bit (port 2020), memberi alert sebelum batas tercapai, dan menentukan ukuran buffer dari laju log dan target waktu pemulihan.

### 6. Bagaimana mendeteksi duplikasi record setelah retry?

Kelompokkan record berdasarkan kombinasi yang seharusnya unik, misalnya `request_id`, `event`, `timestamp` aplikasi, dan `container_id`, lalu cari kelompok yang muncul lebih dari sekali:

```sql
SELECT data->>'log' AS raw, count(*)
FROM logs.fluentbit
WHERE time > now() - interval '1 hour'
GROUP BY data->>'log', data->>'container_id'
HAVING count(*) > 1;
```

Untuk transaksi uji Tahap D, setiap event muncul satu kali. Pencegahan yang lebih kuat adalah menambahkan `event_id` unik dari aplikasi dan *unique constraint* di tabel log, sehingga insert ulang dari retry ditolak database.

### 7. Kapan PostgreSQL tidak lagi sesuai sebagai backend log utama?

Pada lab ini `log-db` sudah berisi lebih dari 70.000 record hanya dari satu aplikasi kecil, dan sebagian besar berasal dari healthcheck. PostgreSQL mulai tidak sesuai ketika volume log mencapai jutaan record per hari, ketika dibutuhkan pencarian teks penuh yang cepat di banyak field, retensi panjang dengan kompresi, atau penulisan dari banyak sumber secara paralel. Pada kondisi tersebut, backend khusus log seperti Loki, Elasticsearch/OpenSearch, atau ClickHouse lebih tepat. PostgreSQL tetap cocok untuk skala kecil, data terstruktur, dan kebutuhan query SQL ad-hoc seperti pada lab ini.

### 8. Kontrol apa yang harus ditambahkan sebelum arsitektur serupa dipakai pada produksi?

1. **TLS dan autentikasi** pada jalur aplikasi → Fluent Bit → database log.
2. **Secret manager** untuk kredensial database, bukan file `.env`.
3. **Role terpisah dan least privilege**: Fluent Bit hanya boleh `INSERT`, analis hanya `SELECT`.
4. **Retensi dan penghapusan otomatis** sesuai kebijakan, misalnya untuk 48.740 record kandidat penghapusan.
5. **Integritas log** (append-only atau hash chain) agar log forensik tidak dapat diubah diam-diam.
6. **Monitoring pipeline log**: retry, ukuran buffer, dan record yang dibuang dengan alert di Prometheus.
7. **Deduplikasi** dengan `event_id` dan *unique constraint*.
8. **Retry terkontrol dan DLQ** pada worker agar transaksi gagal dapat dipulihkan.
9. **Pengurangan noise**: memisahkan atau menyampling log healthcheck agar tidak mendominasi storage.

---

## K. Keterbatasan Pengujian

- Pengujian resilience dilakukan **satu kali** dengan downtime `log-db` sekitar satu menit; batas buffer 256 MB tidak diuji.
- Skenario kegagalan **Fluent Bit itu sendiri** (bukan `log-db`) tidak diuji pada percobaan mandiri ini, padahal jalur logging driver async adalah titik lemah yang ditemukan pada percobaan kelompok.
- Tidak adanya duplikasi hanya diverifikasi untuk satu transaksi uji, bukan seluruh backlog 75 record.
- `make test` tidak dijalankan karena `make` belum terpasang; test dijalankan langsung dengan `python -m unittest` di dalam container.
- Kolom `time` di `logs.fluentbit` beresolusi detik sehingga urutan event dalam detik yang sama tidak dapat dipastikan dari kolom tersebut.

---

## L. Kesimpulan

Investigasi berbasis centralized log berhasil mengidentifikasi `verification-worker` sebagai sumber gangguan: tiga kali `verification_retry` diikuti `dependency_timeout` membuat transaksi `FAILED / VERIFY-TIMEOUT`, sementara seluruh container tetap `Up`. Recovery membuktikan transaksi baru kembali `VERIFIED`, tetapi transaksi lama tetap gagal sehingga diperlukan retry terkontrol dan dead-letter queue.

Pada Tahap D, perbaikan `Retry_Limit no_limits` terbukti efektif: Fluent Bit terus menjadwalkan ulang chunk saat `log-db` mati, dan setelah backend pulih, jumlah record naik dari 70.777 ke 70.852 dengan keempat event transaksi uji tersimpan tanpa duplikasi. Hasil ini memperbaiki temuan percobaan kelompok (0 dari 4 event), tetapi belum membuktikan *exactly-once delivery* karena jalur logging driver async dan batas buffer masih dapat menyebabkan kehilangan atau duplikasi log.
