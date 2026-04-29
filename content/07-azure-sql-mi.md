# Phase 7 — Azure SQL Managed Instance

> **Tujuan:** menguasai **MI-specific tuning**: pemilihan tier, intelligent insights, automatic tuning, monitoring.
> **Waktu:** 1 minggu.

---

## 7.1 Apa itu Managed Instance?

PaaS yang memberi **engine SQL Server hampir 100%** tapi tanpa OS — Microsoft kelola patching, backup, HA.

```mermaid
flowchart TB
    subgraph Azure
        subgraph VNet[Customer VNet]
            MI[Managed Instance<br/>SQL Engine + SQL Agent]
            MI --> DB1[(Database 1)]
            MI --> DB2[(Database 2)]
            MI --> DBn[...]
        end
    end

    App[Aplikasi] -->|Private endpoint /<br/>Public endpoint opsional| MI
```

📖 [What is Managed Instance?](https://learn.microsoft.com/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview)

---

## 7.2 Service Tier

```mermaid
flowchart LR
    Tier{Pilih tier}
    Tier --> GP[General Purpose<br/>Storage: Premium remote<br/>Latency: ~5-10 ms<br/>HA: replicate via Azure Storage]
    Tier --> BC[Business Critical<br/>Storage: Local SSD<br/>Latency: ~1-2 ms<br/>HA: Always On AG built-in<br/>+ 1 read replica gratis]
    Tier --> NG[Next-gen GP preview<br/>Premium SSD v2<br/>performa lebih baik]
```

| Aspek | GP | BC |
|---|---|---|
| Storage | Premium Page Blob | Local SSD |
| IO Latency | 5–10 ms | 1–2 ms |
| Failover | Detik (~30s) | Sub-detik |
| Read replica | Tidak | 1 free |
| Backup | Geo-redundant otomatis | Sama |
| Cost | Lebih murah | Lebih mahal (~2.7x) |
| Cocok | OLTP umum, dev/test, batch | OLTP latency-sensitive, mission critical |

💡 Mulai dari GP, **upgrade ke BC** jika butuh lower latency atau read replica.

📖 [Service tiers MI](https://learn.microsoft.com/azure/azure-sql/managed-instance/service-tiers-managed-instance-vcore)

---

## 7.3 Tuning Knobs di MI

Karena tidak ada OS, tuning fokus ke **T-SQL & engine config**.

| Knob | Status di MI | Catatan |
|---|---|---|
| `max server memory` | Auto-managed | Tidak bisa diubah (terkait tier) |
| `MAXDOP` | Bisa diatur | Default 8, sesuaikan |
| `cost threshold for parallelism` | Bisa diatur | Default 5, naikkan ke 50 |
| Trace flags | Sangat terbatas | Sebagian besar diblok |
| Resource Governor | Bisa | Limit per workload |
| Database scoped configurations | Bisa | Per database tuning |
| Query Store | **ON by default** | Tidak perlu aktifkan |
| Automatic tuning | Tersedia | FORCE_LAST_GOOD_PLAN |
| In-Memory OLTP | Hanya BC tier | Cek size limit |

```sql
-- Set MAXDOP per database
ALTER DATABASE SCOPED CONFIGURATION SET MAXDOP = 4;

-- Force last good plan automatic
ALTER DATABASE current SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON);
```

📖 [Tune apps & databases — MI](https://learn.microsoft.com/azure/azure-sql/managed-instance/performance-guidance)

---

## 7.4 Tempdb di MI

Tempdb sudah dikonfigurasi otomatis dengan multiple file per vCPU. Ukurannya tergantung tier.

⚠️ **Tempdb size limit** di tier kecil bisa jadi masalah jika query banyak spill. Cek:
```sql
SELECT * FROM tempdb.sys.database_files;
SELECT SUM(unallocated_extent_page_count) * 8 / 1024 AS free_mb
FROM tempdb.sys.dm_db_file_space_usage;
```

Solusi jika sering penuh: **scale up** ke tier dengan tempdb lebih besar atau optimasi query.

---

## 7.5 Intelligent Insights — AI-driven Detection

Otomatis mendeteksi **anomali performa** dan kasih root cause analysis (plan regression, missing index, lock waits, dll).

```mermaid
flowchart LR
    Telem[Telemetri DB] --> AI[ML Model Analyzer]
    AI --> Pattern{Pattern detected?}
    Pattern -->|ya| Insight[Insight Report:<br/>- root cause<br/>- impact<br/>- improvement suggestion]
    Pattern -->|tidak| Skip
```

Insight diakses lewat:
- Azure Portal → Intelligent Performance.
- Resource log `SQLInsights` (kirim ke Log Analytics untuk alerting).

Pola yang terdeteksi:
- New query / increased workload
- Plan regression
- Memory pressure
- Locking
- IO problem
- Tempdb contention
- Slow client (`ASYNC_NETWORK_IO`)

📖 [Intelligent Insights overview](https://learn.microsoft.com/azure/azure-sql/database/intelligent-insights-overview) · [Troubleshoot with Intelligent Insights](https://learn.microsoft.com/azure/azure-sql/database/intelligent-insights-troubleshoot-performance)

---

## 7.6 Automatic Tuning di MI

```mermaid
flowchart LR
    AT[Automatic Tuning]
    AT --> FLGP[FORCE_LAST_GOOD_PLAN ✓<br/>tersedia di MI]
    AT -.-x CI[CREATE_INDEX ❌<br/>tidak di MI - hanya di SQL DB]
    AT -.-x DI[DROP_INDEX ❌<br/>hanya di SQL DB]
```

Aktifkan FLGP — automatic plan correction untuk regresi plan:
```sql
ALTER DATABASE current
    SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON);
```

📖 [Automatic tuning — Azure SQL](https://learn.microsoft.com/azure/azure-sql/database/automatic-tuning-overview)

---

## 7.7 IQP Features di MI

Sama dengan SQL Server modern — naikkan compatibility level untuk aktifkan semua:
```sql
ALTER DATABASE MyDb SET COMPATIBILITY_LEVEL = 160;
```

Dapat: Memory Grant Feedback, Adaptive Joins, Batch Mode on Rowstore, PSP optimization, DOP feedback, CE feedback, optimized plan forcing.

📖 [IQP features for Azure SQL MI](https://learn.microsoft.com/sql/relational-databases/performance/intelligent-query-processing#iqp-features-for-azure-sql-managed-instance)

---

## 7.8 Connectivity & Latency

```mermaid
flowchart LR
    App[Aplikasi]
    App -->|Public endpoint| Pub[Public Endpoint:3342<br/>Proxy mode]
    App -->|VNet-local endpoint| Priv[VNet-local:1433<br/>Redirect default sejak Okt 2025]
    Pub & Priv --> MI[(MI Engine)]
```

- **VNet-local endpoint (default)** → koneksi dari VNet. Sejak **Oktober 2025**, **Redirect adalah default `proxyOverride`** untuk MI baru (latency rendah, hanya butuh **port 1433** open di subnet — tidak butuh range 11000–11999 seperti Azure SQL DB).
- **Public endpoint** → opsional, **selalu Proxy mode** lewat gateway port 3342 (latency lebih tinggi).
- **Connection types**: Redirect (langsung ke node MI, lebih cepat) vs Proxy (semua via gateway).

> ℹ️ Catatan: untuk **Azure SQL Database** (bukan MI), Redirect dari luar Azure butuh port **11000–11999** terbuka. Untuk **MI VNet-local**, hanya **1433**.

```sql
-- Cek connection type aktif
SELECT @@VERSION;
-- (cek di portal: Networking → Connection type)
```

📖 [Connection types overview MI](https://learn.microsoft.com/azure/azure-sql/managed-instance/connection-types-overview)

---

## 7.9 Backup & PITR

Otomatis. **Point-In-Time Restore** sampai 35 hari (configurable). LTR untuk retensi tahunan.

```mermaid
flowchart LR
    DB[(Database)] -->|otomatis| FB[Full backup mingguan]
    DB --> DiffB[Differential 12-24 jam]
    DB --> LogB[Log backup tiap 5-10 menit]
    FB & DiffB & LogB --> RAG[(RA-GRS Storage<br/>geo-redundant)]
```

Restore PITR via portal / PowerShell / T-SQL.

📖 [Automated backups MI](https://learn.microsoft.com/azure/azure-sql/managed-instance/automated-backups-overview)

---

## 7.10 Failover Group

Untuk **DR cross-region** dengan **listener endpoint** otomatis:
```mermaid
flowchart LR
    Pri[MI Primary<br/>East US] <-->|geo-replication async| Sec[MI Secondary<br/>West US]
    Listener[Failover Group Listener<br/>read-write & read-only endpoint]
    App[Aplikasi] -->|connection string<br/>pakai listener| Listener
    Listener -.-> Pri
```

Failover bisa otomatis (planned/unplanned) atau manual.

📖 [Failover groups MI](https://learn.microsoft.com/azure/azure-sql/managed-instance/failover-group-sql-mi)

---

## 7.11 Monitoring (preview snapshot — detail di Phase 9)

```mermaid
flowchart LR
    MI[(MI)] -->|metrics| AM[Azure Monitor metrics]
    MI -->|resource log| LA[Log Analytics]
    MI -->|telemetry| DW[Database Watcher<br/>preview]
    AM --> Alert[Alert rules]
    LA --> KQL[KQL queries]
```

Diagnostic settings tersedia untuk: SQLInsights, Errors, AutomaticTuning, Timeouts, Blocks, Deadlocks, ResourceUsageStats, dll.

📖 [Monitor MI dengan Azure Monitor](https://learn.microsoft.com/azure/azure-sql/managed-instance/monitoring-sql-managed-instance-azure-monitor)

---

## 🧪 Lab Phase 7

### Lab 7.1 — Deploy MI
Ikuti [quickstart Create MI](https://learn.microsoft.com/azure/azure-sql/managed-instance/instance-create-quickstart). Pilih GP 4 vCore (paling murah). ⚠️ Provisioning MI butuh 4–6 jam pertama kali — jadwalkan dengan sabar.

> 💡 Tip: untuk eksplor cepat, pakai **Azure SQL Database Free offer** atau **MI Free Configuration** (jika tersedia di subscription Anda).

### Lab 7.2 — Aktifkan Automatic Tuning
```sql
ALTER DATABASE MyDb SET AUTOMATIC_TUNING (FORCE_LAST_GOOD_PLAN = ON);
SELECT * FROM sys.database_automatic_tuning_options;
```

### Lab 7.3 — Eksplor Intelligent Insights
- Jalankan workload variabel selama beberapa hari.
- Buka Azure Portal → MI → Intelligent Performance.
- Review insight; konfigurasi diagnostic setting → Log Analytics.

### Lab 7.4 — Connection latency test
Tulis app .NET sederhana yang query ping 1000 kali. Bandingkan via private endpoint vs public endpoint.

### Lab 7.5 — Failover group
Buat secondary di region lain, gabungkan ke failover group, lakukan **planned failover**, ukur RTO.

---

## 🎯 Checklist Phase 7

- [ ] Tahu beda GP vs BC tier dan kapan pilih mana
- [ ] Bisa konfigurasi MAXDOP & database scoped config
- [ ] Bisa aktifkan FLGP automatic tuning
- [ ] Tahu pola yang dideteksi Intelligent Insights
- [ ] Tahu beda Redirect vs Proxy connection type
- [ ] Tahu cara setup PITR & Failover Group
- [ ] Pernah mengaktifkan diagnostic settings ke Log Analytics

➡️ **Lanjut ke** [Phase 8 — Azure SQL Database (PaaS)](08-azure-sql-database.md)
