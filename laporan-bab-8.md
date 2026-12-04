<div align="center">

# Laporan Praktikum 8
## Workshop DevOps — Hardening Container, Secret, Trivy, dan Private Registry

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
- [C. Praktikum 8](#c-praktikum-8)
- [D. Hasil Verifikasi PASS/FAIL](#d-hasil-verifikasi-passfail)
- [E. Latihan Mandiri](#e-latihan-mandiri)
- [F. Permasalahan dan Solusi](#f-permasalahan-dan-solusi)
- [G. Analisis Keamanan dan Operasional](#g-analisis-keamanan-dan-operasional)
- [H. Rekomendasi untuk Production-like Environment](#h-rekomendasi-untuk-production-like-environment)
- [I. Kesimpulan](#i-kesimpulan)

---

## A. Latar Belakang

Pada Bab 7, kondisi container dipantau melalui metrics. Monitoring menjawab pertanyaan *seberapa sehat* sebuah container, tetapi belum menjawab *seberapa aman* container itu dibangun dan dijalankan. Container yang berjalan sebagai root, dapat menulis ke seluruh filesystem, membawa secret di dalam image, atau dibangun dari paket yang memiliki celah yang sudah diketahui tetap dapat terlihat "sehat" di dashboard.

Bab 8 menutup celah tersebut melalui empat kelompok kontrol:

1. **Hardening runtime**: aplikasi berjalan sebagai UID 10001 (non-root), rootfs read-only, seluruh Linux capability dicabut, `no-new-privileges` dan seccomp aktif, serta memory, swap, CPU, dan PID dibatasi.
2. **Secret berbasis file**: secret dipasang ke `/run/secrets` saat container berjalan, tidak melalui environment variable dan tidak ikut masuk image.
3. **Rantai pasok image**: image dipindai dengan Trivy, menghasilkan SBOM CycloneDX, dan hanya boleh dipromosikan bila lolos *security gate*. Image ID yang dipindai dikunci agar image yang di-push identik dengan yang diperiksa.
4. **Private registry**: registry berjalan dengan TLS dan autentikasi `htpasswd` bcrypt, hanya terikat ke loopback.

Setiap kontrol dibuktikan dengan *negative test*, yaitu dengan mencoba melanggarnya, bukan sekadar dengan status container `Up`. Praktikum mengikuti `cheatsheets/bab-08-cs.md` revisi November 2026 dari repositori kelas.

---

## B. Lingkungan dan Arsitektur Lab

Praktikum dijalankan pada laptop Windows dengan **WSL 2** dan Docker Desktop, host `LAPTOP-A5VB9OU5`, di direktori `/home/ammar/docker-lab/bab-8` (filesystem WSL, bukan `/mnt/c`).

```mermaid
flowchart LR
    D["app/ + Dockerfile"] -->|"build --pull"| I["Image pens-web:1.0"]
    I -->|"compose up"| A["Container app<br/>127.0.0.1:8088<br/>UID 10001, read-only"]
    S["secrets/app_secret.txt"] -->|"/run/secrets"| A
    I -->|"docker image save"| T["Trivy 0.74.0<br/>tanpa Docker socket"]
    T -->|"gate PASS + image ID"| P["push-registry.sh"]
    P -->|"TLS + htpasswd"| R["Registry 127.0.0.1:5000"]
```

| Service | Image | Port ke host | Catatan |
|---|---|---|---|
| app | `pens-web:1.0` (build lokal dari `python:3.11.18-slim`) | `127.0.0.1:8088` | UID 10001, `read_only`, `cap_drop: ALL`, `no-new-privileges`, limit 0,5 CPU / 256 MB / 100 PID, network `app-net` |
| registry | `registry:3.1.1` | `127.0.0.1:5000` | TLS + htpasswd bcrypt, aset dipasang per file, network `registry-net` |
| trivy | `aquasec/trivy:0.74.0` | tidak dipublikasi | Profile `tools`, membaca arsip image, tanpa Docker socket |
| (sementara) | `httpd:2.4-alpine` | — | Hanya untuk membuat hash bcrypt `htpasswd`, dihapus setelah selesai |

> **Batas interpretasi.** Pada Docker Desktop/WSL 2, limit resource berlaku terhadap mesin virtual Linux tempat Docker Engine berjalan, bukan terhadap seluruh resource native Windows.

> **Perubahan terhadap cheatsheet.** Dua berkas disesuaikan selama praktikum: `compose.yaml` (tmpfs `/tmp` Trivy dinaikkan dari 64 MB menjadi 512 MB) dan `app/Dockerfile` (patch paket Debian dan penghapusan `setuptools`). Alasan keduanya dijelaskan pada Langkah G dan bagian F.

---

## C. Praktikum 8

### 1. Langkah A — Menyiapkan Direktori Lab

```bash
mkdir -p ~/docker-lab/bab-8/{app,secrets,registry/certs,registry/auth,scripts,reports}
cd ~/docker-lab/bab-8
chmod 700 secrets registry registry/certs registry/auth
touch reports/.gitkeep
pwd && stat -c '%a %n' secrets registry registry/certs registry/auth
```

![Struktur direktori dan mode 700](images/bab-8/01-direktori-mode-700.png)

> **Analisis.** Direktori lab dibuat di filesystem WSL (`/home/ammar/docker-lab/bab-8`), bukan di `/mnt/c`, karena pada filesystem Windows perintah `chmod` dapat tidak berpengaruh. Direktori `secrets/`, `registry/`, `registry/certs/`, dan `registry/auth/` diberi mode **700**: pemilik mendapat akses penuh (baca, tulis, masuk), sedangkan grup dan pengguna lain tidak mendapat akses sama sekali. Penguncian dilakukan **sebelum** secret dan kunci registry dibuat, sehingga tidak pernah ada saat ketika file rahasia berada di folder yang terbuka. Direktori ini menjadi lapisan pelindung utama di host, karena file di dalamnya nantinya bermode `0444` agar dapat dibaca container.

### 2. Langkah S — Menulis Kotak Script 1–12

Isi ke-12 berkas diambil apa adanya dari Kotak Script 1–12 pada `cheatsheets/bab-08-cs.md`, lalu `.env` dibuat dari template.

```bash
cp .env.example .env
chmod 600 .env
find . -type f | sort
```

![Struktur berkas lab](images/bab-8/02-struktur-berkas.png)

| Kotak | Berkas | Fungsi |
|---:|---|---|
| 1 | `.env.example` | Nama image, host registry, dan akun registry sintetis |
| 2 | `.gitignore` | Mengecualikan `.env`, secret aktif, kunci dan hash registry, `reports/`, dan arsip `*.tar` dari Git |
| 3 | `.dockerignore` | Mencegah `secrets/`, `registry/`, `.env`, dan `reports/` terkirim ke builder |
| 4 | `app/requirements.txt` | `Flask==3.1.3`, `gunicorn==26.2.0` |
| 5 | `app/app.py` | Endpoint `/` dan `/health`; `secret_ready()` benar-benar membaca secret |
| 6 | `app/Dockerfile` | Multi-stage build, user numerik 10001, healthcheck |
| 7 | `secrets/app_secret.txt.example` | Contoh format secret, bukan secret aktif |
| 8 | `compose.yaml` | Hardening runtime app dan registry, service Trivy |
| 9 | `scripts/generate-registry-assets.sh` | Sertifikat TLS dan `htpasswd` bcrypt |
| 10 | `scripts/scan-image.sh` | Trivy, SBOM, security gate, checksum |
| 11 | `scripts/push-registry.sh` | Push hanya bila gate PASS dan image ID sama |
| 12 | `scripts/verify-hardening.sh` | Negative test runtime dan registry |

> **Analisis.** Struktur berkas sama dengan "Struktur akhir" pada cheatsheet. Folder `registry/` masih kosong karena isinya baru dibuat pada Langkah C. `.env` diberi mode `600` karena berisi password registry, dan file ini dikecualikan oleh `.gitignore` sehingga tidak ikut ter-commit. Isi `.env` sengaja tidak ditampilkan pada screenshot.

### 3. Langkah B — Izin Eksekusi dan Validasi Statis

```bash
chmod +x scripts/*.sh
for f in scripts/*.sh; do bash -n "$f"; done && echo "bash OK"
python3 -m py_compile app/app.py && echo "python OK"
docker compose config --quiet && echo "compose OK"
```

![Validasi statis](images/bab-8/03-validasi-statis.png)

> **Analisis.** Ketiga pemeriksaan selesai dengan exit code 0. `bash -n` memeriksa sintaks keempat script tanpa menjalankannya, `py_compile` memeriksa sintaks `app.py`, dan `docker compose config --quiet` merender `compose.yaml` beserta interpolasi variabel dari `.env`. Kesalahan ketik ditemukan sebelum ada container yang berjalan, sehingga kegagalan pada langkah berikutnya dapat dipastikan bukan berasal dari sintaks.

### 4. Langkah C — Secret, Sertifikat TLS, dan Akun Registry

```bash
chmod 700 secrets
openssl rand -hex 32 > secrets/app_secret.txt
chmod 444 secrets/app_secret.txt
./scripts/generate-registry-assets.sh
```

![Pembuatan sertifikat dan htpasswd](images/bab-8/04a-generate-registry-assets.png)

```bash
stat -c '%a %n' secrets secrets/app_secret.txt registry registry/certs registry/auth \
  registry/certs/domain.crt registry/certs/domain.key registry/auth/htpasswd
```

![Mode file secret dan aset registry](images/bab-8/04-mode-secret-registry.png)

```bash
openssl x509 -in registry/certs/domain.crt -noout -dates -ext subjectAltName
```

![SAN dan masa berlaku sertifikat](images/bab-8/05-openssl-x509-san.png)

> **Analisis.**
> - Secret aplikasi berupa 32 byte acak (64 karakter hex) dari `openssl rand`. Nilainya tidak pernah ditampilkan.
> - `generate-registry-assets.sh` membuat kunci RSA 3072-bit dan sertifikat self-signed, lalu menjalankan container sementara `httpd:2.4-alpine` untuk membuat hash bcrypt. Password dikirim lewat stdin, sehingga tidak terlihat pada daftar proses. Script juga memastikan `htpasswd` benar-benar berisi hash `$2y$` (bcrypt) sebelum mencetak `[PASS]`.
> - Mode akhir sesuai harapan: semua direktori **700**, `domain.crt` **644**, sedangkan `app_secret.txt`, `domain.key`, dan `htpasswd` **444**.
> - File rahasia dibuat `0444` dan bukan `0600` karena Compose tanpa Swarm memasang secret berbasis file sebagai bind mount dan membawa mode file host apa adanya. Di dalam container, aplikasi berjalan sebagai UID 10001, bukan pemilik file di host, sehingga file `0600` tidak dapat dibacanya. Registry pun berjalan tanpa capability `DAC_OVERRIDE`. Perlindungan terhadap akun lain di host diberikan oleh direktori induk `0700`. Akun root host tetap dapat membaca secret; ini dapat diterima untuk laptop lab satu pengguna.
> - Sertifikat berlaku 365 hari (4 Desember 2026 – 4 Desember 2027 GMT) dengan SAN `DNS:localhost` dan `IP Address:127.0.0.1`, sesuai dengan alamat yang dipakai klien untuk mengakses registry.

### 5. Langkah D — Memahami Batas Validasi TLS Docker Engine

```bash
docker info --format '{{json .RegistryConfig.InsecureRegistryCIDRs}}'
```

![InsecureRegistryCIDRs](images/bab-8/06-insecure-registry-cidrs.png)

> **Analisis.** Keluaran `["::1/128","127.0.0.0/8"]` menunjukkan bahwa Docker Engine memperlakukan seluruh alamat loopback IPv4 dan IPv6 sebagai *insecure registry*. Untuk registry seperti ini, Engine tetap mencoba HTTPS tetapi **mengabaikan galat sertifikat**. Akibatnya, `docker push` ke `localhost:5000` yang berhasil **bukan bukti** bahwa sertifikat registry tervalidasi. Bukti TLS diambil dari uji klien `curl` pada Langkah F dan H. Karena itu, CA lab tidak perlu disalin ke trust store Docker dan daemon tidak perlu di-restart. Untuk registry dengan nama DNS nyata, Engine akan memvalidasi sertifikat dan CA harus dipasang di `certs.d`.

### 6. Langkah E — Build Image dan Menjalankan Runtime (Build Pertama)

```bash
docker compose build --pull app
docker compose up -d app registry
docker compose ps
curl -fsS http://127.0.0.1:8088/ | python3 -m json.tool
```

![Build image pertama](images/bab-8/07a-build-image-awal.png)

![compose up pertama](images/bab-8/08a-compose-up-awal.png)

![compose ps pertama](images/bab-8/08b-compose-ps-awal.png)

![Response JSON pertama](images/bab-8/09a-response-json-awal.png)

> **Analisis.**
> - Build multi-stage memasang Flask 3.1.3 dan gunicorn 26.2.0 di stage `builder`, lalu hanya menyalin virtualenv `/opt/venv` dan `app.py` (dengan pemilik `10001:10001`) ke stage `runtime`.
> - `compose up` membuat dua network terpisah (`bab-8_app-net` dan `bab-8_registry-net`), sehingga aplikasi dan registry tidak dapat saling menjangkau, serta volume `bab-8_registry-data` untuk isi registry.
> - Container `app` berstatus **healthy**. Kedua port hanya terikat ke `127.0.0.1`, sehingga tidak dapat diakses dari jaringan luar.
> - Response aplikasi menunjukkan `uid` dan `gid` **10001** (non-root) dan `secret_ready: true`. Fungsi `secret_ready()` benar-benar membaca isi `/run/secrets/app_secret` dan memeriksa panjangnya minimal 32 byte, sehingga nilai `true` membuktikan secret **dapat dibaca** oleh UID aplikasi, bukan sekadar filenya ada. Nilai secret tidak pernah dikembalikan oleh aplikasi.

### 7. Langkah F — Negative Test Hardening (Container Pertama)

```bash
./scripts/verify-hardening.sh
docker inspect "$(docker compose ps -q app)" --format '{{json .HostConfig}}' > reports/app-hostconfig.json
docker image inspect pens-web:1.0 --format '{{json .Config}}' > reports/app-image-config.json
```

![verify-hardening pertama](images/bab-8/10a-verify-hardening-awal.png)

![Evidence JSON pertama](images/bab-8/10c-reports-json-awal.png)

> **Analisis.** Seluruh 13 pemeriksaan bernilai `[PASS]` pada container pertama. Rincian setiap pemeriksaan dibahas pada Langkah F setelah perbaikan image (subbagian 9), karena hasil keduanya identik. Dua file JSON evidence runtime terbentuk di `reports/`.

### 8. Langkah G — Pemindaian Image dan Security Gate

#### 8.1 Percobaan pertama: database Trivy gagal diunduh

```bash
./scripts/scan-image.sh 2>&1 | tail -30
```

![Error no space left on device](images/bab-8/11a-error-trivy-no-space.png)

![gate-status belum ada](images/bab-8/11b-gate-belum-ada.png)

![trivy-gate belum ada](images/bab-8/11c-trivy-gate-belum-ada.png)

> **Analisis.** Trivy berhenti dengan `FATAL ... write /tmp/trivy-.../db.tar.gz: no space left on device`. Database vulnerability berukuran **142,9 MiB**, sedangkan `compose.yaml` membatasi tmpfs `/tmp` container Trivy hanya **64 MB**. Unduhan berhenti di sekitar 44% (± 63 MB), tepat ketika batas tmpfs tercapai. Karena script berhenti lebih awal, `gate-status.txt`, `trivy-gate.txt`, dan `SHA256SUMS` belum terbentuk. Pembahasan lengkap ada di bagian F nomor 1.

#### 8.2 Perbaikan tmpfs Trivy

```bash
sed -i 's|/tmp:rw,noexec,nosuid,size=64m$|/tmp:rw,noexec,nosuid,size=512m|' compose.yaml
grep -n "size=" compose.yaml
docker compose config --quiet && echo "compose OK"
```

![Perbaikan tmpfs Trivy](images/bab-8/11d-fix-tmpfs-trivy.png)

> **Analisis.** Hanya baris tmpfs milik service `trivy` yang berubah menjadi `512m` (baris 73). Tmpfs `app` (`64m,mode=1777`) dan `registry` (`32m`) tidak tersentuh, sehingga hasil hardening Langkah E dan F tetap berlaku. Ekspresi `sed` memakai jangkar `$` agar baris `app` yang diakhiri `mode=1777` tidak ikut terganti.

#### 8.3 Scan kedua: security gate BLOCKED

```bash
./scripts/scan-image.sh 2>&1 | grep -v "MiB /" | tail -30
cat reports/gate-status.txt reports/trivy-version.txt reports/scanned-image-id.txt
sha256sum --check reports/SHA256SUMS
```

![Scan BLOCKED](images/bab-8/11e-scan-blocked.png)

![Status gate BLOCKED](images/bab-8/11f-gate-status-blocked.png)

Rincian temuan yang menentukan gate:

```bash
grep -E "Total:|HIGH|CRITICAL" reports/trivy-gate.txt | cut -c1-170 | head -40
```

![Ringkasan temuan gate](images/bab-8/11g-ringkasan-temuan-gate.png)

![Detail temuan gate](images/bab-8/11h-detail-temuan-gate.png)

| Sumber | Paket | Terpasang | Diperbaiki pada | Lokasi |
|---|---|---|---|---|
| Debian 13.8 | `libssl3t64`, `openssl`, `openssl-provider-legacy` (2 CVE per paket) | 3.5.9-1~deb13u1 | 3.5.10-1~deb13u1 | Paket OS |
| Debian 13.8 | `libzstd1` | 1.5.7+dfsg-1 | 1.5.7+dfsg-1+deb13u1 | Paket OS |
| Python | `jaraco.context` | 5.3.0 | 6.1.0 | `setuptools/_vendor` di `/opt/venv` dan `/usr/local` |
| Python | `wheel` | 0.45.1 | 0.46.2 | `setuptools/_vendor` di `/opt/venv` dan `/usr/local` |

> **Analisis.** Scan kali ini berjalan penuh: Debian 13.8 dengan 87 paket terdeteksi dan paket Python ikut diperiksa. Gate berstatus **BLOCKED** karena terdapat **11 temuan HIGH yang sudah memiliki perbaikan** (7 pada paket Debian, 4 pada paket Python), sehingga image `sha256:9ceb54eb...` tidak boleh di-push. Script sengaja berhenti sebelum membuat `SHA256SUMS`, dan status tidak diubah secara manual. Ini membuktikan security gate bekerja. Temuan tidak berasal dari Flask atau gunicorn, melainkan dari base image `python:3.11.18-slim` yang dibangun sebelum patch OpenSSL dan zstd dirilis, serta dari `jaraco.context` dan `wheel` yang dibawa di dalam `setuptools`.

#### 8.4 Perbaikan Dockerfile

Dua perubahan ditambahkan ke `app/Dockerfile` (salinan asli disimpan di `~/Dockerfile.asli`):

```dockerfile
# Stage builder: setuptools tidak dibutuhkan saat runtime; dihapus karena membawa
# jaraco.context dan wheel versi rentan (temuan Trivy).
RUN python -m venv /opt/venv \
    && /opt/venv/bin/pip install --no-cache-dir --requirement requirements.txt \
    && /opt/venv/bin/pip uninstall --yes setuptools

# Stage runtime: patch keamanan Debian (OpenSSL, zstd) yang belum ada di base image,
# lalu hapus setuptools/wheel bawaan Python sistem yang tidak dipakai aplikasi.
RUN apt-get update \
    && apt-get upgrade --yes --no-install-recommends \
    && rm -rf /var/lib/apt/lists/* \
    && /usr/local/bin/python -m pip uninstall --yes --root-user-action=ignore setuptools wheel
```

![Dockerfile perbaikan](images/bab-8/11i-dockerfile-perbaikan.png)

> **Analisis.** Temuan Debian diperbaiki dengan `apt-get upgrade` agar paket OpenSSL dan zstd naik ke versi yang sudah ditambal. Temuan Python diselesaikan dengan **menghapus** `setuptools` dari virtualenv aplikasi dan dari Python sistem, bukan memperbaruinya. `setuptools` hanya diperlukan untuk memasang paket, tidak dipakai saat aplikasi berjalan, sehingga menghapusnya sekaligus memperkecil permukaan serangan. Konsekuensinya, `apt-get upgrade` membuat hasil build bergantung pada waktu build, sehingga image ID dan hasil scan harus dicatat setiap kali build.

#### 8.5 Build ulang dan verifikasi ulang (kembali ke Langkah E dan F)

```bash
docker compose build --pull app 2>&1 | tail -25
docker compose up -d app registry
docker compose ps
curl -fsS http://127.0.0.1:8088/ | python3 -m json.tool
```

![Build ulang](images/bab-8/07-build-image.png)

![compose up ulang](images/bab-8/08-compose-up.png)

![compose ps dan response JSON](images/bab-8/08-compose-ps-healthy-json.png)

> **Analisis.** Build ulang menambah satu tahap runtime (6 tahap, sebelumnya 5). Compose hanya membuat ulang container `app`, sedangkan `registry` tetap berjalan. Container baru kembali **healthy** dengan `uid`/`gid` 10001 dan `secret_ready: true`, membuktikan bahwa perbaikan keamanan tidak merusak fungsi aplikasi.

### 9. Langkah F — Negative Test Hardening (Image Final)

```bash
./scripts/verify-hardening.sh
docker inspect "$(docker compose ps -q app)" --format '{{json .HostConfig}}' > reports/app-hostconfig.json
docker image inspect pens-web:1.0 --format '{{json .Config}}' > reports/app-image-config.json
```

![verify-hardening.sh semua PASS](images/bab-8/10-verify-hardening-pass.png)

> **Analisis.** Seluruh **13 pemeriksaan bernilai `[PASS]`** pada container dari image final:
> 1. **UID 10001**: proses aplikasi bukan root.
> 2. **Rootfs read-only**: `touch /app/app.py` ditolak dengan galat `Read-only file system`. Karena file tersebut dimiliki UID 10001, penolakan ini membuktikan `read_only: true`, bukan sekadar permission file.
> 3. **tmpfs `/tmp`**: file sementara dapat dibuat dan dihapus, sehingga hardening tidak mematikan fungsi sah aplikasi.
> 4. **`CapEff` = 0**: seluruh Linux capability telah dicabut.
> 5. **`NoNewPrivs` = 1**: proses tidak dapat menaikkan hak akses, misalnya melalui binary setuid.
> 6. **Seccomp = 2 (filter)**: profil seccomp default Docker aktif dan membatasi system call.
> 7. **Secret terbaca** oleh UID aplikasi melalui `/run/secrets/app_secret`.
> 8. **Secret tidak ada di environment variable** (`APP_SECRET` tidak ditemukan).
> 9. **Docker socket tidak tersedia**, sehingga container tidak dapat mengendalikan Docker host.
> 10. **Limit aktif**: memory 256 MB dengan swap sama dengan memory (tidak ada swap tambahan), 0,5 CPU, 100 PID, dan read-only rootfs dikonfirmasi dari `docker inspect`.
> 11. **Health endpoint** `/health` merespons sukses.
> 12. **Registry menolak akses anonim** dengan HTTP 401. Uji ini memakai `--cacert` CA lab dan berhasil tersambung, sehingga sertifikat tervalidasi.
> 13. **Klien tanpa CA lab ditolak** (`curl` exit 60).
>
> Gabungan nomor 12 dan 13 adalah bukti TLS yang dimaksud pada Langkah D: dengan CA lab koneksi berhasil, tanpa CA lab koneksi ditolak. Pemeriksaan membaca `/proc/1/status`, yaitu proses init container (`init: true`); proses gunicorn mewarisi user, capability, `NoNewPrivs`, dan seccomp yang sama. Evidence `app-hostconfig.json` dan `app-image-config.json` diperbarui dari container final.

### 10. Langkah G — Pemindaian Ulang dan Security Gate PASS

```bash
./scripts/scan-image.sh 2>&1 | grep -v "MiB /" | tail -15
cat reports/gate-status.txt reports/trivy-version.txt reports/scanned-image-id.txt
sha256sum --check reports/SHA256SUMS
```

![Scan PASS](images/bab-8/11-scan-image-pass.png)

![Gate PASS dan checksum OK](images/bab-8/12-gate-status-checksum.png)

> **Analisis.**
> - Security gate kini berstatus **PASS**: tidak ada lagi temuan HIGH/CRITICAL yang memiliki perbaikan.
> - Image ID yang dikunci untuk push berubah dari `sha256:9ceb54eb...` (BLOCKED) menjadi `sha256:1e99c23d05b6...` (PASS), karena isi image berubah.
> - `trivy-version.txt` mencatat Trivy 0.74.0 beserta versi database vulnerability (UpdatedAt 2026-12-04 13:10 UTC) dan digest *check bundle*. Catatan ini penting karena image yang sama dapat memperoleh temuan baru ketika database diperbarui.
> - Ketujuh berkas laporan lolos `sha256sum --check`, sehingga laporan dapat dibuktikan tidak berubah sejak dibuat.
> - Trivy memindai arsip `reports/pens-web-1.0.tar`. Container scanner tidak mendapat Docker socket, dan `secrets/` serta kunci registry tidak dapat terbaca karena build context dan arsip tidak memuatnya.
> - Gate memakai `--ignore-unfixed`, sehingga temuan tanpa perbaikan tidak memblokir. Temuan tersebut (193 buah) tetap tercatat di `trivy-image.json` dan membutuhkan triage; contohnya dibahas pada Latihan 8.
> - Trivy menampilkan pemberitahuan bahwa versi 0.77.0 tersedia. Versi scanner tetap dipin di 0.74.0 dan hanya diperbarui melalui review, mengingat kompromi image `aquasec/trivy` pada Maret 2026.

### 11. Langkah H — Menguji Registry dan Mendistribusikan Image

```bash
curl -s -o /dev/null -w 'HTTP %{http_code}\n' --cacert registry/certs/domain.crt https://localhost:5000/v2/
./scripts/push-registry.sh
```

![Registry HTTP 401 tanpa login](images/bab-8/13-registry-401.png)

![push-registry.sh PASS](images/bab-8/14-push-registry-pass.png)

> **Analisis.**
> - Sebelum login, registry menjawab **HTTP 401**: akses anonim ditolak, dan koneksi TLS dengan CA lab berhasil.
> - `push-registry.sh` memeriksa `gate-status.txt` = `PASS` dan image ID saat ini sama dengan `scanned-image-id.txt` sebelum melakukan apa pun. Login memakai password dari stdin.
> - 11 layer ter-push. Digest manifest di registry, `sha256:1e99c23d05b6...`, **sama dengan image ID yang dipindai**, karena Docker Desktop memakai *containerd image store* yang menjadikan digest manifest sebagai image ID.
> - Tag lokal `localhost:5000/pens-web:1.0` dihapus sebelum pull, sehingga `Downloaded newer image` membuktikan manifest benar-benar diambil dari registry. Image ID hasil pull dibandingkan lagi dengan hasil scan dan dinyatakan identik.
> - Katalog (`{"repositories":["pens-web"]}`), tag (`["1.0"]`), dan digest disimpan ke `reports/registry-*.json`. Query katalog memakai `curl --config -` agar password tidak muncul di argumen proses.
> - `trap ... EXIT` menjalankan `docker logout` di akhir script, sehingga credential yang disimpan `docker login` di `~/.docker/config.json` terhapus walaupun script gagal di tengah jalan.

### 12. Langkah I — Membuktikan Secret Tidak Masuk Image

```bash
docker history --no-trunc pens-web:1.0 > reports/docker-history.txt
if grep -qF -f secrets/app_secret.txt reports/docker-history.txt; then
  echo "[FAIL] Nilai secret ditemukan pada history image."
else
  echo "[PASS] Nilai secret tidak ditemukan pada history image."
fi
docker run --rm -i --network none --entrypoint sh pens-web:1.0 \
  -c 'read -r s
      if grep -rqsF -- "$s" /app /opt /etc /usr/local; then
        echo "[FAIL] Nilai secret ditemukan pada filesystem image."; exit 1
      fi
      echo "[PASS] Nilai secret tidak ditemukan pada filesystem image."' \
  < secrets/app_secret.txt
```

![Secret tidak tertanam](images/bab-8/15-secret-tidak-tertanam.png)

> **Analisis.** Kedua pemeriksaan bernilai **PASS**: nilai secret aktif tidak ditemukan pada history image maupun pada `/app`, `/opt`, `/etc`, dan `/usr/local`. Nilai secret dibaca dari file dan dikirim melalui stdin, sehingga tidak pernah muncul pada argumen perintah atau di layar, dan container pemeriksa berjalan tanpa jaringan (`--network none`). Hasil ini dicapai oleh dua lapis pencegahan: `.dockerignore` menahan `secrets/` dari build context, dan secret baru dipasang saat runtime melalui Compose. Batasannya, uji ini tidak mencakup file yang tidak dapat dibaca UID 10001 dan belum membuktikan seluruh riwayat build bebas secret; `trivy-secret.txt` dan audit build context tetap diperlukan.

### 13. Artefak Bukti di `reports/`

```bash
ls -l reports/
```

![Isi direktori reports](images/bab-8/16-isi-reports.png)

| Berkas | Langkah | Isi |
|---|---|---|
| `app-hostconfig.json` | F | Konfigurasi runtime efektif |
| `app-image-config.json` | F | Konfigurasi image |
| `pens-web-1.0.tar` | G | Arsip image yang dipindai (mode 600, dikecualikan dari Git) |
| `scanned-image-id.txt` | G | Image ID yang dikunci untuk push |
| `trivy-version.txt` | G | Versi scanner dan database |
| `trivy-image.json` | G | Seluruh temuan vulnerability |
| `trivy-gate.txt` | G | Temuan yang menentukan gate |
| `trivy-config.txt` | G | Misconfiguration Dockerfile |
| `trivy-secret.txt` | G | Pemindaian secret |
| `pens-web-1.0.cdx.json` | G | SBOM CycloneDX |
| `gate-status.txt` | G | `PASS` |
| `SHA256SUMS` | G | Checksum laporan |
| `registry-catalog.json` | H | Repositori di registry |
| `registry-tags.json` | H | Tag `pens-web` |
| `registry-digests.json` | H | Digest image di registry |
| `docker-history.txt` | I | History image untuk pencarian secret |

> **Analisis.** Keenam belas artefak bukti lengkap. Direktori `reports/` dikecualikan dari Git karena memuat informasi keamanan (daftar celah, SBOM, digest, dan konfigurasi runtime) yang berguna bagi penyerang.

### 14. Langkah J — Cleanup

```bash
docker compose --profile tools down --remove-orphans
docker compose ps
ls reports/ | wc -l
```

![Cleanup](images/bab-8/17-cleanup.png)

> **Analisis.** Container `app` dan `registry` serta network `app-net`, `registry-net`, dan `default` (dibuat oleh `docker compose run` untuk Trivy) dihapus, dan tidak ada lagi container lab yang berjalan. Opsi `--volumes` sengaja **tidak** dipakai sampai laporan dan demo selesai, sehingga volume `registry-data` (berisi image `pens-web:1.0`) dan `trivy-cache` (database Trivy) tetap tersimpan. Stack dapat dihidupkan kembali dengan `docker compose up -d app registry` tanpa build atau push ulang. Ke-16 artefak `reports/` tetap utuh di host. Setelah demo, volume dapat dihapus dengan `docker compose --profile tools down --volumes --remove-orphans`, dan `domain.key` serta `htpasswd` dihapus bila aset registry lab tidak dipakai lagi.

---

## D. Hasil Verifikasi PASS/FAIL

| No. | Kontrol | Evidence | Langkah | Hasil |
|---:|---|---|---|---|
| 1 | User non-root | `id -u` dan response aplikasi: UID `10001` | E, F | **PASS** |
| 2 | Read-only rootfs | `touch /app/app.py` → `Read-only file system` | F | **PASS** |
| 3 | Writable path terkontrol | File sementara di `/tmp` dapat dibuat dan dihapus | F | **PASS** |
| 4 | Capability | `CapEff` = `0000000000000000` | F | **PASS** |
| 5 | Privilege escalation | `NoNewPrivs` = `1` | F | **PASS** |
| 6 | Seccomp | `Seccomp` = `2` | F | **PASS** |
| 7 | Secret injection | `test -r` dan `secret_ready: true`; tidak ada `APP_SECRET` | C, E, F | **PASS** |
| 8 | Docker socket | Socket tidak tersedia di container | F | **PASS** |
| 9 | Resource limit | Memory 256 MB = swap, 0,5 CPU, 100 PID | F | **PASS** |
| 10 | Healthcheck | `healthy`, `/health` sukses | E, F | **PASS** |
| 11 | Scan lengkap | Laporan JSON, config, secret, SBOM, versi Trivy; 7/7 checksum OK | G | **PASS** |
| 12 | Security gate | `gate-status.txt` = `PASS`; image ID sama saat push | G, H | **PASS** (setelah perbaikan; awalnya BLOCKED) |
| 13 | TLS registry | Dengan CA lab berhasil; tanpa CA exit 60 | F, H | **PASS** |
| 14 | Authentication | `/v2/` anonim → HTTP 401 | F, H | **PASS** |
| 15 | Distribusi | Image hasil pull identik dengan image yang dipindai (`sha256:1e99c23d...`) | H | **PASS** |
| 16 | Secret tidak tertanam | Nilai secret tidak ditemukan di history dan filesystem | I | **PASS** |

---

## E. Latihan Mandiri

Dari sepuluh latihan mandiri pada cheatsheet, Latihan 8 dikerjakan pada sesi ini. Latihan lainnya belum dikerjakan.

### Latihan 8 — Dokumen Exception untuk CVE yang Belum Dapat Diperbaiki

Pemindaian image final mencatat **193 temuan tanpa perbaikan** (status `affected`). Temuan HIGH teratas meliputi `ncurses`, `sqlite`, `systemd`, `acl`, dan `util-linux`.

```bash
python3 - <<'EOF'
import json
d = json.load(open('reports/trivy-image.json'))
rank = {'CRITICAL': 0, 'HIGH': 1, 'MEDIUM': 2, 'LOW': 3, 'UNKNOWN': 4}
rows = []
for r in d.get('Results', []):
    for v in r.get('Vulnerabilities') or []:
        if not v.get('FixedVersion'):
            rows.append((rank.get(v['Severity'], 9), v['Severity'], v['VulnerabilityID'], v['PkgName'], v['InstalledVersion'], v.get('Status', '-'), (v.get('Title') or '')[:70]))
rows.sort()
print('Total tanpa perbaikan:', len(rows))
for row in rows[:15]:
    print(*row[1:], sep=' | ')
EOF
```

![CVE tanpa perbaikan](images/bab-8/18-latihan8-cve-tanpa-perbaikan.png)

CVE-2026-119374 dipilih karena berdampak *arbitrary code execution*, tetapi pemicunya spesifik (file database SQLite dengan indeks FTS5 yang dirusak). Sebelum exception diajukan, keterjangkauannya diverifikasi:

```bash
grep -n -i "sqlite" app/app.py app/requirements.txt || echo "Tidak ada referensi SQLite di kode aplikasi."
docker compose exec -T app sh -c 'grep -l libsqlite3 /proc/[0-9]*/maps 2>/dev/null || echo "libsqlite3 tidak dimuat oleh proses aplikasi."'
```

![Verifikasi keterjangkauan SQLite](images/bab-8/19-latihan8-verifikasi-sqlite.png)

| Kolom | Isi |
|---|---|
| **Nomor dokumen** | EXC-BAB8-001 |
| **CVE** | CVE-2026-119374 — *sqlite: Arbitrary code execution via corrupted FTS5 index* |
| **Severity / status vendor** | HIGH / `affected` (Debian belum merilis perbaikan) |
| **Paket terdampak** | `libsqlite3-0` versi `3.46.1-7+deb13u2` (Debian 13.8) |
| **Perbaikan upstream** | SQLite 3.54.0; belum di-backport ke paket Debian 13 |
| **Image** | `pens-web:1.0`, image ID `sha256:1e99c23d05b64846766896af15fe677f6bc0633060b06852fe03726b980c2157` |
| **Sumber temuan** | Trivy 0.74.0, database vulnerability versi 2 (UpdatedAt 2026-12-04 13:10 UTC), `reports/trivy-image.json` |
| **Owner** | Andi Muhammad Ammar Arsyad (3124600036), pemilik image `pens-web` pada lab Bab 8 |
| **Pemberi persetujuan** | Dosen pengampu (Dr. Ferry Astika Saputra, S.T., M.Sc.) |
| **Status persetujuan** | Diajukan, menunggu persetujuan |
| **Berlaku** | 5 Desember 2026 s.d. 4 Januari 2027 (30 hari), atau lebih cepat bila salah satu pemicu peninjauan ulang terjadi |

**Deskripsi risiko.** Celah berupa *heap buffer overflow* pada fungsi `fts5DoSecureDelete()` SQLite sebelum versi 3.54.0. Penyerang yang dapat menyerahkan file database dengan indeks FTS5 yang sengaja dirusak, lalu memicu penghapusan data dengan `secure-delete` aktif, dapat merusak memori heap dan membuat aplikasi crash, dan berpotensi menjalankan kode.

**Alasan exception.**
1. Perbaikan belum tersedia dari Debian, sehingga temuan ini tidak dapat ditutup dengan `apt-get upgrade` dan tidak menghambat security gate (`--ignore-unfixed`).
2. Jalur eksploitasi tidak dapat dijangkau pada aplikasi ini. Eksploitasi memerlukan aplikasi yang membuka file database SQLite dari pihak luar, sedangkan:
   - `app/app.py` dan `app/requirements.txt` tidak memuat referensi SQLite;
   - pada container yang sedang berjalan, tidak ada proses yang memuat `libsqlite3` ke memori;
   - aplikasi hanya menyediakan endpoint `GET /` dan `GET /health`, tanpa fitur unggah file atau akses database.
3. Paket `libsqlite3-0` ikut terpasang karena merupakan dependency modul `sqlite3` pada image dasar Python, bukan karena dipakai aplikasi.

**Mitigasi yang sudah berlaku.**
- Aplikasi berjalan sebagai UID 10001, dengan rootfs read-only, `cap_drop: ALL`, `no-new-privileges`, dan seccomp aktif (13/13 PASS pada `verify-hardening.sh`). Seandainya eksploitasi berhasil, kemampuan penyerang tetap terbatas.
- Port aplikasi hanya terikat ke `127.0.0.1:8088`.
- Batas memory 256 MB (swap sama dengan memory), 0,5 CPU, dan 100 PID membatasi dampak crash atau penyalahgunaan resource.

**Rencana tindak lanjut.**
- Memantau status CVE pada Debian Security Tracker dan menjalankan ulang `scan-image.sh` setiap minggu selama masa berlaku.
- Saat Debian merilis perbaikan, build ulang image. Dockerfile sudah menjalankan `apt-get upgrade`, sehingga versi yang diperbaiki terpasang otomatis, lalu verifikasi ulang dengan Trivy.
- Opsi pengurangan permukaan serangan: menghapus modul `sqlite3` dan paket `libsqlite3-0` dari image runtime, setelah diuji bahwa aplikasi tetap berfungsi.

**Pemicu peninjauan ulang sebelum masa berlaku habis.**
- Aplikasi mulai memakai SQLite atau menerima unggahan file.
- Exploit publik untuk CVE ini dirilis, atau severity-nya dinaikkan menjadi CRITICAL.
- Debian merilis versi `libsqlite3-0` yang sudah diperbaiki.

| Peran | Nama | Tanggal | Tanda tangan / persetujuan |
|---|---|---|---|
| Pengaju (owner) | Andi Muhammad Ammar Arsyad | 5 Desember 2026 | |
| Penyetuju | Dr. Ferry Astika Saputra, S.T., M.Sc. | | |

---

## F. Permasalahan dan Solusi

### 1. Trivy gagal mengunduh database: `no space left on device`

**Permasalahan:** Scan pertama berhenti dengan `FATAL ... failed to download vulnerability DB ... write /tmp/trivy-.../db.tar.gz: no space left on device`. Akibatnya `gate-status.txt`, `trivy-gate.txt`, dan `SHA256SUMS` tidak terbentuk.

**Diagnosis:** Pesan error menunjuk ke `/tmp` di dalam container Trivy, bukan ke disk host. Pada `compose.yaml`, service `trivy` memakai tmpfs `/tmp:rw,noexec,nosuid,size=64m`, sedangkan database vulnerability berukuran 142,9 MiB. Progress unduhan berhenti di sekitar 44% (± 63 MB), sesuai dengan batas 64 MB.

**Solusi:** Menaikkan tmpfs `/tmp` khusus service `trivy` menjadi 512 MB dengan `sed` yang hanya mencocokkan baris Trivy, lalu memvalidasi ulang dengan `docker compose config --quiet`. Tmpfs `app` dan `registry` tidak diubah. Database kemudian tersimpan di volume `trivy-cache` sehingga scan berikutnya tidak perlu mengunduh ulang.

### 2. Security gate BLOCKED karena paket base image

**Permasalahan:** Setelah database berhasil diunduh, gate berstatus `BLOCKED` dengan 11 temuan HIGH yang sudah memiliki perbaikan.

**Diagnosis:** Ringkasan `trivy-gate.txt` hanya menampilkan baris pertama setiap tabel, sehingga daftar lengkap diambil dari `trivy-image.json`. Hasilnya menunjukkan dua sumber: paket Debian `openssl`, `libssl3t64`, `openssl-provider-legacy`, dan `libzstd1` yang lebih lama dari versi patch, serta `jaraco.context` dan `wheel` yang dibawa di dalam `setuptools/_vendor` pada `/opt/venv` dan `/usr/local`. Tidak ada temuan pada Flask, gunicorn, atau kode aplikasi.

**Solusi:** Status gate tidak diubah manual. Dockerfile diperbarui: `apt-get upgrade` pada stage runtime dan penghapusan `setuptools` dari virtualenv serta Python sistem. Image dibangun ulang, container dibuat ulang, `verify-hardening.sh` dijalankan ulang (13/13 PASS), lalu scan ulang menghasilkan gate `PASS`. Image ID berubah dari `sha256:9ceb54eb...` menjadi `sha256:1e99c23d...`.

### 3. Lokasi folder lab di filesystem Windows

**Permasalahan:** Terminal WSL awalnya terbuka di `/mnt/c/Users/ASUS`.

**Diagnosis:** Pada filesystem Windows yang di-mount ke WSL, `chmod` dapat tidak berpengaruh, sehingga mode `0700` dan `0444` tidak dapat dijamin. Kontrol secret Bab 8 bergantung pada mode tersebut.

**Solusi:** Berpindah ke home WSL (`cd ~`) sebelum membuat folder lab, lalu memverifikasi lokasi dengan `pwd` (`/home/ammar/docker-lab/bab-8`) dan mode folder dengan `stat`.

---

## G. Analisis Keamanan dan Operasional

1. **Trade-off secret `0444` di direktori `0700`.** Mode ini diperlukan agar UID 10001 dan registry tanpa capability DAC dapat membaca file yang di-bind-mount. Perlindungan di host bergantung sepenuhnya pada direktori induk, dan akun root host tetap dapat membaca secret. Pendekatan ini cocok untuk laptop lab satu pengguna, tetapi tidak untuk host bersama.
2. **Push ke `localhost` bukan bukti TLS.** Docker Engine mengabaikan galat sertifikat untuk `127.0.0.0/8` dan `::1/128`. Bukti TLS yang sahih berasal dari pasangan uji `curl` dengan dan tanpa CA lab.
3. **Network tidak `internal`.** `app-net` dan `registry-net` terpisah sehingga aplikasi dan registry tidak saling menjangkau, tetapi keduanya memiliki akses jaringan keluar karena network internal tidak dapat mempublikasikan port. Pembatasan egress memerlukan kontrol di host atau platform dan dicatat sebagai *residual risk*.
4. **Security gate tidak sama dengan "bebas celah".** Gate memakai `--ignore-unfixed`, sehingga 193 temuan tanpa perbaikan tetap ada di image final. Temuan tersebut harus ditriage dan, bila diterima, didokumentasikan seperti pada Latihan 8.
5. **Hasil scan bergantung waktu.** Database Trivy diperbarui harian, sehingga image yang sama dapat memperoleh temuan baru. Karena itu versi Trivy, versi database, image ID, dan checksum laporan dicatat bersama hasil gate.
6. **`apt-get upgrade` mengurangi reproduktibilitas build.** Build pada hari berbeda dapat menghasilkan image berbeda. Hal ini diterima demi patch keamanan, dengan konsekuensi image ID harus dicatat setiap build dan scan selalu dijalankan pada image yang akan di-push.
7. **Scanner adalah bagian dari rantai pasok.** Image `aquasec/trivy` pernah dikompromikan pada Maret 2026. Trivy dipin di 0.74.0 (walaupun 0.77.0 tersedia), dijalankan read-only, dan tidak diberi Docker socket.
8. **Autentikasi registry belum mencakup otorisasi.** `htpasswd` basic auth hanya membedakan pengguna yang terautentikasi dan yang tidak; belum ada pembatasan per repository atau per aksi.
9. **Credential dan laporan sensitif.** `docker login` tanpa credential helper menyimpan credential di `~/.docker/config.json`; `trap` memastikan logout. `reports/` memuat daftar celah, SBOM, dan digest yang berguna bagi penyerang, sehingga dikecualikan dari Git.

---

## H. Rekomendasi untuk Production-like Environment

| Area | Kondisi lab | Rekomendasi |
|---|---|---|
| Base image | Tag patch `python:3.11.18-slim` + `apt-get upgrade` saat build | Pin **digest** base image, perbarui melalui proses terjadwal (misalnya Renovate/Dependabot), dan pertimbangkan image minimal atau distroless |
| Dependency | Versi dipin tanpa hash | Lock file dengan hash paket (`pip install --require-hashes`) |
| Secret | File `0444` di direktori `0700` | Secret manager atau Swarm/Kubernetes secrets dengan kontrol `uid`/`gid`/`mode`, serta rotasi berkala |
| Registry TLS | Sertifikat self-signed untuk `localhost` | CA internal dan nama DNS nyata, sehingga Engine benar-benar memvalidasi sertifikat |
| Autentikasi registry | htpasswd basic auth | Token auth dengan otorisasi per repository dan per aksi |
| Security gate | Trivy dijalankan manual | Gate otomatis di pipeline CI, ditambah kebijakan exception terdokumentasi dan bermasa berlaku |
| Integritas image | Image ID dicatat dan dicocokkan | Signing image (misalnya cosign) dan verifikasi signature saat deploy |
| Egress | Tidak dibatasi | Firewall host atau network policy untuk membatasi koneksi keluar |
| Scanner | Trivy dipin per tag | Pin digest image scanner setelah diverifikasi |

---

## I. Kesimpulan

Seluruh **16 kontrol** pada Tabel Verifikasi PASS/FAIL berhasil dibuktikan. Aplikasi berjalan sebagai UID 10001 dengan rootfs read-only, tanpa capability, dengan `NoNewPrivs` dan seccomp aktif, serta dibatasi memory, swap, CPU, dan PID. Secret dapat dibaca aplikasi melalui `/run/secrets` tanpa terekspos di environment variable maupun tertanam di image. Registry menolak akses anonim (HTTP 401) dan menolak klien tanpa CA lab (exit 60). Image yang tersimpan di registry identik dengan image yang lolos security gate (`sha256:1e99c23d...`).

Dua masalah utama muncul pada tahap rantai pasok. Pertama, tmpfs Trivy 64 MB terlalu kecil untuk database vulnerability 142,9 MiB. Kedua, security gate memblokir image karena paket OpenSSL dan zstd pada base image serta `jaraco.context` dan `wheel` di dalam `setuptools`. Keduanya didiagnosis dari pesan error dan laporan JSON, lalu diperbaiki di sumbernya, bukan dengan mengubah status gate. Pelajaran terpentingnya: security gate yang memblokir justru menunjukkan kontrol bekerja, dan "lulus gate" tidak berarti "bebas celah", karena temuan tanpa perbaikan tetap perlu dianalisis dan didokumentasikan secara sadar.
