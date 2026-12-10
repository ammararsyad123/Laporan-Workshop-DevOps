<div align="center">

# Laporan Praktikum 9
## Workshop DevOps — IAM, OIDC, PKCE, dan RBAC dengan Keycloak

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
- [C. Praktikum 9](#c-praktikum-9)
- [D. Hasil Verifikasi PASS/FAIL](#d-hasil-verifikasi-passfail)
- [E. Latihan Mandiri](#e-latihan-mandiri)
- [F. Permasalahan dan Solusi](#f-permasalahan-dan-solusi)
- [G. Analisis Keamanan dan Operasional](#g-analisis-keamanan-dan-operasional)
- [H. Rekomendasi untuk Production-like Environment](#h-rekomendasi-untuk-production-like-environment)
- [I. Kesimpulan](#i-kesimpulan)

---

## A. Latar Belakang

Bab 8 mengamankan container dan rantai pasok image. Bab 9 beralih ke pertanyaan berikutnya: **siapa** yang boleh mengakses aplikasi dan **apa** yang boleh ia lakukan. Tanpa layanan identitas terpusat, setiap aplikasi membuat login sendiri. Akibatnya password tersebar, kebijakan berbeda-beda, audit sulit, dan pencabutan akses tidak serentak.

Praktikum ini membangun **Keycloak 26.7.2** dengan **PostgreSQL 17.11** sebagai identity provider (IdP), lalu menghubungkannya dengan aplikasi Flask sebagai *relying party*. Empat konsep yang dipakai:

| Konsep | Fungsi | Wujud di lab |
|---|---|---|
| **IAM** | Pengelolaan identitas, sesi, dan siklus hidup akses (joiner, mover, leaver) | Keycloak dengan database persisten, realm `devsecops-lab` |
| **OAuth 2.0 / OIDC** | OAuth 2.0 menjawab "boleh mengakses apa"; OIDC menambahkan "siapa yang baru login" melalui ID token | Client `flask-app` dengan Authorization Code Flow |
| **PKCE (RFC 7636)** | Mengikat authorization code pada pembuat request, sehingga code yang dicegat tidak dapat ditukar | `code_verifier` → SHA-256 → `code_challenge` (S256), diwajibkan pada client |
| **RBAC** | Izin diberikan melalui peran, ditegakkan di resource server dengan *default deny* | Role `viewer` dan `admin`, diperiksa `@require_role` pada setiap request |

Prinsip evidence bab ini: **login yang berhasil bukan bukti kontrol akses bekerja**. Kontrol dianggap PASS bila akses sah diterima **dan** identitas, alur, redirect, serta role yang tidak sesuai kebijakan ditolak secara konsisten. Token, cookie sesi, password, dan client secret tidak boleh menjadi evidence.

Praktikum mengikuti `cheatsheets/bab-09-cs.md` dan materi slide Bab 9 dari repositori kelas.

---

## B. Lingkungan dan Arsitektur Lab

Praktikum dijalankan pada laptop Windows dengan **WSL 2** dan Docker Desktop, host `LAPTOP-A5VB9OU5`, di direktori `/home/ammar/docker-lab/bab-09`, pada 10–11 Desember 2026.

```mermaid
flowchart TD
    U["Browser (Chrome)"] -->|"HTTP 127.0.0.1:5000"| A["Flask relying party<br/>UID 10001, read-only"]
    U -->|"Login di keycloak.localhost:8080"| K["Keycloak 26.7.2<br/>realm devsecops-lab"]
    A -->|"code + code_verifier + client secret"| K
    K -->|"JDBC db:5432 (tanpa port host)"| D["PostgreSQL 17.11"]
    A -->|"role viewer/admin"| P["/viewer · /admin"]
```

| Service | Image | Port ke host | Catatan keamanan |
|---|---|---|---|
| db | `postgres:17.11-alpine3.24` | **tidak ada** | `cap_drop: ALL` + 5 capability minimum, `no-new-privileges`, 200 PID, 512 MB |
| keycloak | `quay.io/keycloak/keycloak:26.7.2` | `127.0.0.1:8080`, `127.0.0.1:9000` | `start-dev --import-realm`, `no-new-privileges`, 400 PID, 1024 MB, alias `keycloak.localhost` |
| app | `devsecops-bab09-flask:1.0` (build dari `python:3.11.16-slim`) | `127.0.0.1:5000` | UID 10001, `read_only`, tmpfs `/tmp` noexec, `cap_drop: ALL`, 100 PID, 256 MB |

| Komponen | Versi |
|---|---|
| Keycloak | 26.7.2 (Quarkus 3.33.3.1) |
| PostgreSQL | 17.11-alpine3.24 |
| Python | 3.11.16-slim |
| Flask / Authlib / Gunicorn | 3.1.3 / 1.7.2 / 26.1.0 |
| requests | 2.34.2 (ditambahkan, lihat bagian F) |

Nama `keycloak.localhost` dipakai sebagai issuer yang sama untuk browser dan container: Chrome me-resolve nama `*.localhost` ke loopback, sedangkan Docker DNS memetakannya ke service Keycloak melalui network alias.

> **Perubahan terhadap cheatsheet.** Empat berkas disesuaikan selama praktikum: `app/requirements.txt` (menambah `requests`), `compose.yaml` (menghapus `internal: true`), `realm/devsecops-lab-realm.json` (menambah protocol mapper role ke ID token), dan `scripts/negative-tests.sh` (ekspektasi uji PKCE). Alasan masing-masing dijelaskan di bagian F.

---

## C. Praktikum 9

### 1. Langkah A dan S — Direktori dan 12 Berkas

```bash
mkdir -p ~/docker-lab/bab-09/{app,realm,scripts,reports}
cd ~/docker-lab/bab-09
bash ~/buat-berkas-bab9.sh      # menulis Kotak Script 1–12 dari cheatsheet apa adanya
pwd
find . -type f | sort
```

![Direktori dan berkas](images/bab-9/01-direktori-dan-berkas.png)

> **Analisis.** Direktori lab berada di filesystem WSL (`/home/ammar/docker-lab/bab-09`), bukan `/mnt/c`. Ke-12 berkas Kotak Script dan `reports/.gitkeep` tersedia sesuai "Struktur akhir" cheatsheet. File `.env` sengaja belum ada karena dibuat secara acak pada Langkah B. Berkas terpenting adalah `realm/devsecops-lab-realm.json`, yang mendefinisikan realm, role, user, dan client OIDC **sebagai kode**, sehingga konfigurasi IdP dapat direproduksi.

### 2. Langkah B — Membuat `.env` Acak

```bash
chmod +x scripts/*.sh
./scripts/generate-env.sh
ls -l .env
sed -n 's/^\([^=]*\)=.*/\1=<REDACTED>/p' .env
```

![Generate env](images/bab-9/02-generate-env.png)

> **Analisis.** `generate-env.sh` membuat enam nilai acak 24 byte (48 karakter heksadesimal) dengan `openssl rand` untuk password database, admin server Keycloak, client secret, session secret Flask, serta password `mahasiswa1` dan `adminlab`. File dibuat dengan `umask 077` dan bermode **600** (`-rw-------`). Script menolak menimpa `.env` yang sudah ada, karena mengganti password database setelah volume terbentuk akan membuat Keycloak tidak dapat terhubung. Isi file hanya ditampilkan sebagai `<REDACTED>`.

### 3. Langkah C — Validasi Statis

```bash
./scripts/validate-lab.sh
docker compose config --services
docker compose config --images
```

![Validasi statis](images/bab-9/03-validasi-statis.png)

> **Analisis.** `validate-lab.sh` memeriksa kebijakan OIDC dan RBAC langsung pada JSON realm sebelum ada container berjalan: client confidential (`publicClient: false`), hanya Standard Flow aktif, implicit flow dan Direct Access Grant mati, `fullScopeAllowed: false`, redirect URI eksak `http://localhost:5000/callback` tanpa wildcard, PKCE `S256`, client secret berupa placeholder, serta role `mahasiswa1 = {viewer}` dan `adminlab = {viewer, admin}`. Script juga memeriksa sintaks `app.py`, `USER 10001:10001` di Dockerfile, dan validitas Compose. Tiga service dan tiga image dengan tag terpin terdeteksi.

### 4. Langkah D — Build dan Menjalankan Lab

#### 4.1 Mengunduh image

Unduhan pertama melalui WiFi (± 2,4 Mbps) gagal dua kali karena koneksi terputus, lalu berhasil melalui hotspot (± 58 Mbps). Detailnya di bagian F nomor 2.

![Pull selesai](images/bab-9/04c-pull-selesai.png)

> **Analisis.** Ketiga image berhasil diunduh: `postgres:17.11-alpine3.24` (118 MB terkompresi), `keycloak:26.7.2` (268 MB, berasal dari `quay.io`), dan `python:3.11.16-slim` (47,8 MB). `postgres:16-alpine` adalah image dari lab lain.

#### 4.2 Build dan start pertama

```bash
docker compose build --pull app
docker compose up -d
```

![Build dan up](images/bab-9/05-build-dan-up.png)

> **Analisis.** Image aplikasi dibangun, lalu Compose membuat network `iam-net`, volume `keycloak-db-data`, dan tiga container. `db` harus **Healthy** lebih dulu karena Keycloak memakai `depends_on: condition: service_healthy`. Status `Started` belum berarti siap; kesiapan dicek melalui endpoint readiness.

Start pertama menghasilkan dua masalah: port Keycloak dan aplikasi tidak terpasang ke host, dan aplikasi Flask terus restart (bagian F nomor 3 dan 4). Setelah `requests` ditambahkan dan `internal: true` dihapus, stack dijalankan ulang:

```bash
docker compose down
docker compose build app
docker compose up -d
for i in $(seq 1 60); do curl -fs http://localhost:9000/health/ready >/dev/null && echo "READY setelah $((i*3)) detik" && break; sleep 3; done
docker compose ps
curl -sS http://localhost:5000/healthz
```

![Stack ready](images/bab-9/06-stack-ready.png)

> **Analisis.** Keycloak siap dalam 9 detik dan aplikasi **healthy**. Kolom PORTS membuktikan dua kontrol infrastruktur:
> - **IAM-01:** `db` hanya menampilkan `5432/tcp` tanpa panah, artinya PostgreSQL tidak dipublikasikan ke host.
> - **IAM-02:** aplikasi `127.0.0.1:5000->5000/tcp` serta Keycloak `127.0.0.1:8080->8080/tcp` dan `127.0.0.1:9000->9000/tcp`, semuanya hanya pada loopback. Port `8443/tcp` (HTTPS bawaan image) tidak dipublikasikan.
>
> Health check aplikasi menjawab `{"status":"UP"}`.

#### 4.3 Discovery OIDC

```bash
curl -fsS http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration | python3 -c '...'
```

![OIDC discovery](images/bab-9/07-oidc-discovery.png)

> **Analisis.** Dokumen discovery adalah "kartu nama" IdP yang dibaca Authlib secara otomatis. Nilai `issuer` = `http://keycloak.localhost:8080/realms/devsecops-lab`, sama persis dengan `OIDC_ISSUER` di `compose.yaml`; bila berbeda, validasi ID token akan gagal. Endpoint `authorization`, `token`, `jwks_uri` (kunci publik untuk verifikasi signature), dan `end_session` tersedia. `code_challenge_methods_supported` berisi `plain` dan `S256`; server menerima keduanya, tetapi client `flask-app` dikunci hanya `S256` melalui atribut `pkce.code.challenge.method`.

### 5. Langkah E — Uji Login dan RBAC

Login dimulai dari aplikasi (`http://localhost:5000` → **Login**). Password diambil dari `.env` langsung ke clipboard dengan `grep ... | clip.exe`, sehingga tidak pernah tampil di layar.

![Halaman awal](images/bab-9/E1-halaman-awal.png)

![Login mahasiswa1](images/bab-9/E2-login-mahasiswa1.png)

> **Analisis.** URL halaman login memuat `response_type=code`, `client_id=flask-app`, dan `redirect_uri=http://localhost:5000/callback`, yang menandakan **Authorization Code Flow**. Password diketik di halaman Keycloak (realm `devsecops-lab`), bukan di aplikasi, sehingga aplikasi Flask tidak pernah menerima password pengguna.

Login pertama berhasil, tetapi `roles` kosong karena role tidak dimasukkan ke ID token (bagian F nomor 5). Setelah protocol mapper ditambahkan dan realm diimpor ulang:

![mahasiswa1 roles viewer](images/bab-9/E3-mahasiswa1-roles-viewer.png)

![mahasiswa1 viewer](images/bab-9/E4-mahasiswa1-viewer-200.png)

![mahasiswa1 admin](images/bab-9/E5-mahasiswa1-admin-403.png)

> **Analisis.** Sesi `mahasiswa1` hanya menyimpan claim minimum (`sub`, `preferred_username`, `email`, `roles`); token tidak disimpan di cookie. Dengan `roles: ["viewer"]`, endpoint `/viewer` menjawab `"Role viewer diterima."` (**IAM-08**), sedangkan `/admin` menjawab `{"error":"forbidden","required_role":"admin"}` dengan HTTP 403 (**IAM-09**). Ini membedakan **autentikasi berhasil** (identitas valid) dari **otorisasi berhasil** (role memenuhi kebijakan). 403 adalah hasil yang benar.

![Login adminlab](images/bab-9/E6a-login-adminlab.png)

![adminlab roles](images/bab-9/E6-adminlab-roles.png)

![adminlab viewer](images/bab-9/E7-adminlab-viewer-200.png)

![adminlab admin](images/bab-9/E8-adminlab-admin-200.png)

> **Analisis.** Setelah Logout SSO, `adminlab` login dengan `roles: ["admin", "viewer"]` dan dapat membuka kedua endpoint (**IAM-10**). Matriks akses terbukti:
>
> | Akun | Role | `/viewer` | `/admin` |
> |---|---|---|---|
> | Tanpa sesi | – | 302 → login | 302 → login |
> | `mahasiswa1` | viewer | 200 | **403** |
> | `adminlab` | viewer, admin | 200 | 200 |

#### 5.1 Logout lokal vs Logout SSO (IAM-14)

![Setelah logout lokal](images/bab-9/E10a-setelah-logout-lokal.png)

![Login ulang tanpa password](images/bab-9/E10-login-ulang-tanpa-password.png)

![Konfirmasi logout SSO](images/bab-9/E11a-logout-sso-konfirmasi.png)

![Setelah logout SSO](images/bab-9/E11b-setelah-logout-sso.png)

![Login diminta password](images/bab-9/E11-login-diminta-password.png)

> **Analisis.**
> - **Logout lokal** (`/logout`) hanya menghapus cookie sesi Flask. Saat Login diklik lagi, Keycloak masih memiliki sesi SSO aktif, sehingga `mahasiswa1` langsung masuk tanpa diminta password.
> - **Logout SSO** (`/logout-sso`, RP-Initiated Logout) mengarahkan browser ke `end_session_endpoint` Keycloak. Setelah dikonfirmasi, login berikutnya kembali meminta username dan password.
> - Keycloak meminta konfirmasi *"Do you want to log out?"* karena aplikasi tidak mengirim `id_token_hint`. Aplikasi memang tidak menyimpan token, sehingga Keycloak tidak dapat memastikan permintaan logout berasal dari pemilik sesi dan meminta konfirmasi manusia untuk mencegah logout paksa oleh situs lain.
> - Tidak satu pun dari kedua logout mencabut access token yang sudah terbit. Token bearer tetap berlaku hingga kedaluwarsa (300 detik) kecuali resource server memakai introspection (RFC 7662) atau revocation (RFC 7009).

### 6. Langkah F — Negative Test Otomatis

```bash
./scripts/negative-tests.sh | tee reports/negative-tests.txt
```

![Negative test PASS](images/bab-9/F1-negative-tests-pass.png)

> **Analisis.** Kelima pengujian negatif menolak permintaan yang tidak sesuai kebijakan (jumlah kegagalan 0):
> 1. `/viewer` dan `/admin` tanpa sesi → **302** ke login (default deny).
> 2. `redirect_uri=http://attacker.invalid/callback` → **400** dari Keycloak (**IAM-04**). Keycloak tidak boleh mengirim user ke alamat yang tidak terdaftar, sehingga error ditampilkan di halamannya sendiri.
> 3. Permintaan tanpa `code_challenge` → **302** ke `callback?error=invalid_request`, tanpa `code` (**IAM-05**). Ekspektasi awal script (400) keliru; lihat bagian F nomor 7.
> 4. `grant_type=password` → ditolak (**IAM-06**), karena Direct Access Grant dimatikan. Uji memakai user fiktif, bukan password asli.

### 7. Langkah G — Hardening dan Persistensi

```bash
docker compose exec app id
docker inspect devsecops-bab09-app-1 --format 'ReadOnly={{.HostConfig.ReadonlyRootfs}} CapDrop={{json .HostConfig.CapDrop}} Pids={{.HostConfig.PidsLimit}} Memory={{.HostConfig.Memory}}'
docker compose exec app sh -c 'touch /should-fail'
docker compose exec app sh -c 'touch /app/app.py'
docker compose exec app sh -c 'touch /tmp/allowed && test -f /tmp/allowed'
docker compose exec db psql -U keycloak -d keycloak -c 'SELECT COUNT(*) AS realm_count FROM realm;'
```

![Hardening app](images/bab-9/G1-hardening-app.png)

> **Analisis (IAM-12).** Aplikasi berjalan sebagai `uid=10001(appuser)`. `docker inspect` menunjukkan `ReadOnly=true`, `CapDrop=["ALL"]`, `Pids=100`, dan `Memory=268435456` (256 MB). Penulisan ke `/should-fail` dan ke `/app/app.py` (file milik UID 10001) sama-sama ditolak dengan `Read-only file system`. Uji kedua ditambahkan karena lebih tegas: izin tulis atas file itu dimiliki UID 10001, sehingga penolakan hanya dapat berasal dari rootfs read-only. Kernel juga memeriksa status read-only sebelum izin file, sehingga `/should-fail` pun menghasilkan galat yang sama. `/tmp` tetap dapat dipakai. Database berisi 2 realm (`master` dan `devsecops-lab`).

```bash
docker compose restart keycloak
curl -fsS http://keycloak.localhost:8080/realms/devsecops-lab/.well-known/openid-configuration
docker compose logs keycloak --since 2m | grep -iE "import|skipping"
```

![Persistensi](images/bab-9/G2-persistensi-restart.png)

> **Analisis (IAM-13).** Setelah Keycloak di-restart, ia siap kembali dalam 6 detik dan realm tetap tersedia. Log mencatat `Realm 'devsecops-lab' already exists. Import skipped` dengan strategi `IGNORE_EXISTING`: state diambil dari volume PostgreSQL, bukan diimpor ulang dari JSON. Perilaku inilah yang membuat perubahan JSON realm memerlukan pengosongan volume (bagian F nomor 5).

### 8. Langkah H — Evidence

```bash
./scripts/collect-evidence.sh
find reports -maxdepth 1 -type f -printf '%f\n' | sort
sha256sum reports/* > reports-manifest-sha256.txt
```

![Collect evidence](images/bab-9/H1-collect-evidence.png)

Script cheatsheet hanya memeriksa client secret. Pemeriksaan diperluas ke seluruh secret di `.env` dan ke pola JWT:

![Cek secret dan token](images/bab-9/H2-cek-secret-dan-token.png)

> **Analisis (IAM-11).** Dua belas berkas evidence tersimpan di `reports/` (ditambah `.gitkeep`): status dan image Compose, konfigurasi tanpa interpolasi, log service, readiness, discovery, health, hasil negative test, respons uji redirect/PKCE/direct grant, dan checksum sumber. Keenam secret di `.env` tidak ditemukan di evidence mana pun, dan tidak ada string berpola JWT (`eyJ...`). `reports/` dikecualikan dari Git; manifest checksum hanya berisi hash.

### 9. Langkah I — Cleanup

```bash
docker compose down --remove-orphans
docker compose ps
docker volume ls | grep bab09
ls reports | wc -l
```

![Cleanup](images/bab-9/I1-cleanup.png)

> **Analisis.** Container dan network dihapus, sedangkan volume `devsecops-bab09_keycloak-db-data` sengaja dipertahankan (tanpa `--volumes`) agar realm dan user tersedia untuk demo dengan `docker compose up -d`. Dua belas berkas evidence tetap utuh. File `.env` tetap disimpan karena tanpanya password database dan user tidak dapat dipulihkan. Setelah laporan dan demo selesai, cleanup penuh dilakukan dengan `docker compose down --volumes --remove-orphans` dan `docker image rm devsecops-bab09-flask:1.0`, lalu `.env` dihapus secara aman.

---

## D. Hasil Verifikasi PASS/FAIL

| ID | Kontrol | Evidence | Hasil |
|---|---|---|---|
| IAM-01 | PostgreSQL tanpa port host | `docker compose ps`: `5432/tcp` tanpa mapping | **PASS** |
| IAM-02 | Keycloak dan app hanya di loopback | `127.0.0.1:5000`, `127.0.0.1:8080`, `127.0.0.1:9000` | **PASS** |
| IAM-03 | Realm dapat direproduksi | `Realm 'devsecops-lab' imported`; diimpor ulang dari JSON setelah volume dikosongkan | **PASS** |
| IAM-04 | Redirect URI eksak | `attacker.invalid` ditolak HTTP 400 | **PASS** |
| IAM-05 | PKCE S256 diwajibkan | Tanpa challenge: 302 `error=invalid_request` tanpa `code`; dengan S256: 200 | **PASS** (ekspektasi tes dikoreksi) |
| IAM-06 | Direct Access Grant mati | `grant_type=password` ditolak | **PASS** |
| IAM-07 | State/nonce diverifikasi | Diterapkan oleh Authlib (`authorize_access_token`); belum diuji dengan callback rusak (Latihan 4) | **Tidak diuji langsung** |
| IAM-08 | Viewer berhak membaca | `mahasiswa1` → `/viewer` PASS | **PASS** |
| IAM-09 | Viewer tidak menjadi admin | `mahasiswa1` → `/admin` 403 `forbidden` | **PASS** |
| IAM-10 | Admin aplikasi memperoleh akses | `adminlab` → `/viewer` dan `/admin` PASS | **PASS** |
| IAM-11 | Token tidak menjadi evidence | 6 secret dan pola JWT tidak ditemukan di `reports/` | **PASS** |
| IAM-12 | Aplikasi diperkeras | UID 10001, `ReadOnly=true`, `CapDrop=["ALL"]`, 100 PID, 256 MB | **PASS** |
| IAM-13 | State persisten | Restart Keycloak: realm tetap ada, `Import skipped` | **PASS** |
| IAM-14 | Logout dipahami dengan tepat | Logout lokal → login otomatis; Logout SSO → diminta password lagi | **PASS** |

---

## E. Latihan Mandiri

Kedelapan latihan mandiri pada cheatsheet belum dikerjakan pada sesi ini. Latihan 4 (callback dengan `state` acak) direkomendasikan sebagai langkah berikutnya karena sekaligus menutup kontrol IAM-07 yang belum diuji secara langsung.

---

## F. Permasalahan dan Solusi

### 1. WSL tidak dapat dijalankan: `HCS_E_SERVICE_NOT_AVAILABLE`

![Error WSL](images/bab-9/00a-error-wsl.png)

**Permasalahan:** Perintah `wsl` gagal dengan *"The operation could not be started because a required feature is not installed"*, padahal WSL berjalan normal lima hari sebelumnya.

**Diagnosis:** Pemeriksaan status menunjukkan virtualisasi firmware aktif (`True`) dan fitur WSL aktif, tetapi **Virtual Machine Platform** berstatus `Disabled`. `wsl --status` mengonfirmasi penyebab yang sama.

![Diagnosa WSL](images/bab-9/00b-diagnosa-wsl.png)

**Solusi:** Mengaktifkan fitur dengan `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`, lalu me-restart laptop. Data di disk WSL (lab Bab 6–8) tidak terpengaruh; perintah destruktif seperti `wsl --unregister` sengaja tidak dipakai.

![Enable VMP](images/bab-9/00c-enable-vmp.png)

### 2. `docker compose pull` gagal: `connection timed out` / `connection reset by peer`

![Pull timeout](images/bab-9/04a-error-pull-timeout.png)

![Pull reset](images/bab-9/04b-pull-ulang-hotspot.png)

**Permasalahan:** Unduhan image gagal, pertama saat meminta token ke `auth.docker.io`, kemudian di tengah unduhan lapisan postgres 112 MB.

**Diagnosis:** Kecepatan WiFi hanya ± 2,4 Mbps dan koneksi sering terputus. Docker dapat melewati lapisan yang sudah selesai, tetapi lapisan yang terputus di tengah diulang dari awal, sehingga lapisan besar terus gagal.

**Solusi:** Berpindah ke hotspot (± 58 Mbps) dan mengunduh image satu per satu dengan perulangan otomatis (`for i in $(seq 1 20); do docker pull "$img" && break; sleep 15; done`). Ketiga image selesai dalam ± 2 menit.

### 3. Port Keycloak dan aplikasi tidak terpasang ke host

![Port tidak terpasang](images/bab-9/06a-port-tidak-terpasang.png)

**Permasalahan:** Endpoint readiness tidak pernah `READY`, dan `curl localhost:5000` gagal dengan *Couldn't connect*. Kolom PORTS hanya menampilkan `8080/tcp, 8443/tcp, 9000/tcp` tanpa `127.0.0.1:...->`.

**Diagnosis:** Network `iam-net` didefinisikan `internal: true`. Docker tidak memasang port publish untuk container yang hanya terhubung ke network internal, persis seperti yang dicatat pada revisi November 2026 cheatsheet Bab 8.

**Solusi:** Menghapus `internal: true` dari `compose.yaml` (diganti komentar penjelasan), lalu `docker compose down` dan `up -d` agar network dibuat ulang. PostgreSQL tetap tanpa port host. Konsekuensinya, container kini memiliki akses jaringan keluar; ini dicatat sebagai residual risk di bagian G.

### 4. Aplikasi Flask terus restart: `Worker failed to boot`

![Log app dan Keycloak](images/bab-9/06b-log-app-dan-keycloak.png)

**Permasalahan:** Container `app` berstatus `Restarting (3)`. Log Gunicorn hanya menampilkan `HaltServer 'Worker failed to boot.'`, sedangkan Keycloak sehat (realm terimpor, start dalam 12,28 detik).

**Diagnosis:** `app.py` direproduksi di luar container dengan versi paket yang sama, dan menghasilkan `ModuleNotFoundError: No module named 'requests'`. Integrasi `authlib.integrations.flask_client` bergantung pada library `requests`, tetapi Authlib tidak memasangnya sebagai dependency wajib dan `requirements.txt` cheatsheet tidak mencantumkannya.

**Solusi:** Menambahkan `requests==2.34.2` ke `app/requirements.txt` dan membangun ulang image. Setelah itu aplikasi healthy.

![Fix requests dan network](images/bab-9/06c-fix-requests-dan-network.png)

### 5. Login berhasil, tetapi `roles` kosong

![Roles kosong](images/bab-9/E3a-mahasiswa1-roles-kosong.png)

**Permasalahan:** `mahasiswa1` berhasil login, tetapi sesi menampilkan `"roles": []`, sehingga RBAC tidak dapat diuji (viewer pun akan ditolak di `/viewer`).

**Diagnosis:** `app.py` membaca role dari `token["userinfo"]`, yaitu claim **ID token** yang sudah divalidasi Authlib. Mapper bawaan client scope `roles` di Keycloak hanya memasukkan `realm_access.roles` ke **access token**, tidak ke ID token. Ini sesuai gejala di tabel troubleshooting cheatsheet: *"Role tidak muncul pada aplikasi"*.

**Solusi:** Menambahkan protocol mapper `oidc-usermodel-realm-role-mapper` pada client `flask-app` di JSON realm, dengan `claim.name = realm_access.roles` dan `id.token.claim = true`. Perubahan dilakukan pada kode realm, bukan lewat klik di Admin Console, sehingga tetap reproducible. Karena import memakai strategi `IGNORE_EXISTING`, volume database dikosongkan dengan `docker compose down -v` (data lab hanya hasil import), lalu realm diimpor ulang. `validate-lab.sh` tetap PASS.

![Tambah mapper](images/bab-9/08a-tambah-mapper.png)

![Validasi mapper](images/bab-9/08b-validasi-mapper.png)

![Reset dan reimport](images/bab-9/08c-reset-dan-reimport.png)

### 6. Login gagal karena kesalahan operasional

![Password salah](images/bab-9/E2b-login-gagal-password-salah.png)

![Salah realm](images/bab-9/E2c-salah-masuk-admin-console-master.png)

**Permasalahan:** Dua kali muncul *"Invalid username or password"*.

**Diagnosis:**
1. Password disalin ke clipboard dengan `clip.exe`, tetapi screenshot (Snipping Tool) yang diambil sebelum menempel menimpa isi clipboard, sehingga yang terisi adalah teks lain.
2. Membuka `keycloak.localhost:8080` secara langsung mengarahkan ke **Admin Console** realm `master` (`client_id=security-admin-console`). User `mahasiswa1` hanya ada di realm `devsecops-lab`.

**Solusi:** Menempel password segera setelah menyalin, tanpa screenshot di antaranya, dan selalu memulai login dari aplikasi (`localhost:5000` → Login). Kedua kejadian juga menjadi bukti negatif: Keycloak menolak kredensial yang salah, dan akun aplikasi terpisah dari akun administrasi server (`adminlab ≠ kcadmin`).

### 7. Negative test PKCE gagal: HTTP 302, bukan 400

![PKCE FAIL](images/bab-9/F1a-negative-test-pkce-fail.png)

**Permasalahan:** `negative-tests.sh` melaporkan `FAIL: permintaan tanpa PKCE menghasilkan HTTP 302` karena mengharapkan 400.

**Diagnosis:** Sebelum mengubah apa pun, respons diperiksa langsung:

![Bukti PKCE](images/bab-9/F1b-bukti-pkce-302-vs-200.png)

Tanpa PKCE, Keycloak menjawab **302** ke `http://localhost:5000/callback?error=invalid_request&error_description=Missing parameter: code_challenge_method&iss=...`, tanpa `code`. Dengan `code_challenge_method=S256`, jawabannya **200** (halaman login). Ini sesuai RFC 6749 §4.1.2.1: bila `redirect_uri` sah, error parameter dikembalikan melalui redirect ke client, sedangkan 400 hanya untuk `redirect_uri` atau `client_id` yang tidak sah. Kontrol PKCE bekerja; ekspektasi tes yang keliru. Slide 30 materi Bab 9 pun menulis hasilnya dengan nada ragu (*"cheatsheet: HTTP 400"*).

**Solusi:** Memperbarui uji PKCE agar PASS hanya bila responsnya 400, **atau** 302 yang membawa `error=invalid_request` dan tidak membawa `code=`. Redirect yang membawa `code` tetap FAIL. Logika ini diuji untuk keempat kemungkinan respons sebelum diterapkan, dan hasil akhirnya 5/5 PASS.

---

## G. Analisis Keamanan dan Operasional

1. **PKCE tidak menggantikan redirect URI eksak.** PKCE mengikat code pada pembuat request; redirect URI membatasi ke mana respons dikirim. Uji F menunjukkan keduanya ditegakkan secara terpisah: redirect penyerang ditolak 400, permintaan tanpa PKCE ditolak dengan error.
2. **Server mendukung `plain`, client diwajibkan `S256`.** Discovery menampilkan `['plain', 'S256']`. Tanpa atribut `pkce.code.challenge.method=S256` pada client, aplikasi dapat jatuh ke metode `plain` yang mengirim verifier tanpa hash.
3. **ID token vs access token.** ID token ditujukan untuk client sebagai bukti autentikasi, access token untuk API. Lab ini memasukkan role ke ID token agar aplikasi monolitik dapat menegakkan RBAC dari claim yang sudah divalidasi. Pada arsitektur dengan API terpisah, role sebaiknya dibaca resource server dari access token yang divalidasi (signature, `iss`, `aud`, `exp`).
4. **RBAC ditegakkan di resource server.** Keycloak menerbitkan role, tetapi `@require_role` di Flask yang memutuskan per request. Menyembunyikan menu Admin bukan kontrol.
5. **Logout berlapis.** Hapus cookie ≠ akhiri sesi SSO ≠ cabut token. Terbukti pada uji IAM-14: logout lokal meninggalkan sesi SSO aktif. Access token tetap valid hingga 300 detik.
6. **Network tidak lagi internal (residual risk).** Penghapusan `internal: true` diperlukan agar port loopback dapat dipublikasikan, tetapi membuat ketiga container memiliki egress. PostgreSQL tetap tanpa port host. Pembatasan egress memerlukan kontrol host atau platform, atau pemisahan network: database pada network internal, Keycloak dan aplikasi pada network yang dipublikasikan.
7. **Dependency implisit.** `requests` tidak tercantum walaupun dibutuhkan. Validasi statis (`py_compile`) lolos karena hanya memeriksa sintaks, bukan import. Uji import di dalam image atau lock file lengkap akan mendeteksinya lebih awal.
8. **Realm import ≠ backup dan ≠ migrasi.** `IGNORE_EXISTING` membuat perubahan JSON diabaikan bila realm sudah ada. Lingkungan nyata memerlukan migrasi terkontrol melalui Admin API atau alat konfigurasi, serta backup terenkripsi database.
9. **Kerahasiaan saat bekerja.** Password diambil ke clipboard tanpa ditampilkan, dan evidence diperiksa terhadap seluruh secret. Namun `curl --user` pada uji direct grant dan password di argumen proses tetap dapat terlihat sesaat di daftar proses; ini dapat diterima hanya di laptop lab satu pengguna.
10. **`start-dev` sengaja tidak aman untuk produksi.** HTTP, cookie `Secure=False`, dan cache dinamis memudahkan eksplorasi lokal, tetapi tidak memenuhi kontrol produksi.

---

## H. Rekomendasi untuk Production-like Environment

| Aspek | Lab Bab 9 | Rekomendasi |
|---|---|---|
| Mode Keycloak | `start-dev` | `start` dengan build teroptimasi dan konfigurasi terkunci |
| Transport | HTTP loopback, cookie `Secure=False` | TLS di reverse proxy, hostname publik tervalidasi, cookie `Secure=True` |
| Secret | `.env` lokal mode 600 | Secret manager dan rotasi berkala |
| Ketersediaan | Satu instance | High availability, minimal dua instance dengan cache terdistribusi |
| Data | Volume Docker lokal | Backup terenkripsi dan uji restore yang kompatibel dengan versi |
| Konfigurasi realm | Import JSON saat start | Migrasi terkontrol (Admin API atau alat konfigurasi) dengan review |
| Network | Satu network non-internal | Database di network internal; egress dibatasi |
| Dependency | Versi dipin tanpa hash | Lock file lengkap dengan hash dan uji import di pipeline |
| Logout | RP-Initiated tanpa `id_token_hint` | Kirim `id_token_hint` dari penyimpanan server-side; pertimbangkan back-channel logout |
| Observabilitas | Port 9000 di loopback | Management interface tertutup, metrics, dan audit events terpusat |

---

## I. Kesimpulan

Keycloak 26.7.2 dan PostgreSQL 17.11 berhasil dijalankan sebagai identity provider, dan aplikasi Flask berhasil diintegrasikan melalui Authorization Code Flow dengan PKCE S256. Tiga belas dari empat belas kontrol pada Tabel Verifikasi terbukti PASS. Matriks RBAC berjalan sesuai rancangan: `mahasiswa1` diizinkan di `/viewer` dan ditolak 403 di `/admin`, sedangkan `adminlab` diizinkan di keduanya. Negative test menolak akses tanpa sesi, redirect URI penyerang, permintaan tanpa PKCE, dan password grant. State realm bertahan setelah restart, dan evidence bebas dari secret maupun token. Kontrol IAM-07 (state/nonce) diterapkan oleh Authlib tetapi belum diuji langsung.

Tujuh masalah nyata ditemukan dan diselesaikan dari akar penyebabnya: fitur Virtual Machine Platform yang nonaktif, koneksi internet yang tidak stabil, `internal: true` yang mencegah port publish, dependency `requests` yang tidak tercantum, role yang tidak masuk ke ID token, kesalahan operasional saat login, dan ekspektasi negative test yang tidak sesuai spesifikasi OAuth. Pelajaran terpentingnya: login yang berhasil belum membuktikan kontrol akses bekerja, dan tes yang gagal belum tentu berarti kontrolnya gagal. Keduanya harus dibuktikan dengan memeriksa respons yang sebenarnya.
