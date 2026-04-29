# Phase 1 — Arsitektur SQL Server Engine

> **Tujuan:** memahami **bagaimana** SQL Server menjalankan query — dari teks SQL sampai data dibaca dari disk. Tanpa ini, troubleshooting cuma menebak.
> **Waktu:** 1 minggu.

---

## 1.1 Big Picture — Komponen Utama

```mermaid
flowchart TB
    subgraph Client
        App[Aplikasi / SSMS]
    end

    subgraph Engine[SQL Server Engine]
        direction TB
        Net[Protocol Layer<br/>TDS]

        subgraph Relational[Relational Engine]
            Parser
            Optimizer
            Executor[Query Executor]
        end

        subgraph Storage[Storage Engine]
            BP[Buffer Pool<br/>RAM cache]
            TM[Transaction Manager]
            LW[Lazy Writer & Checkpoint]
            AM[Access Methods]
        end
    end

    subgraph Disk
        DF[(Data Files .mdf/.ndf)]
        LF[(Log File .ldf)]
    end

    App <-->|TDS| Net
    Net --> Parser --> Optimizer --> Executor
    Executor <--> AM
    AM <--> BP
    BP <-->|read/write| DF
    TM --> LW
    LW --> DF
    TM -->|WAL| LF
```

**Singkatnya:**
1. Aplikasi kirim query lewat protokol **TDS**.
2. **Parser** cek syntax → **Algebrizer** validasi objek.
3. **Optimizer** pilih plan termurah (cost-based, pakai statistics).
4. **Executor** jalankan plan, minta halaman ke **Storage Engine**.
5. **Buffer Pool** = cache halaman di RAM. Kalau halaman ada di RAM → cepat. Kalau tidak → baca dari disk (mahal).
6. Setiap perubahan **dicatat dulu** di Transaction Log (WAL) sebelum data file ditulis.

📖 [Database engine architecture overview](https://learn.microsoft.com/sql/relational-databases/databases/databases) · [Pages and extents architecture guide](https://learn.microsoft.com/sql/relational-databases/pages-and-extents-architecture-guide)

---

## 1.2 Pages & Extents — Unit Penyimpanan

SQL Server menyimpan data dalam unit **8 KB Page**. Ini adalah unit baca/tulis terkecil.

- **8 page** = **1 extent** (64 KB).
- Tipe page: Data, Index, Text, Allocation map (PFS, GAM, SGAM, IAM).

```mermaid
flowchart LR
    File[(Data File)] --> E1[Extent 1<br/>64 KB]
    File --> E2[Extent 2]
    File --> E3[...]

    E1 --> P1[Page 1<br/>8 KB]
    E1 --> P2[Page 2]
    E1 --> P3[...]
    E1 --> P8[Page 8]
```

⚠️ Implikasi: **baris > 8 KB** disimpan di page khusus (LOB / row overflow). Hindari row terlalu lebar (banyak `NVARCHAR(MAX)`).

📖 [Pages and extents architecture guide](https://learn.microsoft.com/sql/relational-databases/pages-and-extents-architecture-guide)

---

## 1.3 Buffer Pool — RAM Cache

**Buffer Pool** = area memory tempat halaman data di-cache. Tujuan: **minimasi disk IO** (yang lambat).

- Halaman pertama dibaca dari disk → masuk Buffer Pool.
- Akses berikutnya = langsung dari RAM (sangat cepat).
- Jika RAM penuh, **lazy writer** keluarkan halaman LRU (Least Recently Used).

### Indikator Kesehatan

```sql
-- Page Life Expectancy (PLE) — berapa detik rata-rata page bertahan di buffer pool
SELECT object_name, counter_name, cntr_value
FROM sys.dm_os_performance_counters
WHERE counter_name = 'Page life expectancy';

-- Buffer cache hit ratio (% page yang ditemukan di RAM)
SELECT (a.cntr_value * 1.0 / b.cntr_value) * 100 AS hit_ratio_pct
FROM sys.dm_os_performance_counters a
JOIN sys.dm_os_performance_counters b
  ON a.object_name = b.object_name
WHERE a.counter_name = 'Buffer cache hit ratio'
  AND b.counter_name = 'Buffer cache hit ratio base';
```

💡 **PLE rendah** (< 300 dan terus turun) = tekanan memory atau workload baca page banyak.

⚠️ Jangan terjebak target "PLE > 300" mentah — patokan modern: amati trennya, bandingkan dengan workload normal.

📖 [Memory management architecture guide](https://learn.microsoft.com/sql/relational-databases/memory-management-architecture-guide)

---

## 1.4 Plan Cache — Cache "Resep" Query

Setelah optimizer pilih plan, plan disimpan di **plan cache** supaya query yang sama tidak di-compile ulang (mahal).

```sql
-- Top 20 plan paling sering dipakai
SELECT TOP 20
    qs.execution_count,
    qs.total_worker_time / qs.execution_count AS avg_cpu_us,
    qs.total_logical_reads / qs.execution_count AS avg_reads,
    SUBSTRING(t.text, qs.statement_start_offset/2+1, 200) AS sample_text
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) t
ORDER BY qs.execution_count DESC;
```

⚠️ **Parameter sniffing** terjadi karena plan cache: plan dibuat berdasar parameter eksekusi pertama, lalu dipakai ulang untuk parameter yang mungkin distribusinya beda. (Solusi di Phase 4.)

📖 [Execution plan caching and reuse](https://learn.microsoft.com/sql/relational-databases/query-processing-architecture-guide#execution-plan-caching-and-reuse)

---

## 1.5 Query Optimizer — Otak SQL Server

**Cost-based optimizer** memilih plan berdasarkan **estimasi biaya** (CPU + IO). Estimasi mengandalkan **statistics**.

```mermaid
flowchart LR
    Q[Query] --> Parse[Parse & Bind] --> Sim[Simplification]
    Sim --> Trivial{Plan trivial?}
    Trivial -->|ya| Done1[Pakai trivial plan]
    Trivial -->|tidak| Phase0[Search 0:<br/>transaction OLTP]
    Phase0 --> Phase1[Search 1:<br/>plan paralel?]
    Phase1 --> Phase2[Search 2:<br/>plan optimal kompleks]
    Phase2 --> Cache[Cache plan]
```

Hal yang dilakukan optimizer:
- Reorder JOIN.
- Pilih operator: Nested Loop / Hash / Merge join.
- Pilih akses: Seek / Scan / Lookup.
- Putuskan paralelisme (MAXDOP, cost threshold).

⚠️ **Statistics usang** = optimizer salah tebak → plan jelek.

📖 [Query processing architecture guide](https://learn.microsoft.com/sql/relational-databases/query-processing-architecture-guide)

---

## 1.6 Transaction Log & WAL

**Write-Ahead Logging (WAL)**: setiap perubahan **harus** ditulis ke log file (`.ldf`) **sebelum** data file diubah. Ini yang menjamin **Durability**.

```mermaid
sequenceDiagram
    participant T as Transaction
    participant BP as Buffer Pool
    participant LB as Log Buffer
    participant LF as Log File (.ldf)
    participant DF as Data File (.mdf)
    participant CP as Checkpoint

    T->>BP: UPDATE page (in-memory dirty)
    T->>LB: Write log record
    T->>LF: COMMIT → flush log
    Note over LF: ✅ Durable di sini
    CP->>DF: Tulis dirty page batch
```

### Recovery Models
- **SIMPLE** — log auto-truncate, **tidak bisa point-in-time restore**. Cocok dev/test.
- **FULL** — log disimpan, butuh **log backup** rutin. Wajib untuk produksi penting.
- **BULK_LOGGED** — varian FULL untuk bulk operation.

⚠️ **Log file penuh** = database berhenti menerima write. Selalu monitor log space + jadwal log backup di FULL recovery.

📖 [SQL Server transaction log architecture and management guide](https://learn.microsoft.com/sql/relational-databases/sql-server-transaction-log-architecture-and-management-guide) · [Recovery models](https://learn.microsoft.com/sql/relational-databases/backup-restore/recovery-models-sql-server)

---

## 1.7 File Layout — `mdf`, `ndf`, `ldf`

```mermaid
flowchart LR
    DB[Database]
    DB --> PFG[PRIMARY filegroup]
    DB --> UFG[USER filegroup]
    DB --> Log[Log files]

    PFG --> MDF[(.mdf<br/>primary data)]
    UFG --> NDF1[(.ndf<br/>data tambahan)]
    UFG --> NDF2[(.ndf)]
    Log --> LDF[(.ldf)]
```

💡 Best practice umum:
- Pisahkan **data** dan **log** ke disk berbeda.
- Untuk produksi besar: pakai **multiple filegroup**.
- **tempdb** sebaiknya di disk paling cepat (di Azure VM: ephemeral SSD).

📖 [Database files and filegroups](https://learn.microsoft.com/sql/relational-databases/databases/database-files-and-filegroups)

---

## 1.8 SQLOS — Scheduler & Memory

SQL Server punya **OS sendiri** di dalam OS (Windows/Linux), namanya **SQLOS**:
- **Scheduler** per CPU core (cooperative scheduling, bukan preemptive).
- Manage **worker threads**, memory grant, IO completion.
- Wait `SOS_SCHEDULER_YIELD` muncul saat thread "ngantri" CPU di scheduler.

📖 [Thread and task architecture guide](https://learn.microsoft.com/sql/relational-databases/thread-and-task-architecture-guide)

---

## 1.9 Lifecycle Sebuah Query (Recap)

```mermaid
sequenceDiagram
    autonumber
    participant App
    participant Net as Protocol (TDS)
    participant Parser
    participant Opt as Optimizer
    participant Exec as Executor
    participant BP as Buffer Pool
    participant Disk

    App->>Net: SELECT … FROM …
    Net->>Parser: parse
    Parser->>Parser: bind objek (Algebrizer)
    Parser->>Opt: pohon logical
    Opt->>Opt: pakai statistics<br/>pilih plan termurah
    Opt->>Exec: execution plan
    Exec->>BP: minta page
    alt Page di RAM
        BP-->>Exec: hit ✓
    else Page tidak ada
        BP->>Disk: read page (PAGEIOLATCH)
        Disk-->>BP: page
        BP-->>Exec: page
    end
    Exec-->>App: rows + plan stats
```

---

## 🧪 Lab Phase 1

### Lab 1.1 — Lihat Buffer Pool
```sql
-- Berapa MB buffer pool dipakai per database
SELECT
    DB_NAME(database_id) AS db_name,
    COUNT(*) * 8 / 1024 AS buffer_mb
FROM sys.dm_os_buffer_descriptors
WHERE database_id <> 32767
GROUP BY database_id
ORDER BY buffer_mb DESC;
```

### Lab 1.2 — Cache hit demo
1. `DBCC DROPCLEANBUFFERS;` (di test instance — JANGAN di produksi).
2. Jalankan query besar pertama kali → catat waktu (cold cache).
3. Jalankan ulang → catat waktu (warm cache).
4. Bandingkan logical reads (sama) vs physical reads (turun ke 0).

### Lab 1.3 — Lihat plan cache
Jalankan script di section 1.4. Cari query paling sering, paling mahal CPU.

### Lab 1.4 — Recovery model
```sql
-- Cek recovery model semua database
SELECT name, recovery_model_desc, log_reuse_wait_desc
FROM sys.databases;
```
Pahami arti `log_reuse_wait_desc` (cth: `LOG_BACKUP` artinya nunggu di-backup).

---

## 🎯 Checklist Phase 1

- [ ] Bisa gambar diagram engine SQL Server (relational + storage)
- [ ] Tahu apa itu page (8 KB) dan extent
- [ ] Tahu fungsi buffer pool dan PLE
- [ ] Tahu kenapa plan cache bisa menyebabkan parameter sniffing
- [ ] Bisa jelaskan Write-Ahead Logging
- [ ] Bisa pilih recovery model untuk database baru
- [ ] Bisa baca `log_reuse_wait_desc`

➡️ **Lanjut ke** [Phase 2 — Indexing & Statistics](02-indexing-statistics.md)
