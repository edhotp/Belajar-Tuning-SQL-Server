# Phase 2 — Indexing & Statistics Mendalam

> **Tujuan:** mendesain index berbasis **bukti** (DMV + plan), bukan asal tambah. Memahami bagaimana statistics menggerakkan optimizer.
> **Waktu:** 1–2 minggu.

---

## 2.1 Index = Daftar Isi Buku

Tanpa index, mencari "Bab 7" di buku 1000 halaman → buka semua halaman. Dengan daftar isi → loncat langsung ke halaman 153.

```mermaid
flowchart LR
    Q[WHERE Email='budi@x.com']
    Q -->|tanpa index| Scan[Table Scan<br/>baca semua baris]
    Q -->|dengan index Email| Seek[Index Seek<br/>navigasi B-Tree<br/>~3-4 page reads]
```

---

## 2.2 B-Tree — Struktur Index

Index SQL Server (rowstore) = struktur **B+Tree**: root → intermediate → leaf.

```mermaid
flowchart TB
    Root["Root Page<br/>[1-100][101-200][201-300]"]
    Root --> I1["Intermediate<br/>[1-50][51-100]"]
    Root --> I2["Intermediate<br/>[101-150][151-200]"]
    I1 --> L1["Leaf [1-25]"]
    I1 --> L2["Leaf [26-50]"]
    I1 --> L3["Leaf [51-75]"]
    I1 --> L4["Leaf [76-100]"]
```

- **Clustered index leaf** = baris data itu sendiri (sudah terurut).
- **Nonclustered index leaf** = key + (untuk heap: RID; untuk clustered table: clustered key) → pointer ke baris.

---

## 2.3 Clustered vs Nonclustered

| Aspek | Clustered | Nonclustered |
|---|---|---|
| Jumlah per tabel | Maksimum **1** | Sampai 999 |
| Mengatur urutan fisik | Ya | Tidak |
| Leaf berisi | Data baris penuh | Key + pointer |
| Default PK | Ya (kecuali eksplisit nonclustered) | Tidak |
| Cocok untuk | Range query, ORDER BY, kolom yang sering jadi `WHERE` ekuiti | Kolom selain clustered key yang sering dicari |

### Contoh
```sql
-- Tabel dengan clustered PK (otomatis)
CREATE TABLE Sales (
    SaleId INT IDENTITY(1,1) PRIMARY KEY,   -- clustered
    CustomerId INT NOT NULL,
    SaleDate DATE NOT NULL,
    Amount DECIMAL(18,2) NOT NULL
);

-- Nonclustered untuk cari berdasarkan customer
CREATE NONCLUSTERED INDEX IX_Sales_CustomerId
    ON Sales(CustomerId);
```

💡 Pilih clustered key yang: **narrow** (kecil), **unique**, **static** (jarang berubah), **ever-increasing** (cth IDENTITY) — supaya minim fragmentasi.

⚠️ Hindari `UNIQUEIDENTIFIER` random sebagai clustered key → fragmentasi parah (kecuali pakai `NEWSEQUENTIALID()`).

📖 [SQL Server index design guide](https://learn.microsoft.com/sql/relational-databases/sql-server-index-design-guide) · [Clustered & nonclustered indexes described](https://learn.microsoft.com/sql/relational-databases/indexes/clustered-and-nonclustered-indexes-described)

---

## 2.4 Operator Plan: Seek vs Scan vs Lookup

```mermaid
flowchart TB
    subgraph Best
        Seek[Index Seek ✓<br/>terarah, baca sedikit]
    end
    subgraph Acceptable
        Scan[Index/Table Scan<br/>baca semua leaf<br/>OK jika butuh banyak baris]
    end
    subgraph Suspicious
        Lookup[Key Lookup / RID Lookup<br/>nonclustered → clustered/heap<br/>mahal jika sering]
    end
```

- **Seek** → bagus.
- **Scan** → tidak selalu jelek. Jika kita butuh 80% baris, scan lebih efisien dari seek+lookup.
- **Lookup** → indikator kuat butuh **covering index**.

### Contoh Key Lookup

```sql
SELECT SaleDate, Amount
FROM Sales
WHERE CustomerId = 42;
```

Plan: Seek di `IX_Sales_CustomerId` → **Key Lookup** ke clustered untuk ambil `SaleDate, Amount`. Lookup mahal jika ratusan baris.

**Solusi**: bikin index covering dengan `INCLUDE`:

```sql
CREATE NONCLUSTERED INDEX IX_Sales_CustomerId_Cover
    ON Sales(CustomerId)
    INCLUDE (SaleDate, Amount);
```

📖 [Create indexes with included columns](https://learn.microsoft.com/sql/relational-databases/indexes/create-indexes-with-included-columns)

---

## 2.5 Aturan Desain Index (Praktis)

1. **Kolom WHERE ekuiti** → index keys (paling depan).
2. **Kolom WHERE range** (`>`, `<`, `BETWEEN`) → setelah ekuiti.
3. **Kolom JOIN** → biasanya sudah PK/FK, tapi pastikan ada index.
4. **Kolom ORDER BY/GROUP BY** → pertimbangkan untuk hindari Sort operator.
5. **Kolom SELECT** yang tidak masuk filter → masukkan di `INCLUDE`.

### Filtered Index — index dengan WHERE
Cocok untuk subset kecil yang sering ditanya:
```sql
CREATE NONCLUSTERED INDEX IX_Order_Active
    ON [Order](CustomerId)
    INCLUDE (Total)
    WHERE Status = 'Active';
```

📖 [Filtered index design guidelines](https://learn.microsoft.com/sql/relational-databases/indexes/create-filtered-indexes)

### Anti-pola umum
- Tambah index untuk **setiap kolom**. Storage boros + write lambat (insert/update/delete harus update semua index).
- Index ber-overlap berat (cth `(A,B)` dan `(A,B,C)` — yang pertama redundan).
- Index pada kolom dengan **selektivitas rendah** (cth `Gender M/F`) jarang berguna kecuali filtered.

---

## 2.6 Missing Index DMV — Saran dari Engine

SQL Server merekam permintaan plan yang "andai ada index ini". Bisa dilihat:

```sql
SELECT TOP 10
    ROUND(s.avg_total_user_cost * s.avg_user_impact * (s.user_seeks + s.user_scans), 0)
        AS improvement_measure,
    OBJECT_NAME(d.object_id) AS table_name,
    d.equality_columns,
    d.inequality_columns,
    d.included_columns,
    s.user_seeks,
    s.user_scans
FROM sys.dm_db_missing_index_details d
JOIN sys.dm_db_missing_index_groups g ON d.index_handle = g.index_handle
JOIN sys.dm_db_missing_index_group_stats s ON g.index_group_handle = s.group_handle
ORDER BY improvement_measure DESC;
```

⚠️ Saran ini **bukan kebenaran mutlak**. Validasi dulu:
- Apakah query memang sering jalan?
- Apakah ada index existing yang mirip (tinggal ditambah `INCLUDE`)?
- Berapa cost-nya untuk write?

📖 [Tune nonclustered missing index suggestions](https://learn.microsoft.com/sql/relational-databases/indexes/tune-nonclustered-missing-index-suggestions)

---

## 2.7 Index Usage — Apakah Index Saya Kepakai?

```sql
-- Index yang TIDAK PERNAH dipakai sejak SQL terakhir start
SELECT
    OBJECT_NAME(i.object_id) AS table_name,
    i.name AS index_name,
    s.user_seeks, s.user_scans, s.user_lookups, s.user_updates
FROM sys.indexes i
LEFT JOIN sys.dm_db_index_usage_stats s
    ON i.object_id = s.object_id AND i.index_id = s.index_id
    AND s.database_id = DB_ID()
WHERE i.type_desc = 'NONCLUSTERED'
  AND OBJECTPROPERTY(i.object_id, 'IsUserTable') = 1
  AND (s.user_seeks IS NULL OR s.user_seeks + s.user_scans + s.user_lookups = 0)
ORDER BY table_name, index_name;
```

💡 Index yang `user_updates` tinggi tapi `user_seeks/scans = 0` adalah **kandidat untuk dihapus**.

---

## 2.8 Statistics — "Tebakan" Optimizer

**Statistics** = histogram (200 step) distribusi nilai per kolom + density vector.

```mermaid
flowchart LR
    Stats[Statistics<br/>histogram 200 steps] --> Opt[Optimizer]
    Opt -->|estimate rows| Plan[Plan terpilih]
    Real[Reality:<br/>actual rows] -.->|jika beda jauh| BadPlan[Plan jelek]
```

### Auto-create & auto-update
Default ON di database modern. Tapi **threshold update** bisa terlambat untuk tabel besar.

```sql
-- Lihat statistics & last updated
SELECT
    OBJECT_NAME(s.object_id) AS table_name,
    s.name AS stat_name,
    sp.last_updated,
    sp.rows,
    sp.rows_sampled,
    sp.modification_counter
FROM sys.stats s
CROSS APPLY sys.dm_db_stats_properties(s.object_id, s.stats_id) sp
WHERE OBJECTPROPERTY(s.object_id, 'IsUserTable') = 1
ORDER BY sp.modification_counter DESC;
```

### Update manual
```sql
UPDATE STATISTICS Sales.SalesOrderDetail WITH FULLSCAN;

-- atau seluruh database
EXEC sp_updatestats;
```

💡 Tabel besar yang sering insert: jadwalkan **UPDATE STATISTICS** mingguan.

📖 [Statistics](https://learn.microsoft.com/sql/relational-databases/statistics/statistics) · [UPDATE STATISTICS](https://learn.microsoft.com/sql/t-sql/statements/update-statistics-transact-sql)

---

## 2.9 Estimated vs Actual Rows — Indikator Statistik Buruk

Buka actual execution plan, hover operator. Bandingkan **Estimated Number of Rows** vs **Actual Number of Rows**.

⚠️ Beda > **10x** → kemungkinan besar:
- Statistics usang → `UPDATE STATISTICS WITH FULLSCAN`.
- **Parameter sniffing** (Phase 4).
- Predicate non-SARGable (Phase 4).
- Skew data ekstrem.

---

## 2.10 Fragmentation — Internal & External

- **External (logical)** — urutan halaman tidak match urutan fisik (page split).
- **Internal** — page tidak penuh (kepadatan < 100%).

```sql
-- Cek fragmentasi index
SELECT
    OBJECT_NAME(ips.object_id) AS table_name,
    i.name AS index_name,
    ips.avg_fragmentation_in_percent,
    ips.page_count
FROM sys.dm_db_index_physical_stats(DB_ID(), NULL, NULL, NULL, 'LIMITED') ips
JOIN sys.indexes i
  ON i.object_id = ips.object_id AND i.index_id = ips.index_id
WHERE ips.page_count > 1000
ORDER BY ips.avg_fragmentation_in_percent DESC;
```

### Pedoman umum

| Fragmentasi | Aksi |
|---|---|
| < 5% | Biarkan |
| 5–30% | `REORGANIZE` (online, ringan) |
| > 30% | `REBUILD` (lebih thorough) |

```sql
ALTER INDEX IX_xxx ON Sales REORGANIZE;
ALTER INDEX IX_xxx ON Sales REBUILD WITH (ONLINE = ON);  -- Enterprise/Azure SQL
```

⚠️ Fragmentasi kurang relevan untuk SSD/Azure storage modern. Lebih penting: **kepadatan halaman** (fill factor) & **statistik fresh**.

📖 [Reorganize and rebuild indexes](https://learn.microsoft.com/sql/relational-databases/indexes/reorganize-and-rebuild-indexes)

---

## 2.11 Index Khusus (Advanced)

| Tipe | Untuk apa |
|---|---|
| **Columnstore (CCI/NCCI)** | Analytical / DW workload, kompresi 10x, batch mode |
| **In-Memory (Hash / Range)** | Hekaton tables, lock-free, sangat cepat |
| **Spatial** | Data geografi |
| **Full-text** | Pencarian teks |
| **XML / JSON** (via computed column) | Semi-structured |

📖 [Columnstore indexes — query performance](https://learn.microsoft.com/sql/relational-databases/indexes/columnstore-indexes-query-performance)

---

## 2.12 Partitioning — Tabel Sangat Besar

Untuk tabel ratusan juta baris, **table partitioning** memecah data ke partisi (cth per bulan). Manfaat: partition elimination, sliding window archive.

```mermaid
flowchart LR
    T[Sales table] --> P1[Partition 2024-01]
    T --> P2[Partition 2024-02]
    T --> P3[Partition 2024-03]
    T --> Pn[...]
    Q[WHERE SaleDate IN 2024-02] -->|optimizer skip lainnya| P2
```

📖 [Partitioned tables and indexes](https://learn.microsoft.com/sql/relational-databases/partitions/partitioned-tables-and-indexes)

---

## 🧪 Lab Phase 2

### Lab 2.1 — Buat & ukur index
```sql
USE AdventureWorks;
SET STATISTICS IO ON;

-- Tanpa index pendukung
SELECT SalesOrderID, OrderQty, UnitPrice
FROM Sales.SalesOrderDetail
WHERE ProductID = 870;
-- Catat: logical reads

-- Tambah covering index
CREATE NONCLUSTERED INDEX IX_SOD_Product_Cover
    ON Sales.SalesOrderDetail(ProductID)
    INCLUDE (SalesOrderID, OrderQty, UnitPrice);

-- Ulang query
-- Catat ulang: logical reads (harusnya turun drastis)
```

### Lab 2.2 — Missing index suggestion
Jalankan workload acak (SELECT … WHERE bermacam kolom), lalu run script di section 2.6. Validasi 1 saran, implementasikan, ukur ulang.

### Lab 2.3 — Statistics drift
```sql
-- Insert 1 juta baris baru tanpa update stats
-- Bandingkan plan estimated vs actual sebelum & sesudah:
UPDATE STATISTICS YourTable WITH FULLSCAN;
```

### Lab 2.4 — Fragmentation
Jalankan script section 2.10, lakukan REORGANIZE/REBUILD, cek ulang.

---

## 🎯 Checklist Phase 2

- [ ] Bisa baca plan dan tahu kapan ada Key Lookup
- [ ] Bisa desain covering index dengan `INCLUDE`
- [ ] Bisa pakai missing index DMV dengan kritis
- [ ] Bisa identifikasi index yang tidak terpakai
- [ ] Bisa cek statistik & lakukan UPDATE STATISTICS
- [ ] Tahu bedanya REORGANIZE vs REBUILD
- [ ] Tahu kapan butuh Columnstore atau Partitioning

➡️ **Lanjut ke** [Phase 3 — Query Store, DMV, Extended Events](03-tools.md)
