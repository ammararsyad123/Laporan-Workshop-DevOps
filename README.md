# Laporan Praktikum Workshop DevOps

Kumpulan laporan praktikum mata kuliah **Workshop DevOps** (DevSecOps) — Politeknik Elektronika Negeri Surabaya.

**Penyusun:** Andi Muhammad Ammar Arsyad (3124600036) — Kelompok 1, bersama Daffi' Achmad Wijayanto (3124600047) dan Yusuf Ramadhani Arianto (3124600056)
**Dosen Pengampu:** Dr. Ferry Astika Saputra, S.T., M.Sc.

## Daftar Laporan

| Laporan | Topik | Penyusun |
|---|---|---|
| [Bab 1–3](laporan-bab-1-3.md) | Pengantar DevSecOps, Docker Engine dan image, Docker Compose multi-container | Kelompok 1 |
| [Bab 4](laporan-bab-4.md) | Web service, reverse proxy Nginx, dan TLS | Kelompok 1 |
| [Bab 5](laporan-bab-5.md) | PostgreSQL dalam container: volume, init script, backup, dan restore | Kelompok 1 |
| [Bab 6](laporan-bab-6.md) | Centralized logging dengan Fluent Bit dan PostgreSQL | Kelompok 1 |
| [Bab 7](laporan-bab-7.md) | Monitoring resource dengan Prometheus, cAdvisor, Node Exporter, dan Grafana | Mandiri |
| [Skenario PMB](laporan-pmb.md) | Investigasi insiden dan resilience logging pada Portal PMB | Mandiri |
| [Bab 8](laporan-bab-8.md) | Hardening container, secret, Trivy, dan private registry | Mandiri |
| [Bab 9](laporan-bab-9.md) | IAM, OIDC, PKCE, dan RBAC dengan Keycloak | Mandiri |

## Catatan Belajar

Penjelasan per langkah dengan screenshot beranotasi (kotak merah bernomor), kalimat demo, dan kamus istilah.

| Catatan | Topik |
|---|---|
| [Catatan Bab 8](catatan-bab-8.md) | Hardening container, secret, Trivy, dan private registry |
| [Catatan Bab 9](catatan-bab-9.md) | IAM, OIDC, PKCE, dan RBAC dengan Keycloak |

## Struktur Repository

```text
.
├── README.md
├── laporan-bab-1-3.md
├── laporan-bab-4.md
├── laporan-bab-5.md
├── laporan-bab-6.md
├── laporan-bab-7.md
├── laporan-pmb.md
├── laporan-bab-8.md
├── laporan-bab-9.md
├── catatan-bab-8.md
├── catatan-bab-9.md
├── evidence/
│   └── pmb/            # keluaran query investigasi (teks)
└── images/
    ├── logo-pens.png
    ├── bab-1-3/
    ├── bab-4/
    ├── bab-5/
    ├── bab-6/
    ├── bab-7/
    ├── bab-8/
    │   └── catatan/    # versi beranotasi untuk catatan
    ├── bab-9/
    │   └── catatan/
    └── pmb/
```

## Catatan

- Seluruh akun, password, dan data pada screenshot adalah **kredensial sintetis lab** yang hanya berlaku di laptop/VM praktikum. Repository ini sebaiknya tetap **Private**.
- File `.env`, folder `secrets/`, kunci registry, `reports/` hasil lab, dan dump database tidak disertakan.
- Mulai Bab 8, nilai secret, password, dan token **tidak pernah ditampilkan** di screenshot maupun laporan; isi `.env` hanya ditampilkan sebagai `<REDACTED>`.
- Setiap gambar disertai analisis dalam blok kutipan **Analisis**.
