# Phase 4 — Performance Tuning Methodology

> **Tujuan:** punya **playbook terstruktur** sehingga saat ada keluhan "DB lambat" Anda tahu langkah pertama yang harus dilakukan.
> **Waktu:** 2 minggu (banyak praktek).

---

## 4.1 Mindset: Methodology > Magic

```mermaid
flowchart LR
    Magic[❌ Coba random:<br/>tambah RAM<br/>rebuild semua index<br/>restart server]
    Method[✅ Methodology:<br/>Define → Measure → Diagnose → Hypothesize → Test → Verify]

    Magic -->|biasanya| Worse[Tambah masalah baru]
    Method -->|sistematis| Solve[Akar masalah teratasi]
```

---

## 4.2 Playbook 8 Langkah

```mermaid
flowchart TB
    S1[1. Definisikan masalah<br/>kapan, query apa, user mana]
    S2[2. Cek kesehatan instance<br/>CPU, memory, IO, blocking]
    S3[3. Cek wait stats<br/>kategori dominan apa?]
    S4[4. Drill ke top queries<br/>via Query Store/DMV]
    S5[5. Analisis plan<br/>scan, lookup, sort spill, conversion]
    S6[6. Hipotesis perbaikan<br/>index? rewrite? hint? config?]
    S7[7. Test di non-prod<br/>ukur sebelum/sesudah]
    S8[8. Rollout + monitoring]

    S1 --> S2 --> S3 --> S4 --> S5 --> S6 --> S7 --> S8
    S8 -.->|jika tidak tuntas| S3
```

### Langkah 1 — Define
Pertanyaan wajib:
- **Kapan** mulai lambat? (jam, hari, setelah deploy/upgrade?)
- **Query apa** yang lambat? (semua, atau spesifik?)
- **Pengguna mana** yang terdampak?
- **Indikator**: error spesifik? timeout? throughput turun?
- **Sebelumnya berapa cepat**? Ada baseline?

⚠️ "Lambat" tanpa angka = tidak bisa diukur perbaikannya.

### Langkah 2 — Health Check
- CPU instance % (Task Manager / Azure Portal).
- Memory pressure (PLE).
- IO latency (sec/Read, sec/Write — target < 20 ms).
- Blocking saat ini.
- Error log terakhir.

### Langkah 3 — Wait Stats
Top wait → langsung mengarahkan investigasi:

| Wait dominan | Investigasi |
|---|---|
| `PAGEIOLATCH_*` | IO subsystem / memory pressure / scan besar |
| `WRITELOG` | Log file slow / commit chatty |
| `LCK_M_*` | Blocking → cek blocked_session_id |
| `PAGELATCH_*` di tempdb | tempdb contention |
| `RESOURCE_SEMAPHORE` | Memory grant kurang |
| `SOS_SCHEDULER_YIELD` | CPU bound |
| `CXPACKET/CXCONSUMER` | Paralelisme — cek MAXDOP, cost threshold |
| `ASYNC_NETWORK_IO` | Client lambat ambil data |

### Langkah 4–5 — Top Queries & Plan
Query Store → top consumers. Plan analysis: cari operator paling mahal, warning (kuning ⚠️ icon: spill, missing index, implicit conversion).

### Langkah 6 — Hipotesis
Common fixes (sesuai akar masalah):

| Akar | Fix |
|---|---|
| Missing index | CREATE INDEX (covering) |
| Stats usang | UPDATE STATISTICS WITH FULLSCAN |
| Parameter sniffing | Lihat 4.4 |
| tempdb contention | Tambah file, MOTM (memory-optimized tempdb metadata) |
| Memory grant kurang | Index supaya hindari sort, atau IQP MGF |
| SARGability | Rewrite query (lihat 4.5) |
| IO bottleneck | Storage upgrade / column reduction / partitioning |

### Langkah 7 — Test
- Lakukan **di test environment** dengan workload representatif.
- Bandingkan **before/after** dengan metrik konkret (durasi, CPU, IO).

### Langkah 8 — Rollout + Monitor
- Deploy ke produksi di jam sepi.
- Monitor 24–48 jam pasca-rollout via Query Store.
- Siapkan **rollback plan**.

---

## 4.3 Membaca Wait Stats — Studi Kasus

Misal hasil top wait:

```
PAGEIOLATCH_SH    | 45%
LCK_M_X           | 25%
SOS_SCHEDULER_YIELD| 15%
```

Interpretasi:
- **45% nunggu IO baca** → query banyak scan / buffer pool kurang.
- **25% nunggu lock X** → ada blocking transaksi lama.
- **15% nunggu CPU** → CPU bound / paralelisme tidak optimal.

Aksi prioritas: kombinasi index (kurangi IO) + kurangi lifetime transaksi (kurangi blocking).

---

## 4.4 Parameter Sniffing — Musuh Klasik

**Apa**: optimizer compile plan berdasarkan parameter eksekusi pertama. Jika parameter berikutnya distribusinya sangat berbeda, plan jadi tidak optimal.

```mermaid
flowchart LR
    First[Eksekusi 1<br/>@CustomerId=42<br/>= 5 baris] --> Plan[Plan: Nested Loop + Seek<br/>cocok untuk 5 baris]
    Cache[Plan di-cache] --> Reuse
    Reuse[Eksekusi 2<br/>@CustomerId=99<br/>= 500.000 baris] --> Bad[Pakai plan sama<br/>= JELEK]
```

### Solusi (urutan dicoba)

| Solusi | Kapan |
|---|---|
| `OPTION (RECOMPILE)` | Ad-hoc atau report yang jarang |
| `OPTION (OPTIMIZE FOR (@p = value))` | Tahu nilai paling representatif |
| `OPTION (OPTIMIZE FOR UNKNOWN)` | Tidak tahu nilai representatif |
| **Query Store hints** | Tanpa edit code (SQL 2022/Azure) |
| **PSP optimization (SQL 2022+)** | Aktif default — multiple plan per parameter sensitivity |
| Branching SP (IF/ELSE per nilai) | Pola spesifik |

### Contoh Query Store hint
```sql
EXEC sp_query_store_set_hints @query_id = 42,
    @query_hints = N'OPTION (RECOMPILE)';
```

📖 [Parameter Sensitive Plan optimization](https://learn.microsoft.com/sql/relational-databases/performance/parameter-sensitive-plan-optimization) · [Query Store hints](https://learn.microsoft.com/sql/relational-databases/performance/query-store-hints)

---

## 4.5 SARGability & Anti-pattern T-SQL

**SARGable** = Search ARGument able = predicate yang bisa pakai index seek.

### Anti-pattern → Fix

```sql
-- ❌ Function di kolom (non-SARGable)
WHERE YEAR(OrderDate) = 2024
-- ✅
WHERE OrderDate >= '2024-01-01' AND OrderDate < '2025-01-01'

-- ❌ Implicit conversion (varchar vs nvarchar)
WHERE Email = N'budi@x.com'  -- jika Email VARCHAR
-- ✅ Pakai tipe yang sama
WHERE Email = 'budi@x.com'

-- ❌ Wildcard di awal
WHERE Name LIKE '%budi%'
-- ✅ (jika memungkinkan)
WHERE Name LIKE 'budi%'

-- ❌ ISNULL/COALESCE di kolom
WHERE ISNULL(Status, 'A') = 'A'
-- ✅
WHERE (Status = 'A' OR Status IS NULL)

-- ❌ OR antar kolom berbeda
WHERE FirstName = 'Budi' OR LastName = 'Budi'
-- ✅ UNION
SELECT … WHERE FirstName = 'Budi'
UNION
SELECT … WHERE LastName = 'Budi'
```

📖 [Troubleshoot high CPU — SARGability](https://learn.microsoft.com/troubleshoot/sql/database-engine/performance/troubleshoot-high-cpu-usage-issues) · [Data type conversion](https://learn.microsoft.com/sql/t-sql/data-types/data-type-conversion-database-engine)

---

## 4.6 tempdb Contention

Halaman alokasi tempdb (PFS, GAM, SGAM) hanya beberapa per file. Banyak sesi bikin/hapus temp object → rebutan latch → wait `PAGELATCH_*` di resource `2:1:*`.

```mermaid
flowchart LR
    S1[Sesi 1] -->|latch| PFS[(PFS page<br/>tempdb)]
    S2[Sesi 2] -->|latch| PFS
    S3[Sesi 3] -->|latch| PFS
    S4[Sesi 4] -->|antri| PFS
```

### Solusi
1. **Multiple tempdb files** — 1 per vCPU (sampai 8 file). Default SQL 2016+ sudah otomatis saat install.
2. **Memory-optimized tempdb metadata** (SQL 2019+):
   ```sql
   ALTER SERVER CONFIGURATION
   SET MEMORY_OPTIMIZED TEMPDB_METADATA = ON;
   ```
3. **Trace flag 1118 / 1117** — tidak perlu di SQL 2016+ (default behavior).
4. Kurangi pemakaian temp table di hot path; pertimbangkan table variable atau in-memory.

📖 [Reduce tempdb allocation contention](https://learn.microsoft.com/troubleshoot/sql/database-engine/performance/recommendations-reduce-allocation-contention) · [tempdb database guide](https://learn.microsoft.com/sql/relational-databases/databases/tempdb-database)

---

## 4.7 Memory Grant Issues

Operator Sort / Hash / Adaptive Join butuh **memory grant**. Jika kurang → spill ke tempdb.

Indikator:
- Plan warning "Operator used tempdb to spill data".
- Wait `RESOURCE_SEMAPHORE` (nunggu memory grant).
- Wait `RESOURCE_SEMAPHORE_QUERY_COMPILE`.

### Solusi
1. **Tambah index supaya hindari Sort**.
2. **Pre-aggregate** sebelum sort.
3. Aktifkan **Memory Grant Feedback (MGF)** — bagian dari IQP. Versi:
   - **Batch Mode MGF** → SQL 2017+ (compat 140), efektif untuk columnstore/analytics.
   - **Row Mode MGF** → SQL 2019+ (compat 150), yang dipakai mayoritas OLTP.
   - **Percentile + persistence MGF** → SQL 2022+ (disimpan di Query Store).
   Aktif otomatis bila compat level memenuhi.
4. Resource Governor untuk batasi grant per workload.

📖 [Troubleshoot memory grant issues](https://learn.microsoft.com/troubleshoot/sql/database-engine/performance/troubleshoot-memory-grant-issues) · [Intelligent query processing](https://learn.microsoft.com/sql/relational-databases/performance/intelligent-query-processing)

---

## 4.8 IO Bottleneck

Wait `PAGEIOLATCH_*` tinggi atau `sec/read > 20 ms`.

### Solusi
1. **Kurangi IO**: tambah index, kurangi kolom SELECT, partitioning.
2. **Tambah memory** (lebih banyak data muat di buffer pool).
3. **Storage cepat** (Premium SSD v2 / Ultra Disk untuk Azure VM).
4. Pisahkan data & log ke disk berbeda.

📖 [Troubleshoot slow performance — I/O issues](https://learn.microsoft.com/troubleshoot/sql/database-engine/performance/troubleshoot-sql-io-performance)

---

## 4.9 CPU Bottleneck

Wait `SOS_SCHEDULER_YIELD` & CPU% tinggi konsisten.

### Akar umum
- Plan jelek (scan besar) → konsumsi CPU mahal.
- Implicit conversion (CPU-intensive).
- Compile/recompile berlebihan (cek `SQL Compilations/sec`).
- MAXDOP terlalu tinggi → CXPACKET besar.

### MAXDOP & Cost Threshold for Parallelism
- **MAXDOP** default 0 = unlimited (jelek untuk OLTP). Setel berdasarkan jumlah core (cth 4–8).
- **Cost threshold for parallelism** default 5 (terlalu rendah). Naikkan ke 25–50.

```sql
EXEC sp_configure 'cost threshold for parallelism', 50;
EXEC sp_configure 'max degree of parallelism', 4;
RECONFIGURE;
```

📖 [Configure max degree of parallelism](https://learn.microsoft.com/sql/database-engine/configure-windows/configure-the-max-degree-of-parallelism-server-configuration-option)

---

## 4.10 Intelligent Query Processing (IQP) — "Auto-tune" Optimizer

```mermaid
flowchart LR
    IQP[IQP Family]
    IQP --> MGF[Memory Grant Feedback]
    IQP --> ARJ[Adaptive Joins]
    IQP --> IE[Interleaved Execution<br/>untuk MSTVF]
    IQP --> BMR[Batch Mode on Rowstore]
    IQP --> TVO[Table Variable<br/>Deferred Compilation]
    IQP --> APC[Approximate Count Distinct]
    IQP --> PSP[Parameter Sensitive<br/>Plan Optimization<br/>SQL 2022]
    IQP --> DOPF[DOP Feedback<br/>SQL 2022]
    IQP --> CEFB[CE Feedback<br/>SQL 2022]
```

Aktif dengan menaikkan **database compatibility level**:
```sql
ALTER DATABASE MyDb SET COMPATIBILITY_LEVEL = 160;  -- SQL 2022
```

📖 [Intelligent query processing — detail](https://learn.microsoft.com/sql/relational-databases/performance/intelligent-query-processing-details)

---

## 4.11 Blocking Resolution

```sql
-- Identifikasi head blocker
WITH blocked AS (
    SELECT session_id, blocking_session_id, wait_type, wait_time, wait_resource
    FROM sys.dm_exec_requests
    WHERE blocking_session_id <> 0
)
SELECT * FROM blocked
ORDER BY wait_time DESC;
```

### Strategi
- Persingkat transaksi (jangan `BEGIN TRAN` lalu user-input wait).
- Pakai **RCSI** untuk read tidak blocking writer.
- Tambah index supaya seek lebih kecil → lock lebih sempit.
- Index lock escalation (`ALTER TABLE … SET (LOCK_ESCALATION = AUTO)` untuk partitioned table).

📖 [Understand and resolve SQL Server blocking](https://learn.microsoft.com/troubleshoot/sql/database-engine/performance/understand-resolve-blocking)

---

## 4.12 T-SQL Coding Best Practices

```sql
-- ✅ Pakai SET NOCOUNT ON di stored proc
CREATE PROCEDURE dbo.MyProc AS
BEGIN
    SET NOCOUNT ON;     -- mengurangi network round-trip
    -- ...
END;
```

- Hindari **SELECT \***.
- Pakai **Table-Valued Parameters (TVP)** untuk batch insert kecil-menengah; **bulk copy** untuk besar.
- **Batching**: jangan loop row-by-row dari aplikasi. Kirim 100–1000 rekord sekali.
- Hindari cursor jika set-based bisa.

📖 [SET NOCOUNT](https://learn.microsoft.com/sql/t-sql/statements/set-nocount-transact-sql) · [Use table-valued parameters](https://learn.microsoft.com/sql/relational-databases/tables/use-table-valued-parameters-database-engine) · [Batching for performance](https://learn.microsoft.com/azure/azure-sql/performance-improve-use-batching)

---

## 🧪 Lab Phase 4

### Lab 4.1 — Parameter sniffing
1. Buat proc:
   ```sql
   CREATE OR ALTER PROCEDURE dbo.GetOrders @CustomerId INT AS
   SELECT * FROM Sales.SalesOrderHeader WHERE CustomerID = @CustomerId;
   ```
2. Jalankan dengan `@CustomerId` yang punya 1 order vs 1000 orders.
3. Bersihkan plan cache, balik urutan.
4. Solusi: tambah `OPTION (RECOMPILE)`, ulang.
5. Tambah Query Store hint.

### Lab 4.2 — tempdb contention
Pakai ostress jalankan 200 sesi paralel `CREATE TABLE #tmp …`. Cek wait `PAGELATCH_*`. Tambah file tempdb, ulang.

### Lab 4.3 — SARGability fix
Bandingkan:
```sql
SELECT * FROM Sales.SalesOrderHeader WHERE YEAR(OrderDate) = 2014;
SELECT * FROM Sales.SalesOrderHeader WHERE OrderDate >= '2014-01-01' AND OrderDate < '2015-01-01';
```
Lihat plan & logical reads.

### Lab 4.4 — Blocking head
Bikin blocking artifisial (3 sesi). Identifikasi head blocker.

---

## 🎯 Checklist Phase 4

- [ ] Hapal 8 langkah playbook
- [ ] Bisa interpretasi top 5 wait types
- [ ] Bisa fix parameter sniffing dengan ≥3 cara
- [ ] Bisa diagnosis & fix tempdb contention
- [ ] Bisa rewrite query non-SARGable
- [ ] Bisa setel MAXDOP & cost threshold
- [ ] Tahu fitur IQP utama (MGF, AJ, PSP)
- [ ] Bisa identifikasi head blocker

➡️ **Lanjut ke** [Phase 5 — Memilih Target Cloud](05-memilih-target-cloud.md)
