<div align="center">

# Laporan Praktikum 7
## Workshop DevOps — Monitoring Resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana

<img src="images/logo-pens.png" alt="Logo PENS" width="160">

**Disusun oleh**

| Nama | NRP |
|---|---|
| Andi Muhammad Ammar Arsyad | 3124600036 |

**Dosen Pengampu:** Dr. Ferry Astika Saputra, S.T., M.Sc.

</div>

---

## Daftar Isi

- [A. Latar Belakang](#a-latar-belakang)
- [B. Lingkungan dan Arsitektur Lab](#b-lingkungan-dan-arsitektur-lab)
- [C. Praktikum 7](#c-praktikum-7)
- [D. Hasil Verifikasi PASS/FAIL](#d-hasil-verifikasi-passfail)
- [E. Evaluasi dan Latihan Mandiri](#e-evaluasi-dan-latihan-mandiri)
- [F. Permasalahan dan Solusi](#f-permasalahan-dan-solusi)
- [G. Analisis Keamanan dan Operasional](#g-analisis-keamanan-dan-operasional)
- [H. Rekomendasi untuk Production-like Environment](#h-rekomendasi-untuk-production-like-environment)
- [I. Kesimpulan](#i-kesimpulan)

---

## A. Latar Belakang

Pada Bab 6, log dikumpulkan secara terpusat untuk menjawab pertanyaan *apa yang terjadi* pada sebuah request. Log saja belum cukup untuk menjawab pertanyaan *seberapa sehat* sistem dari waktu ke waktu, misalnya apakah CPU host mulai jenuh, container mana yang memakai memori paling besar, atau apakah sebuah service berhenti dapat dijangkau. Pertanyaan semacam ini dijawab dengan **metrics**, yaitu nilai numerik yang diukur secara berkala dan disimpan sebagai *time series*.

Bab 7 membangun stack monitoring dengan empat komponen. **Node Exporter** mengekspos metric host (CPU, memori, filesystem). **cAdvisor** mengekspos metric per container. **Prometheus** mengambil (*scrape*) metric dari keduanya setiap 15 detik, menyimpannya di TSDB, mengevaluasi *recording rule* dan *alert rule*. **Grafana** menampilkan hasilnya sebagai dashboard yang terprovisi dari file. Seluruh konfigurasi ditulis sebagai kode, divalidasi dengan `promtool`, dan diuji dengan skenario beban serta *negative test* agar klaim "monitoring berjalan" didukung evidence, bukan sekadar status container `Up`.

---

## B. Lingkungan dan Arsitektur Lab

Praktikum dijalankan pada laptop Windows dengan **WSL 2** (Docker Desktop), host `LAPTOP-A5VB9OU5`, di direktori `~/docker-lab/bab-7`.

```mermaid
flowchart TD
    N["Node Exporter :9100"] -->|"host metrics"| P["Prometheus :9090"]
    C["cAdvisor :8080"] -->|"container metrics"| P
    P -->|"PromQL"| G["Grafana :3000"]
    L["Load generator (profile load)"] -->|"resource pressure"| C
```

| Service | Image | Port ke host | Catatan |
|---|---|---|---|
| prometheus | `prom/prometheus:v3.14.0` | `127.0.0.1:9090` | Retensi TSDB 7 hari, konfigurasi `:ro` |
| grafana | `grafana/grafana:13.1.4` | `127.0.0.1:3000` | Sign-up dan akses anonim dimatikan |
| node-exporter | `prom/node-exporter:v1.12.1` | tidak dipublikasi | `read_only`, `pid: host`, mount `/` read-only |
| cadvisor | `ghcr.io/google/cadvisor:v0.60.5` | tidak dipublikasi | `privileged: true` (pengecualian berisiko) |
| load-generator | `alpine:3.20` | tidak dipublikasi | Profile `load`, `cpus: 0.50`, `mem_limit: 64m` |

> **Batas interpretasi.** Pada Docker Desktop/WSL 2, Node Exporter dan cAdvisor mengamati **mesin virtual Linux** tempat Docker Engine berjalan, bukan seluruh resource native Windows. Angka CPU dan memori host pada laporan ini adalah angka VM WSL 2.

---

## C. Praktikum 7

### 1. Struktur Direktori dan Berkas

```bash
mkdir -p ~/docker-lab/bab-7/{prometheus/rules,prometheus/tests,grafana/provisioning/datasources,grafana/provisioning/dashboards,grafana/dashboards,scripts,reports}
cd ~/docker-lab/bab-7
cp .env.example .env
chmod 600 .env
```

| Berkas | Fungsi |
|---|---|
| `.env.example` / `.env` | Akun admin Grafana dan akun read-only untuk integrasi Bab 6 |
| `.gitignore` | Mengecualikan `.env`, `reports/*`, dan `*.log` |
| `compose.yaml` | Lima service, dua volume (`prom-data`, `grafana-data`), network `bab7-monitoring-net` |
| `prometheus/prometheus.yml` | `scrape_interval` 15s, `scrape_timeout` 10s, tiga target scrape |
| `prometheus/rules/recording-rules.yml` | Lima recording rule CPU, memori, filesystem, dan container |
| `prometheus/rules/alert-rules.yml` | Lima alert: `TargetDown`, `HostHighCPU`, `HostLowAvailableMemory`, `ContainerHighCPU`, `PrometheusRuleEvaluationFailure` |
| `prometheus/tests/rules.test.yml` | Unit test deterministik untuk alert `TargetDown` |
| `grafana/provisioning/...` | Provisioning datasource dan dashboard dari file |
| `grafana/dashboards/bab-7-overview.json` | Dashboard "Bab 7 — Resource Monitoring" (5 panel) |
| `scripts/verify-stack.sh` | Verifikasi endpoint, target, query PromQL, dan rule |

Potongan konfigurasi utama:

```yaml
# prometheus/prometheus.yml
global:
  scrape_interval: 15s
  scrape_timeout: 10s
  evaluation_interval: 15s
scrape_configs:
  - job_name: prometheus
    static_configs: [{ targets: [prometheus:9090] }]
  - job_name: node-exporter
    static_configs: [{ targets: [node-exporter:9100] }]
  - job_name: cadvisor
    static_configs: [{ targets: [cadvisor:8080] }]
```

```yaml
# prometheus/rules/alert-rules.yml (potongan)
- alert: TargetDown
  expr: up == 0
  for: 1m
- alert: ContainerHighCPU
  expr: container:cpu_usage_cores:rate1m > 0.30
  for: 1m
```

Target scrape ditulis dengan **nama service** (`node-exporter:9100`, `cadvisor:8080`) sehingga Prometheus menjangkau exporter melalui DNS internal network Compose. Exporter tidak perlu dipublikasikan ke host.

### 2. Validasi Konfigurasi Sebelum Stack Dijalankan

![docker compose config --quiet](images/bab-7/01-compose-config-ok.png)

> **Analisis.** `docker compose config --quiet` tidak mencetak apa pun bila file valid, sehingga dirangkai dengan `&& echo "compose OK"`. Munculnya teks `compose OK` berarti YAML dan interpolasi variabel dari `.env` berhasil diproses (exit code 0).

![promtool check config](images/bab-7/02-promtool-check-config.png)

> **Analisis.** `promtool check config` dijalankan di container sementara (`run --rm --no-deps --entrypoint /bin/promtool`), sehingga konfigurasi divalidasi sebelum Prometheus benar-benar hidup. Hasilnya: `prometheus.yml` valid, **2 rule files found**, dan masing-masing file rule berisi **5 rules**. Validasi di awal ini mencegah stack berjalan dengan rule yang salah ketik, yang biasanya hanya terlihat sebagai panel kosong di Grafana.

![promtool test rules](images/bab-7/03-promtool-test-rules-success.png)

> **Analisis.** `promtool test rules` menjalankan unit test pada `rules.test.yml`. Test memberi input sintetis `up{job="node-exporter"}` bernilai `1 0 0 0` per menit dan mengharapkan `TargetDown` aktif pada menit ke-2 lengkap dengan label `severity: warning` dan anotasinya. Hasil **SUCCESS** membuktikan logika alert benar secara deterministik tanpa harus menunggu kegagalan nyata. Unit test ini belum membuktikan target dan jaringan bekerja; hal itu dibuktikan oleh negative test di langkah 9.

### 3. Menjalankan Stack — Error `rslave` dan Perbaikannya

![Error rslave pada Node Exporter](images/bab-7/04-error-rslave-node-exporter.png)

> **Analisis.** Saat `docker compose up -d`, Prometheus, Grafana, dan cAdvisor berjalan, tetapi Node Exporter gagal dengan pesan `path / is mounted on / but it is not a shared or slave mount`. Opsi `rslave` pada `/:/host:ro,rslave` meminta *mount propagation* dari host, sedangkan root filesystem di VM Docker Desktop/WSL 2 tidak dikonfigurasi sebagai shared/slave mount. Ini adalah perbedaan platform yang sudah diperingatkan di cheatsheet.

![Perbaikan rslave dengan sed](images/bab-7/05-fix-rslave-sed.png)

> **Analisis.** Opsi diubah menjadi `/:/host:ro` dengan `sed -i 's|/:/host:ro,rslave|/:/host:ro|' compose.yaml`, lalu hasilnya diperiksa dengan `grep -n` (baris 52). Dampaknya: mount yang muncul di host setelah container berjalan tidak ikut terlihat oleh Node Exporter. Untuk lab ini dampaknya kecil karena yang diamati adalah CPU, memori, dan filesystem utama.

![docker compose up dan ps](images/bab-7/06-compose-up-ps.png)

> **Analisis.** Setelah perbaikan, keempat container berjalan (`up 4/4`). `docker compose ps` menunjukkan:
> - Hanya **Prometheus** (`127.0.0.1:9090`) dan **Grafana** (`127.0.0.1:3000`) yang dipublikasikan, dan hanya ke loopback.
> - **Node Exporter** (`9100/tcp`) dan **cAdvisor** (`8080/tcp`) hanya terbuka di network internal.
> - cAdvisor berstatus **healthy** karena image-nya membawa healthcheck sendiri.
> - Semua image memakai tag versi spesifik, tidak ada `latest`.

### 4. Verifikasi Otomatis dengan `verify-stack.sh`

![verify-stack.sh PASS](images/bab-7/07-verify-stack-pass.png)

> **Analisis.** Skrip verifikasi menghasilkan rangkaian `[PASS]`:
> 1. Prometheus siap (`/-/ready`) dan Grafana siap (`/api/health`).
> 2. Sedikitnya tiga target berstatus `up` dan tidak ada yang `down`.
> 3. Empat query PromQL (`up`, dua recording rule host, dan `container_memory_working_set_bytes`) berstatus `success`.
> 4. `promtool check config` dan `check rules` di dalam container yang sedang berjalan juga sukses.
>
> Recording dan alert rule tercetak dua kali karena `check config` ikut memeriksa file rule yang dirujuk `prometheus.yml`, lalu `check rules` memeriksanya lagi secara eksplisit. Catatan penting: status `success` hanya berarti query valid, belum berarti hasilnya berisi data. Karena itu nilai query tetap diperiksa manual pada langkah 6.

### 5. Grafana: Login, Provisioning Folder, dan Dashboard

![Reset password admin Grafana](images/bab-7/08-grafana-reset-password.png)

> **Analisis.** Login Grafana sempat gagal dengan password dari `.env`. Log startup menunjukkan Grafana membaca `GF_SECURITY_ADMIN_USER=admin` dan password yang disamarkan (`*********`), jadi variabel sudah terbaca. Masalahnya, password admin dari environment variable hanya dipakai saat database Grafana **pertama kali dibuat**. Volume `grafana-data` sudah terisi dari percobaan sebelumnya, sehingga password lama yang berlaku. Solusinya `grafana cli admin reset-admin-password` di dalam container, dan hasilnya `Admin password changed successfully`. Log yang sama memperlihatkan Grafana 13.1.4 memakai SQLite dan migrasi database dilewati (`performed=0 skipped=713`), yang menegaskan bahwa database lama dipakai ulang.

![Folder DevSecOps Lab](images/bab-7/09-grafana-folder-devsecops-lab.png)

> **Analisis.** Folder **DevSecOps Lab** berisi dashboard **Bab 7 — Resource Monitoring** dengan tag `bab-7`, `devsecops`, dan `monitoring`. Dashboard ini tidak dibuat lewat UI, melainkan dimuat otomatis dari `bab-7-overview.json` oleh provider dashboard. Karena `allowUiUpdates: false`, perubahan harus dilakukan pada file JSON dan melewati version control.

![Prometheus Target health](images/bab-7/10-prometheus-targets-up.png)

> **Analisis.** Halaman **Status → Target health** menunjukkan ketiga scrape pool berstatus **UP** (1/1): `cadvisor:8080` (durasi scrape 208 ms), `node-exporter:9100` (54 ms), dan `prometheus:9090` (13 ms). cAdvisor paling lambat karena mengekspos metric untuk setiap container di host, sehingga ukuran respons jauh lebih besar dibanding exporter lain.

![Dashboard 5 panel](images/bab-7/11-grafana-dashboard-5-panel.png)

> **Analisis.** Kelima panel terisi data:
> - **Jumlah Target Up** bernilai **3**, sesuai halaman Targets.
> - **Utilisasi CPU Host** terlihat tinggi sekitar pukul 02:26 lalu turun ke kisaran 2–3%. Lonjakan awal ini berasal dari proses startup stack, ditambah jendela `rate(...[5m])` yang belum terisi penuh sampel sehingga nilai awal kurang stabil.
> - **Utilisasi Memori Host** stabil di kisaran 8–9%.
> - **Top 5 CPU** dan **Top 5 Memori Container** menampilkan container per nama, dengan unit **cores** dan **MiB** yang sesuai.

### 6. Query PromQL Dasar

![Query up](images/bab-7/12-promql-up.png)

> **Analisis.** `up` mengembalikan tiga series bernilai `1`, satu per target. Metric ini dibuat oleh Prometheus sendiri untuk setiap scrape: `1` berarti scrape berhasil, `0` berarti gagal. Nilai `1` hanya membuktikan endpoint metric dapat dijangkau, bukan bahwa fungsi bisnis aplikasi sehat.

![Query CPU host](images/bab-7/13-promql-cpu-host.png)

> **Analisis.** `instance:node_cpu_utilisation:ratio_rate5m * 100` bernilai sekitar **2,75%**. Recording rule ini menghitung `1 - rata-rata rate CPU mode idle` selama 5 menit. Counter `node_cpu_seconds_total` terus bertambah sejak boot, sehingga `rate()` diperlukan untuk mengubahnya menjadi persentase waktu per detik.

![Query memori host](images/bab-7/14-promql-memori-host.png)

> **Analisis.** `instance:node_memory_utilisation:ratio * 100` bernilai sekitar **8,73%**, dihitung dari `1 - MemAvailable/MemTotal`. `MemAvailable` dipakai, bukan `MemFree`, karena memori cache yang dapat dibebaskan tidak dihitung sebagai memori terpakai. Hasil ini membawa label `job` sedangkan hasil CPU tidak, karena rule CPU memakai `avg by (instance)` yang membuang label lain.

![Top 5 CPU container](images/bab-7/15-promql-top5-cpu-container.png)

> **Analisis.** `topk(5, container:cpu_usage_cores:rate1m)` menampilkan lima container dengan pemakaian CPU tertinggi. Teratas adalah `pmb-lab-auth-service-1` (~0,076 core) dan `pmb-lab-registration-api-1` (~0,075 core), lalu `bab-7-cadvisor-1`, `bab-7-grafana-1`, dan `pmb-lab-app-db-1`. Container PMB ikut muncul karena cAdvisor mengamati **seluruh container** di Docker Engine yang sama, bukan hanya milik project Bab 7. Ini sekaligus menunjukkan cakupan visibilitas cAdvisor yang luas.

![Top 5 memori container](images/bab-7/16-promql-top5-memori-container.png)

> **Analisis.** Berdasarkan *working set*, pemakai memori terbesar adalah `bab-7-grafana-1` (~217 MB), `bab-7-cadvisor-1` (~165 MB), dan `bab-7-prometheus-1` (~111 MB), disusul dua service PMB (~89 MB dan ~77 MB). *Working set* dipakai karena metric inilah yang menjadi acuan OOM killer, berbeda dengan total memory usage yang ikut menghitung cache.

### 7. Uji Beban Container

![Dashboard sebelum load](images/bab-7/17-dashboard-sebelum-load.png)

> **Analisis.** Sebelum generator beban dijalankan, semua container berada di bawah **0,12 core** dan CPU host stabil di kisaran 2–3%. Kondisi ini dicatat sebagai **baseline** pembanding.

![CPU load generator 0,47 core](images/bab-7/18-load-generator-cpu-0.47core.png)

> **Analisis.** Setelah `docker compose --profile load up -d load-generator`, query `container:cpu_usage_cores:rate1m{name=~".*load-generator.*"}` bernilai **0,474 core**. Container menjalankan loop tak berujung (`while :; do :; done`), tetapi pemakaiannya tertahan mendekati **0,5 core** karena batas `cpus: 0.50`. Ini membuktikan limit cgroup benar-benar berlaku.

![Alert ContainerHighCPU pending](images/bab-7/19-alert-containerhighcpu-pending.png)

> **Analisis.** `ALERTS{alertname="ContainerHighCPU"}` berstatus **pending** untuk `bab-7-load-generator-1`. Kondisi `> 0.30` core sudah terpenuhi, tetapi alert belum *firing* karena harus bertahan selama `for: 1m`. Mekanisme ini mencegah alert berbunyi akibat lonjakan sesaat.

![Dashboard saat load](images/bab-7/20-dashboard-saat-load.png)

> **Analisis.** Panel **Top 5 CPU Container** menunjukkan garis `bab-7-load-generator-1` naik tajam ke **0,5 core**, jauh di atas container lain. Namun panel **Utilisasi CPU Host** hampir tidak berubah. Ini bukan kesalahan: beban 0,5 core dibagi dengan seluruh core VM WSL 2, sehingga persentase host tetap kecil. Pemakaian core per container tidak dapat disamakan dengan persentase CPU seluruh host karena penyebutnya berbeda.

![Alert ContainerHighCPU firing](images/bab-7/21-alert-containerhighcpu-firing.png)

> **Analisis.** Setelah kondisi bertahan lebih dari satu menit, alert berpindah ke **firing** dengan label `severity="info"` dan `category="saturation"`. Siklus *inactive → pending → firing* terbukti berjalan sesuai definisi rule.

![Load generator dihentikan](images/bab-7/22-load-generator-stop-remove.png)

> **Analisis.** Generator dihentikan dan dihapus setelah evidence diperoleh. Proses `stop` memakan waktu **10,3 detik** karena shell loop berjalan sebagai PID 1 dan tidak menangani sinyal `SIGTERM`. Docker menunggu batas waktu default 10 detik lalu mengirim `SIGKILL`. Pada aplikasi nyata, penanganan sinyal yang benar diperlukan agar shutdown berlangsung bersih.

### 8. Stack Setelah Laptop Dinyalakan Ulang

![compose ps hari kedua](images/bab-7/23-wsl-compose-ps-hari-kedua.png)

> **Analisis.** Pengujian dilanjutkan pada hari berikutnya. Container dibuat **3 hari** sebelumnya, tetapi berstatus `Up 10 seconds` setelah WSL dibuka kembali. Ini terjadi karena `restart: unless-stopped` menghidupkan kembali container saat Docker Engine aktif. Volume `prom-data` dan `grafana-data` mempertahankan time series dan konfigurasi Grafana, jadi stack tidak perlu dibangun ulang.

### 9. Negative Test: Target Down

![TargetDown firing](images/bab-7/24-negative-test-up0-targetdown-firing.png)

> **Analisis.** Node Exporter dihentikan dengan `docker compose stop node-exporter`, lalu ditunggu lebih dari 75 detik (`for: 1m` ditambah satu interval scrape dan evaluasi). Hasilnya:
> - `up{job="node-exporter"}` bernilai **0**: series tetap ada karena target masih terdaftar di konfigurasi, tetapi scrape gagal.
> - `ALERTS{alertname="TargetDown"}` berstatus **firing** dengan label `severity="warning"`, `category="availability"`, dan `instance="node-exporter:9100"`.
>
> Hasil runtime ini cocok dengan unit test di langkah 2, sehingga logika rule terbukti benar di atas kertas dan di sistem yang berjalan.

### 10. Recovery

![Start node-exporter](images/bab-7/25-node-exporter-stop-start.png)

![up kembali 1 dan alert hilang](images/bab-7/26-recovery-up1-alert-hilang.png)

> **Analisis.** Setelah `docker compose start node-exporter`, `up{job="node-exporter"}` kembali bernilai **1** dalam satu atau dua interval scrape. Query `ALERTS{alertname="TargetDown"}` menghasilkan **Empty query result**, artinya alert sudah *resolved*. Ketiadaan series pada `ALERTS` berbeda dengan nilai nol: alert yang tidak aktif memang tidak memiliki series. Dashboard dan alert harus memperlakukan *missing data* secara eksplisit agar kondisi "tidak ada data" tidak disalahartikan sebagai "aman".

### 11. Cleanup

```bash
# Menghentikan stack, data Prometheus dan Grafana tetap disimpan
docker compose --profile load down --remove-orphans

# Menghapus stack beserta time series dan konfigurasi Grafana (destruktif)
docker compose --profile load down --volumes --remove-orphans
```

Perintah kedua menghapus evidence time series, sehingga dashboard atau data yang diperlukan diekspor terlebih dahulu.

---

## D. Hasil Verifikasi PASS/FAIL

| No. | Skenario | Evidence | Hasil |
|---:|---|---|---|
| 1 | Validasi Compose | `docker compose config --quiet` → `compose OK` | **PASS** |
| 2 | Unit test rule | `promtool test rules` → `SUCCESS` | **PASS** |
| 3 | Kesiapan Prometheus | `verify-stack.sh` → `/-/ready` | **PASS** |
| 4 | Kesiapan Grafana | `verify-stack.sh` → `/api/health` | **PASS** |
| 5 | Target scrape | Target health: 3 target `UP` | **PASS** |
| 6 | Host metrics | CPU ≈ 2,75%, memori ≈ 8,73% | **PASS** |
| 7 | Container metrics | `topk` CPU dan memori berisi nama container | **PASS** |
| 8 | Dashboard | 5 panel terisi data dengan unit sesuai | **PASS** |
| 9 | Load test | Load generator ≈ 0,474 core (limit 0,5) | **PASS** |
| 10 | Negative test | `TargetDown` pending lalu firing, `up = 0` | **PASS** |
| 11 | Recovery | `up` kembali `1`, alert hilang | **PASS** |
| 12 | Integrasi log Bab 6 | `connect-bab6.sh` (opsional) | Tidak dijalankan |

---

## E. Evaluasi dan Latihan Mandiri

### 1. Mengapa Prometheus menggunakan scrape model dan bukan hanya push model?

Dengan scrape model, Prometheus yang menentukan target, interval, dan timeout, sehingga laju data terkontrol dari satu tempat dan target yang mati langsung terdeteksi lewat `up = 0`. Pada push model, target yang mati hanya terlihat sebagai "tidak ada data", yang sulit dibedakan dari "tidak ada kejadian". Scrape juga memudahkan debugging karena endpoint `/metrics` dapat dibuka langsung. Push tetap diperlukan untuk job berumur pendek (misalnya batch job) yang selesai sebelum sempat di-scrape; untuk kasus itu Prometheus menyediakan Pushgateway.

### 2. Apa dampak `scrape_interval` terlalu kecil terhadap storage dan network?

Jumlah sampel berbanding terbalik dengan interval. Mengubah interval dari 15 detik ke 5 detik membuat sampel per series naik tiga kali lipat, sehingga trafik jaringan ke exporter, beban CPU Prometheus, dan ukuran TSDB ikut naik. Pada lab ini cAdvisor sudah membutuhkan sekitar 208 ms per scrape; interval yang lebih rapat akan memperbesar beban tersebut, dan interval yang lebih pendek dari waktu scrape berisiko membuat scrape saling tumpang tindih atau timeout. Keuntungannya, lonjakan singkat lebih mudah terlihat, jadi interval perlu dipilih berdasarkan kebutuhan resolusi dan kapasitas.

### 3. Mengapa `rate` diperlukan untuk counter seperti `node_cpu_seconds_total`?

Counter hanya bertambah sejak proses dimulai, sehingga nilai mentahnya (misalnya ratusan ribu detik CPU) tidak menjelaskan kondisi saat ini. `rate()` menghitung laju kenaikan per detik dalam jendela waktu, sehingga hasilnya dapat dibaca sebagai fraksi waktu CPU. `rate()` juga otomatis menangani *counter reset* saat proses restart. Pada lab ini, `1 - rate(node_cpu_seconds_total{mode="idle"}[5m])` menghasilkan utilisasi CPU sekitar 2,75%.

### 4. Apa indikator awal container mengalami memory pressure?

Indikator awalnya adalah `container_memory_working_set_bytes` yang terus naik mendekati batas memori container (`mem_limit`), bukan sekadar nilai yang tinggi. Tanda lain adalah naiknya page fault mayor (`container_memory_failures_total`), aktivitas swap bila diizinkan, dan pada tahap lanjut container di-restart karena OOM (`OOMKilled` pada `docker inspect` atau `container_oom_events_total`). Rasio working set terhadap limit lebih berguna daripada angka absolut, karena 200 MB bisa aman untuk satu container tetapi kritis untuk container lain.

### 5. Bagaimana menghubungkan alert metrics dengan pencarian log?

Alert memberi tahu *kapan* dan *di mana* masalah terjadi, sedangkan log menjelaskan *apa* yang terjadi. Caranya, gunakan label yang sama di kedua sisi, misalnya nama container atau service, lalu buka log pada rentang waktu saat alert aktif. Pada stack ini, datasource **PostgreSQL Logs Bab 6** di Grafana dapat memakai macro `$__timeFilter(time)` sehingga query log mengikuti rentang waktu dashboard, dan hasilnya disaring dengan `container_name` yang sama dengan label `name` dari cAdvisor. Korelasi waktu ini membantu mempersempit penyebab, tetapi belum cukup untuk menyatakan sebab-akibat tanpa analisis lanjutan.

---

## F. Permasalahan dan Solusi

### 1. Node Exporter gagal karena mount propagation `rslave`

**Permasalahan:** `Error response from daemon: path / is mounted on / but it is not a shared or slave mount` saat menjalankan Node Exporter di Docker Desktop/WSL 2.

**Diagnosis:** Tiga container lain berjalan normal dan error hanya muncul pada Node Exporter, sehingga masalah dipersempit ke konfigurasi volume service tersebut. Pesan error menyebut mount `/`, yang mengarah ke opsi `rslave` pada `/:/host:ro,rslave`.

**Solusi:** Menghapus opsi `rslave` (`/:/host:ro`), menjalankan ulang stack, lalu mendokumentasikan dampaknya: mount baru di host tidak terpropagasi ke container.

### 2. File `.env` belum dibuat

**Permasalahan:** Compose memerlukan nilai `GRAFANA_ADMIN_USER`, `GRAFANA_ADMIN_PASSWORD`, dan variabel lain dari `.env`. Bila `.env` belum ada, variabel terinterpolasi sebagai string kosong dan Compose menampilkan peringatan variabel tidak diset.

**Solusi:** Membuat `.env` dari template dengan `cp .env.example .env`, membatasi aksesnya dengan `chmod 600 .env`, lalu memastikan dengan `docker compose config --quiet` bahwa interpolasi berhasil. `.env` tetap dikecualikan dari Git melalui `.gitignore`.

### 3. Login Grafana gagal walaupun password di `.env` benar

**Permasalahan:** Password dari `GF_SECURITY_ADMIN_PASSWORD` tidak berlaku.

**Diagnosis:** Log Grafana menunjukkan variabel admin sudah terbaca dan migrasi database dilewati, artinya Grafana memakai database lama di volume `grafana-data`. Variabel password admin hanya dipakai saat database pertama kali dibuat.

**Solusi:** Menjalankan `docker compose exec grafana grafana cli admin reset-admin-password <password>`. Alternatif lainnya adalah menghapus volume `grafana-data`, tetapi cara itu ikut menghapus konfigurasi Grafana yang tersimpan.

### 4. Salah membuka port atau tab antarmuka

**Permasalahan:** Prometheus (`127.0.0.1:9090`) dan Grafana (`127.0.0.1:3000`) dibuka di beberapa tab browser sekaligus, sehingga query sempat dijalankan di antarmuka yang salah. Selain itu, port exporter (`9100`, `8080`) tidak dapat dibuka dari browser.

**Solusi:** Query PromQL dijalankan di **Prometheus → Query**, dashboard dibuka di Grafana, dan URL selalu diperiksa sebelum mengambil screenshot. Port exporter memang sengaja tidak dipublikasikan; status exporter cukup diperiksa melalui halaman **Target health** Prometheus.

---

## G. Analisis Keamanan dan Operasional

1. **cAdvisor berjalan `privileged: true`.** Container ini dapat membaca metadata seluruh container di host, termasuk container PMB yang bukan bagian dari Bab 7, seperti terlihat pada hasil `topk`. Bila cAdvisor disusupi, penyerang mendapat visibilitas dan potensi akses yang sangat luas terhadap host.
2. **Metric dapat membocorkan informasi.** Endpoint `/metrics` mengungkap nama container, versi software, mount point, dan pola beban. Karena itu Node Exporter dan cAdvisor tidak dipublikasikan ke host, dan Prometheus serta Grafana hanya terikat ke `127.0.0.1`.
3. **Kredensial Grafana.** Akses anonim dan sign-up sudah dimatikan, tetapi password lab masih sederhana dan tersimpan di `.env`. Perintah reset password juga meninggalkan password di riwayat shell, sehingga riwayat tersebut perlu dibersihkan atau perintah dijalankan dengan prompt interaktif.
4. **`up = 1` bukan bukti layanan sehat.** Metric ini hanya membuktikan endpoint metric dapat di-scrape. Kesehatan layanan bagi pengguna perlu diukur dengan SLI seperti tingkat error dan latensi request.
5. **Missing data berbeda dengan nol.** Alert `TargetDown` yang hilang dari `ALERTS` berarti tidak aktif. Namun bila seluruh series hilang (misalnya target dihapus dari konfigurasi), alert berbasis `up == 0` tidak akan pernah firing, sehingga diperlukan pengecekan `absent()` untuk target penting.
6. **Pertumbuhan storage dan cardinality.** cAdvisor menghasilkan banyak series per container, dan label `name` berubah setiap container dibuat ulang. Tanpa pembatasan, jumlah series dan ukuran volume `prom-data` terus tumbuh walaupun retensi dibatasi 7 hari.

---

## H. Rekomendasi untuk Production-like Environment

| Area | Kondisi lab | Rekomendasi |
|---|---|---|
| Image | Tag versi spesifik | Pin **digest** image dan perbarui melalui proses review |
| cAdvisor | `privileged: true` | Kurangi privilege berdasarkan pengujian, atau gunakan integrasi monitoring bawaan platform |
| Akses UI | HTTP pada `127.0.0.1` | Letakkan di belakang reverse proxy TLS dengan SSO/RBAC; akses jarak jauh lewat VPN atau SSH tunnel |
| Kredensial | `.env` plaintext | Gunakan secret manager atau Docker secrets dan rotasi password berkala |
| Alerting | Hanya terlihat di Prometheus | Tambahkan Alertmanager dengan routing, deduplikasi, dan notifikasi ke kanal on-call |
| Alert target | `up == 0` | Tambahkan `absent()` untuk target penting dan alert ruang disk Prometheus |
| Threshold | Nilai eksperimen (0,30 core; 90%) | Tentukan dari baseline, kapasitas, dan SLO layanan |
| Storage | Retensi 7 hari, satu node | Batasi cardinality dengan `metric_relabel_configs`, rencanakan kapasitas, dan gunakan remote storage bila perlu retensi panjang |
| Datasource PostgreSQL | `sslmode: disable` | Aktifkan TLS dengan verifikasi sertifikat dan gunakan role read-only |

---

## I. Kesimpulan

Stack monitoring Bab 7 berhasil dijalankan dan diverifikasi: tiga target berstatus `UP`, recording rule menghasilkan nilai CPU dan memori host, cAdvisor menampilkan metric per container, dan dashboard Grafana terprovisi dari file dengan lima panel berisi data. Uji beban membuktikan limit `cpus: 0.50` berlaku (≈0,474 core) dan alert `ContainerHighCPU` melewati tahap pending sebelum firing. Negative test membuktikan `TargetDown` aktif ketika Node Exporter dihentikan dan hilang setelah target pulih, sesuai hasil unit test `promtool`.

Masalah utama yang ditemui, yaitu opsi `rslave` yang tidak didukung Docker Desktop/WSL 2 dan password Grafana yang tidak berubah karena volume lama, didiagnosis dari pesan error dan log, bukan dengan menghapus volume secara langsung. Pelajaran terpentingnya: monitoring baru dapat dipercaya bila setiap klaim didukung evidence yang dapat diulang, mulai dari validasi konfigurasi, unit test rule, hingga pengujian kegagalan yang disengaja.
