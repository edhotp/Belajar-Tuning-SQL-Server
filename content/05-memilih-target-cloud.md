# Phase 5 — Memilih Target Cloud yang Tepat

> **Tujuan:** memahami **3 opsi** Azure SQL dan kapan pakai yang mana — sebelum belajar tuning per platform.
> **Waktu:** 3–5 hari (lebih banyak diskusi/keputusan, sedikit hands-on).

---

## 5.1 Tiga Opsi Utama

```mermaid
flowchart TB
    AS[Azure SQL Family]
    AS --> VM[SQL Server on Azure VM<br/>IaaS]
    AS --> MI[Azure SQL Managed Instance<br/>PaaS - instance]
    AS --> DB[Azure SQL Database<br/>PaaS - per database]

    VM --- VMNote[Anda kelola: OS, SQL, patch, backup<br/>Microsoft kelola: hardware, hypervisor]
    MI --- MINote[Anda kelola: database & objek<br/>Microsoft kelola: OS, engine, patching, backup]
    DB --- DBNote[Anda kelola: database & objek<br/>Microsoft kelola: SEMUA infra<br/>+ scale-out / serverless / Hyperscale]
```

---

## 5.2 Tabel Perbandingan Cepat

| Aspek | SQL on Azure VM | SQL Managed Instance | Azure SQL Database |
|---|---|---|---|
| **Tipe** | IaaS | PaaS (instance level) | PaaS (database level) |
| **Akses OS** | ✅ Penuh | ❌ | ❌ |
| **Versi SQL** | Pilih bebas (2012–2025) | Selalu evergreen | Selalu evergreen |
| **SQL Agent** | ✅ | ✅ | ❌ (pakai Elastic Jobs / Logic Apps) |
| **Cross-DB query / Linked Server** | ✅ | ✅ (terbatas) | ❌ (pakai elastic query) |
| **CLR** | ✅ | ✅ (SAFE only) | ❌ |
| **Service Broker** | ✅ | ✅ | ❌ |
| **Database Mail** | ✅ | ✅ | ❌ |
| **Patching** | Manual / IaaS Agent | Otomatis | Otomatis |
| **Backup** | Manual / IaaS Agent | Otomatis (PITR) | Otomatis (PITR) |
| **HA built-in** | Anda setup (AG/FCI) | Built-in | Built-in |
| **Scale up** | Resize VM | Change tier | Change tier (sub-detik di Hyperscale) |
| **Scale out (read)** | Always On secondary | Read replica (Business Critical) | Read replica / Hyperscale named replica |
| **Auto-pause** | ❌ | ❌ | ✅ (Serverless) |
| **Hyperscale** | ❌ | ❌ | ✅ (sampai 128 TB) |
| **Migrasi paling mudah dari on-prem** | ⭐⭐⭐ (lift & shift backup) | ⭐⭐ (link feature, DMS) | ⭐ (perlu re-arsitektur) |
| **Biaya** | Bayar VM + license SQL | Bayar tier MI | Paling fleksibel (DTU/vCore/serverless) |

📖 [What is Azure SQL?](https://learn.microsoft.com/azure/azure-sql/azure-sql-iaas-vs-paas-what-is-overview)

---

## 5.3 Decision Tree

```mermaid
flowchart TB
    Start[Workload SQL Server baru/migrasi] --> Q1{Butuh full SQL Server feature?<br/>cross-DB query, Agent,<br/>CLR, Service Broker}
    Q1 -->|YA, dan butuh kontrol OS| VM[SQL on Azure VM]
    Q1 -->|YA, tidak butuh OS access| MI[Azure SQL MI]
    Q1 -->|TIDAK, single DB modern app| Q2{Workload pattern?}

    Q2 -->|Variabel, sering idle| Serv[Azure SQL DB Serverless]
    Q2 -->|Predictable steady| Prov[Azure SQL DB Provisioned]
    Q2 -->|Sangat besar > 4TB / butuh fast scale| HS[Azure SQL DB Hyperscale]
    Q2 -->|Banyak DB kecil| EP[Azure SQL DB Elastic Pool]
```

---

## 5.4 Kapan Pilih SQL Server on Azure VM (IaaS)

✅ **Pilih VM jika**:
- Butuh **akses OS penuh** (custom CLR unsafe, third-party agent, encrypted file system).
- Butuh **versi SQL spesifik** (cth SQL 2014 untuk app legacy).
- Butuh **fitur instance-level** yang belum ada di MI (sangat sedikit sekarang).
- Migrasi cepat **lift & shift** (restore .bak ke VM = paling sederhana).
- Butuh kontrol patching window ekstrem.
- Workload **HPC / Always On AG kompleks** lintas region custom.

❌ **Hindari VM jika**:
- Anda tidak mau urus OS, patching, antivirus, backup.
- Aplikasi modern yang butuh elastisitas cepat.

📖 [Overview: SQL Server on Azure VM](https://learn.microsoft.com/azure/azure-sql/virtual-machines/windows/sql-server-on-azure-vm-iaas-what-is-overview)

---

## 5.5 Kapan Pilih Azure SQL Managed Instance

✅ **Pilih MI jika**:
- Migrasi dari SQL Server **on-prem** dengan **minimal code change**.
- Aplikasi pakai **cross-DB query**, **SQL Agent**, **CLR (safe)**, **Service Broker**, **Database Mail**.
- Butuh **isolasi VNet** (MI selalu di VNet Anda).
- Mau enjoy fitur PaaS (auto patching, auto backup, AI tuning) tanpa re-arsitektur.

❌ **Hindari MI jika**:
- Cuma 1 database kecil → biaya MI overkill (minimum 4 vCore).
- Butuh Hyperscale > 16 TB.

### Service Tier MI
- **General Purpose (GP)** — storage Azure Premium, ideal mayoritas workload.
- **Business Critical (BC)** — local SSD, AG built-in, 1 read replica gratis, latency rendah.
- **Next-gen GP** — preview, performa lebih baik.

📖 [What is Azure SQL Managed Instance?](https://learn.microsoft.com/azure/azure-sql/managed-instance/sql-managed-instance-paas-overview)

---

## 5.6 Kapan Pilih Azure SQL Database (PaaS)

✅ **Pilih SQL DB jika**:
- App modern, **single database** atau **multi-tenant**.
- Butuh **scale otomatis** (Serverless auto-pause/resume).
- Butuh database **sangat besar** (Hyperscale sampai 128 TB).
- Butuh **deploy cepat** dengan manajemen minimal.

### Service Model

```mermaid
flowchart LR
    SD[Azure SQL Database]
    SD --> Single[Single Database]
    SD --> EP[Elastic Pool<br/>banyak DB share resource]
    SD --> HS[Hyperscale<br/>arsitektur baru]

    Single --> P[Provisioned<br/>vCore tetap]
    Single --> SL[Serverless<br/>auto-pause/scale]
    Single --> DTU[DTU model<br/>legacy, simpler billing]
```

### Tier Singkat
- **Basic / Standard / Premium (DTU)** — bundle CPU+IO+memory, simpler.
- **General Purpose (vCore)** — granular, storage remote.
- **Business Critical (vCore)** — local SSD, in-memory OLTP, read replica.
- **Hyperscale** — page server, auto-grow, scale read replicas.
- **Serverless** — auto-pause saat idle (bayar storage saja).

📖 [Azure SQL Database service tiers](https://learn.microsoft.com/azure/azure-sql/database/service-tiers-sql-database-vcore) · [Hyperscale architecture](https://learn.microsoft.com/azure/azure-sql/database/hyperscale-architecture) · [Serverless overview](https://learn.microsoft.com/azure/azure-sql/database/serverless-tier-overview)

---

## 5.7 Implikasi Tuning per Target

```mermaid
flowchart TB
    subgraph VM[SQL on VM]
        VM1[OS tuning: power plan, disk caching]
        VM2[SQL config: memory, MAXDOP, instant file init]
        VM3[Storage: ephemeral SSD untuk tempdb]
    end

    subgraph MI[Managed Instance]
        MI1[Tier sizing - GP vs BC]
        MI2[Tempdb resource pool tetap]
        MI3[File count untuk performa]
    end

    subgraph DB[SQL Database]
        DB1[Pilih tier & vCore tepat]
        DB2[Automatic Tuning aktifkan]
        DB3[Hyperscale: tambah named replica]
    end
```

**Yang berlaku di SEMUA**: index, statistics, Query Store, plan, wait stats, T-SQL anti-pattern. Phase 0–4 berlaku universal. Phase 6–8 hanya tambah **knob spesifik platform**.

---

## 5.8 Cost Awareness

- **Azure SQL DB Serverless** — bagus untuk dev/test atau workload bursty (auto-pause saat idle).
- **Azure SQL Database Free Offer** — 100k vCore-seconds + 32 GB / bulan gratis selamanya.
- **Reserved Capacity (1 atau 3 tahun)** — diskon 30–55% untuk workload steady.
- **Azure Hybrid Benefit** — pakai license SQL Server + SA on-prem → diskon di MI/VM.
- **Dev/Test pricing** — diskon di subscription Visual Studio.

📖 [Cost optimization — Azure SQL DB (WAF)](https://learn.microsoft.com/azure/well-architected/service-guides/azure-sql-database) · [Cost optimization — MI (WAF)](https://learn.microsoft.com/azure/well-architected/service-guides/azure-sql-managed-instance) · [Free offer](https://learn.microsoft.com/azure/azure-sql/database/free-offer)

---

## 5.9 Migration Path

```mermaid
flowchart LR
    OnPrem[SQL Server on-prem]
    OnPrem -->|DMA assessment| Choose{Pilih target}

    Choose --> ToVM[ke Azure VM<br/>cara: backup-restore<br/>via Azure Blob URL]
    Choose --> ToMI[ke Managed Instance<br/>cara: Link feature<br/>atau DMS]
    Choose --> ToDB[ke SQL Database<br/>cara: DMS<br/>atau BACPAC]
```

📖 [Compare SQL migration tools](https://learn.microsoft.com/sql/sql-server/migrate/compare-sql-migration-tools) · [Migration overview](https://learn.microsoft.com/data-migration/sql-server/database/overview)

---

## 🧪 Lab Phase 5

### Lab 5.1 — Decision exercise
Tulis di kertas (atau dokumen): untuk 3 skenario aplikasi, jelaskan target Azure SQL mana yang Anda pilih dan **kenapa**:
1. App legacy ERP pakai linked server ke 5 database lain + SQL Agent jobs.
2. SaaS multi-tenant baru, 200 customer, masing-masing 1 database kecil.
3. Aplikasi mobile dengan trafik tidak menentu (sering 0 user di malam hari).

### Lab 5.2 — DMA assessment
Install [Data Migration Assistant](https://learn.microsoft.com/sql/dma/dma-overview), assess salah satu database lokal Anda terhadap target SQL DB & MI. Review issue.

### Lab 5.3 — Pricing calculator
Buka [Azure pricing calculator](https://azure.microsoft.com/pricing/calculator/) — bandingkan biaya untuk:
- VM D8s_v5 + SQL Standard license
- MI GP 8 vCore
- SQL DB GP 8 vCore

---

## 🎯 Checklist Phase 5

- [ ] Hapal 3 tipe Azure SQL & perbedaannya
- [ ] Bisa rekomendasikan target untuk 3 skenario berbeda
- [ ] Tahu fitur SQL yang tidak ada di SQL DB / MI
- [ ] Tahu opsi cost optimization (Reserved, AHB, Free offer)
- [ ] Pernah jalankan DMA

➡️ **Lanjut ke** [Phase 6 — SQL Server on Azure VM](06-sql-on-azure-vm.md)
