# Phase 6 — SQL Server on Azure VM (IaaS)

> **Tujuan:** mengkonfigurasi & tuning SQL Server di Azure VM dengan benar (banyak knob baru karena masih IaaS).
> **Waktu:** 1 minggu.

---

## 6.1 Anatomy SQL Server on Azure VM

```mermaid
flowchart TB
    subgraph Azure[Azure Region]
        VM[Azure VM<br/>Windows/Linux]
        VM --> OS[OS]
        OS --> SQL[SQL Server]
        SQL --> Files[(Data + Log + tempdb)]

        Files --> OS_Disk[OS Disk<br/>Premium SSD]
        Files --> Data_Disk[Data Disks<br/>Premium SSD v2 / Ultra]
        Files --> Temp[Temp Drive D:<br/>Local NVMe<br/>untuk tempdb]
    end

    Ext[SQL IaaS Agent extension<br/>auto backup, patching,<br/>BPA, license]
    Ext -.->|kelola| SQL
```

📖 [Overview SQL Server on Azure VM](https://learn.microsoft.com/azure/azure-sql/virtual-machines/windows/sql-server-on-azure-vm-iaas-what-is-overview) · [Best practices checklist](https://learn.microsoft.com/azure/azure-sql/virtual-machines/windows/performance-guidelines-best-practices-checklist)

---

## 6.2 VM Size — Pilih Series yang Tepat

```mermaid
flowchart LR
    Workload{Workload type?}
    Workload -->|OLTP umum| Eb[Ebdsv5 / Ebsv5<br/>memory-to-vCPU 8:1<br/>high IOPS]
    Workload -->|Memory-intensive OLTP| M[M-series / Mbdsv3<br/>sampai 12 TB RAM]
    Workload -->|Mixed / web tier| Ds[Dsv5 / Dasv5<br/>memory-to-vCPU 4:1]
```

### Rule of Thumb
- **Ebdsv5 / Ebsv5** → default pilihan untuk SQL Server (rasio memory-to-vCPU 8:1, high disk throughput).
- **M-series / Mbdsv3** → SAP HANA-class workloads, OLAP besar.
- **DCsv3** → confidential computing.
- Hindari **Burstable (B-series)** untuk produksi (CPU credit habis = lambat).

📖 [VM size best practices](https://learn.microsoft.com/azure/azure-sql/virtual-machines/windows/performance-guidelines-best-practices-vm-size)

---

## 6.3 Storage — Tombol Performa #1

```mermaid
flowchart TB
    DiskTypes[Azure Disk Types]
    DiskTypes --> Std[Standard HDD ❌ jangan untuk SQL]
    DiskTypes --> StdSSD[Standard SSD ❌ jangan]
    DiskTypes --> Premv1[Premium SSD ✓ baseline]
    DiskTypes --> Premv2[Premium SSD v2 ⭐ recommended]
    DiskTypes --> Ultra[Ultra Disk ⭐⭐ extreme IOPS/throughput]
```

### Layout Recommended

| File | Disk | Caching |
|---|---|---|
| OS | Premium SSD | Read/Write (default) |
| Data files (.mdf/.ndf) | Premium SSD v2 atau Ultra | **Read-only** |
| Log file (.ldf) | Premium SSD v2 / Ultra | **None** |
| **tempdb** | **Local temp drive (D:)** ephemeral | n/a (ephemeral) |
| Backup | Standard SSD atau ke Azure Blob URL | None |

⚠️ **Caching**:
- Data **Read-only** → hits cache di host RAM (gratis).
- Log **None** → write-back cache bisa korupsi log saat host crash.
- tempdb di local SSD → terbaru SQL VM image otomatis kasih opsi ini.

### Pertimbangan Lain
- **Disk striping**: gabungkan beberapa disk via Storage Spaces untuk throughput lebih tinggi (kurang relevan dengan Premium SSD v2 yang bisa scale per disk).
- **Trace flag 1117** (semua file dalam filegroup tumbuh bersama saat satu autogrow) & **1118** (uniform-extent allocation, hindari mixed extent) — sudah **default untuk tempdb di SQL 2016+**, tidak perlu di-set manual.

📖 [Storage best practices](https://learn.microsoft.com/azure/azure-sql/virtual-machines/windows/performance-guidelines-best-practices-storage) · [Configure storage for SQL Server VMs](https://learn.microsoft.com/azure/azure-sql/virtual-machines/windows/storage-configuration)

---

## 6.4 SQL IaaS Agent Extension

Extension Microsoft yang memberi **manfaat PaaS-like** ke SQL Server di VM:

```mermaid
flowchart LR
    IaaS[SQL IaaS Agent Extension]
    IaaS --> AB[Automated Backup]
    IaaS --> AP[Automated Patching]
    IaaS --> BPA[Best Practices Assessment]
    IaaS --> LM[License Management]
    IaaS --> AKV[Azure Key Vault Integration]
    IaaS --> Storage[Storage Configuration]
```

### Mode
- **Lightweight** — hanya inventory & license.
- **Full** — semua fitur (perlu service restart sekali saat aktivasi).

### Aktifkan
Saat provisioning Marketplace SQL VM image, otomatis terdaftar. Untuk VM existing:
- [Register Windows VM](https://learn.microsoft.com/azure/azure-sql/virtual-machines/windows/sql-agent-extension-manually-register-single-vm)
- [Register Linux VM](https://learn.microsoft.com/azure/azure-sql/virtual-machines/linux/sql-iaas-agent-extension-register-vm-linux)

---

## 6.5 Best Practices Assessment (BPA)

Built-in via extension. Memeriksa ratusan rule (memory, MAXDOP, tempdb, security, backup) dan kasih skor + rekomendasi.

```mermaid
flowchart LR
    Run[Jalankan BPA] --> Find[Daftar finding<br/>severity High/Med/Low]
    Find --> Fix[Perbaiki manual]
    Fix --> Rerun[Jalankan ulang]
    Rerun --> Track[Track score over time]
```

📖 [SQL best practices assessment for SQL on Azure VM](https://learn.microsoft.com/azure/azure-sql/virtual-machines/windows/sql-assessment-for-sql-vm)

---

## 6.6 OS-level Tuning (Windows)

| Setting | Value | Kenapa |
|---|---|---|
| Power Plan | **High Performance** | Default Balanced bisa throttle CPU |
| Lock Pages in Memory (SQL service account) | Granted | Cegah OS swap SQL memory |
| Instant File Initialization (Perform Volume Maintenance Tasks) | Granted | Skip zero-out saat allocate data file |
| Antivirus exclusion | `.mdf .ldf .ndf .bak` | Hindari overhead scan |
| Disable Windows Defender real-time scan untuk SQL folder | ✓ | Sama |

📖 [Performance best practices checklist](https://learn.microsoft.com/azure/azure-sql/virtual-machines/windows/performance-guidelines-best-practices-checklist)

---

## 6.7 SQL Configuration (Wajib Cek)

```sql
-- Max server memory (sisakan 4-8 GB untuk OS)
EXEC sp_configure 'max server memory (MB)', 60000;  -- contoh untuk 64 GB VM

-- MAXDOP (sesuai jumlah core, max 8 untuk OLTP)
EXEC sp_configure 'max degree of parallelism', 8;

-- Cost threshold for parallelism
EXEC sp_configure 'cost threshold for parallelism', 50;

-- Optimize for ad hoc workloads
EXEC sp_configure 'optimize for ad hoc workloads', 1;

RECONFIGURE;
```

### tempdb
```sql
-- Pindahkan tempdb ke D: (local SSD)
ALTER DATABASE tempdb
    MODIFY FILE (NAME = tempdev, FILENAME = 'D:\tempdb\tempdb.mdf');
ALTER DATABASE tempdb
    MODIFY FILE (NAME = templog, FILENAME = 'D:\tempdb\templog.ldf');
-- restart SQL service
```

⚠️ Pastikan **D: drive** punya folder `D:\tempdb\` yang dibuat **otomatis saat startup** (script di startup task) karena local SSD ephemeral akan kosong setelah VM stop/start.

💡 Image SQL VM dari Marketplace sudah handle ini.

📖 [Tempdb on local SSD for SQL VMs](https://learn.microsoft.com/azure/azure-sql/virtual-machines/windows/storage-configuration#tempdb-on-the-local-ssd-drive)

---

## 6.8 HADR (High Availability & Disaster Recovery)

```mermaid
flowchart LR
    Single[Single VM<br/>SLA 99.9%]
    Avail[Availability Set / Zone<br/>SLA 99.95% / 99.99%]
    AG[Always On Availability Group<br/>multi-region jika perlu]

    Single -->|tambah HA| Avail
    Avail -->|tambah replica| AG
```

- **Availability Set / Zone** — anti hardware failure di datacenter.
- **Always On AG** — replikasi sinkron/asinkron, automatic failover dengan WSFC.
- **Distributed AG** — multi-region.

Setup AG di Azure: ada [Azure SQL VM AG quickstart](https://learn.microsoft.com/azure/azure-sql/virtual-machines/windows/availability-group-overview).

📖 [HADR options for SQL Server on Azure VMs](https://learn.microsoft.com/azure/azure-sql/virtual-machines/windows/business-continuity-high-availability-disaster-recovery-hadr-overview)

---

## 6.9 Backup ke Azure Blob (URL)

Hemat storage on-VM, geo-redundant otomatis (RA-GRS).

```sql
-- Backup penuh ke URL
BACKUP DATABASE MyDb
TO URL = 'https://myacct.blob.core.windows.net/backups/MyDb_full.bak'
WITH COMPRESSION,
     MAXTRANSFERSIZE = 4194304;   -- 4 MB; SQL 2022 mendukung sampai 20 MB (20971520) untuk throughput lebih tinggi
```

- `BLOCKSIZE = 65536` hanya relevan untuk **page blob (legacy)**. **Block blob** (default sejak SQL 2016+) tidak butuh setting ini — fokus ke `MAXTRANSFERSIZE`.
- Striping (banyak file URL paralel) untuk DB besar.
- SQL 2022 mendukung **S3-compatible** storage juga.

📖 [SQL Server backup to URL](https://learn.microsoft.com/sql/relational-databases/backup-restore/sql-server-backup-to-url) · [Best practices & troubleshooting](https://learn.microsoft.com/sql/relational-databases/backup-restore/sql-server-backup-to-url-best-practices-and-troubleshooting)

---

## 6.10 Workflow Setup Production-Grade

```mermaid
flowchart TB
    A[Provision SQL VM<br/>dari Marketplace image] --> B[Pilih VM size<br/>Ebdsv5 + Premium SSD v2]
    B --> C[Storage config:<br/>data Read-only cache<br/>log None cache<br/>tempdb di D:]
    C --> D[Register IaaS Agent<br/>mode Full]
    D --> E[Apply OS settings<br/>power plan, LPIM, IFI]
    E --> F[Apply SQL settings<br/>max memory, MAXDOP, CTP]
    F --> G[Aktifkan Query Store<br/>per database]
    G --> H[Setup Automated Backup ke Blob]
    H --> I[Run BPA<br/>fix finding]
    I --> J[Setup HADR<br/>jika perlu]
    J --> K[Connect monitoring<br/>Phase 9]
```

---

## 🧪 Lab Phase 6

### Lab 6.1 — Provision SQL VM
Ikuti [quickstart create SQL VM portal](https://learn.microsoft.com/azure/azure-sql/virtual-machines/windows/sql-vm-create-portal-quickstart). Pilih:
- Image: SQL Server 2022 Developer on Windows Server 2022
- Size: D4s_v5 (untuk lab)
- Storage configuration: tempdb on local disk

### Lab 6.2 — IaaS Agent & BPA
1. Register VM ke IaaS Agent (Full mode).
2. Jalankan Best Practices Assessment.
3. Review minimal 5 finding, perbaiki.

### Lab 6.3 — Storage caching test
1. Buat 2 disk: satu Read-only cache, satu None.
2. Pindahkan data file ke Read-only, log file ke None.
3. Jalankan workload, bandingkan throughput.

### Lab 6.4 — Backup ke URL
1. Buat Storage Account + container.
2. Generate SAS / Managed Identity credential.
3. Run `BACKUP DATABASE … TO URL …` dengan compression & MAXTRANSFERSIZE 4 MB.

### Lab 6.5 — Tuning baseline
Pakai HammerDB jalankan TPC-C 10 menit. Catat throughput. Apply rekomendasi BPA, ulang. Bandingkan.

---

## 🎯 Checklist Phase 6

- [ ] Bisa pilih VM size yang tepat untuk SQL workload
- [ ] Tahu rekomendasi caching per disk type
- [ ] Bisa konfigurasi tempdb di local SSD dengan startup script
- [ ] Bisa register & pakai IaaS Agent extension
- [ ] Pernah jalankan & fix finding BPA
- [ ] Bisa setup max memory, MAXDOP, CTP yang tepat
- [ ] Bisa backup ke URL dengan parameter performa
- [ ] Tahu opsi HADR

➡️ **Lanjut ke** [Phase 7 — Azure SQL Managed Instance](07-azure-sql-mi.md)
