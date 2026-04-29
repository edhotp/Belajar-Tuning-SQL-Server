# Materi Belajar — Troubleshoot & Fine-Tuning SQL Server

Folder ini berisi **materi lengkap per phase**. Ditulis untuk **pemula** dengan analogi sederhana, contoh kode siap-coba, dan **mermaid diagram** untuk konsep visual.

> Sumber referensi utama: [Microsoft Learn](https://learn.microsoft.com/sql/) (link disertakan di tiap bagian).
>
> ⚠️ Lihat [DISCLAIMER](../README.md#%EF%B8%8F-disclaimer) di README utama sebelum menjalankan contoh kode di environment produksi.

## Daftar Isi

| # | Phase | File | Topik Utama |
|---|---|---|---|
| 0 | Fundamental Pemula | [00-fundamental.md](00-fundamental.md) | RDBMS, ACID, schema, PK/FK, T-SQL dasar, isolation level, wait stats, DMV |
| 1 | Arsitektur SQL Server Engine | [01-arsitektur-engine.md](01-arsitektur-engine.md) | Buffer pool, plan cache, optimizer, storage engine, transaction log |
| 2 | Indexing & Statistics | [02-indexing-statistics.md](02-indexing-statistics.md) | Clustered/nonclustered, covering index, lookup, statistik, fragmentasi |
| 3 | Tools: Query Store, DMV, XEvents | [03-tools.md](03-tools.md) | Query Store, top DMV, Extended Events, deadlock graph |
| 4 | Tuning Methodology | [04-tuning-methodology.md](04-tuning-methodology.md) | Playbook 8 langkah, parameter sniffing, tempdb, IQP, IO/CPU/memory |
| 5 | Memilih Target Cloud | [05-memilih-target-cloud.md](05-memilih-target-cloud.md) | VM vs MI vs Database, decision tree |
| 6 | SQL Server on Azure VM | [06-sql-on-azure-vm.md](06-sql-on-azure-vm.md) | VM size, storage, IaaS Agent, best practices assessment |
| 7 | Azure SQL Managed Instance | [07-azure-sql-mi.md](07-azure-sql-mi.md) | Service tier, Intelligent Insights, automatic tuning |
| 8 | Azure SQL Database (PaaS) | [08-azure-sql-database.md](08-azure-sql-database.md) | Service tier, Hyperscale, Serverless, automatic tuning, QPI |
| 9 | Monitoring End-to-End | [09-monitoring.md](09-monitoring.md) | Azure Monitor, Database Watcher, KQL, alert |
| 10 | Capstone Projects | [10-capstone.md](10-capstone.md) | 3 project akhir end-to-end |

## Cara Belajar

```mermaid
flowchart LR
    A[Baca konsep] --> B[Lihat diagram]
    B --> C[Coba contoh kode]
    C --> D[Kerjakan lab]
    D --> E[Catat insight]
    E --> F[Lanjut phase berikutnya]
    F -.->|jika ragu| A
```

1. **Baca konsep** dulu sampai paham *kenapa*-nya.
2. **Praktekkan setiap snippet kode** di lingkungan lokal.
3. **Kerjakan lab** di akhir tiap phase.
4. **Tulis catatan pribadi** — runbook hasil pengalaman Anda lebih berharga dari sekedar membaca.

## Konvensi

- 📖 = bahan baca utama
- 🧪 = lab/percobaan
- ⚠️ = peringatan / common mistake
- 💡 = tips
- 🎯 = checklist kompetensi

## Prasyarat Minimal

- Sudah install SQL Server Developer Edition (gratis) — [Install Windows](https://learn.microsoft.com/sql/database-engine/install-windows/install-sql-server) · [Linux](https://learn.microsoft.com/sql/linux/sql-server-linux-setup) · [Docker](https://learn.microsoft.com/sql/linux/quickstart-install-connect-docker)
- Sudah install **SSMS** (Windows) atau **VS Code + MSSQL extension** (cross-platform) — [SSMS download](https://learn.microsoft.com/sql/ssms/download-sql-server-management-studio-ssms) · [MSSQL ext untuk VS Code](https://learn.microsoft.com/sql/tools/visual-studio-code-extensions/mssql/mssql-extension-visual-studio-code) · *(Azure Data Studio retired Feb 2026)*
- Sample database **AdventureWorks** dan **WideWorldImporters** — [AdventureWorks install](https://learn.microsoft.com/sql/samples/adventureworks-install-configure)

Mulai dari [Phase 0 — Fundamental](00-fundamental.md). Selamat belajar! 🚀
