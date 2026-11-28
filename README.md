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
├── evidence/
│   └── pmb/            # keluaran query investigasi (teks)
└── images/
    ├── logo-pens.png
    ├── bab-1-3/
    ├── bab-4/
    ├── bab-5/
    ├── bab-6/
    ├── bab-7/
    └── pmb/
```

## Catatan

- Seluruh akun, password, dan data pada screenshot adalah **kredensial sintetis lab** yang hanya berlaku di laptop/VM praktikum. Repository ini sebaiknya tetap **Private**.
- File `.env` dan dump database tidak disertakan.
- Setiap gambar disertai analisis dalam blok kutipan **Analisis**.
