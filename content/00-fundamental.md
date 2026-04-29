# Phase 0 — Fundamental untuk Pemula Banget

> **Untuk siapa file ini:** Anda **belum pernah pakai database sama sekali**, atau pernah dengar SQL tapi belum paham. Tidak masalah — kita mulai dari NOL.
> **Tujuan:** memahami "apa itu database & SQL Server" sebelum belajar tuning.
> **Waktu:** 2–3 minggu jika benar-benar baru. Jangan terburu-buru.

---

## 📚 Daftar Isi Phase 0

| Bagian | Topik |
|---|---|
| 0.1 | Apa itu Data, Database, dan DBMS? |
| 0.2 | Apa itu SQL Server? |
| 0.3 | Edisi SQL Server (Developer, Express, Standard, Enterprise) |
| 0.4 | Tools: SSMS & VS Code mssql extension (Azure Data Studio sudah retired) |
| 0.5 | Install & sample database AdventureWorks |
| 0.6 | Anatomy: Database, Schema, Table, Row, Column |
| 0.7 | Tipe Data — Pilih yang Tepat |
| 0.8 | Primary Key, Foreign Key, Constraint |
| 0.9 | T-SQL Crash Course (SELECT, INSERT, UPDATE, DELETE) |
| 0.10 | JOIN — Menggabungkan Tabel |
| 0.11 | Aggregate, GROUP BY, HAVING |
| 0.12 | Subquery & CTE |
| 0.13 | Built-in Functions (String, Date, Math) |
| 0.14 | NULL — "Tidak Diketahui" |
| 0.15 | CASE / IIF / COALESCE |
| 0.16 | Window Functions |
| 0.17 | View & Stored Procedure |
| 0.18 | Transaction (BEGIN/COMMIT/ROLLBACK) & ACID |
| 0.19 | Lock, Block, Deadlock |
| 0.20 | Isolation Level |
| 0.21 | Index — Pengenalan |
| 0.22 | Execution Plan — Pengenalan |
| 0.23 | System Databases (master, model, msdb, tempdb) |
| 0.24 | Wait Statistics — Bahasa Tubuh SQL Server |
| 0.25 | DMV — Mata & Telinga Engine |
| 🧪 | Lab Phase 0 |
| 🎯 | Checklist Kompetensi |

---

## 0.1 Apa itu Data, Database, dan DBMS?

### Mulai dari analogi sederhana

Bayangkan Anda punya **toko buku kecil**. Anda perlu menyimpan:
- Daftar buku yang dijual.
- Daftar pelanggan.
- Daftar transaksi pembelian.

Cara **paling sederhana**: tulis di buku catatan kertas. Tapi ada masalah:
- ❌ Susah mencari "siapa beli buku 'Harry Potter' tahun lalu?"
- ❌ Kalau buku catatan hilang, semua data hilang.
- ❌ Tidak bisa diakses 2 orang sekaligus.

Cara **lebih baik**: pakai **Excel**. Sekarang lebih mudah dicari & dihitung. Tapi:
- ❌ Excel lambat untuk **jutaan baris**.
- ❌ Sulit kalau 50 kasir input bersamaan.
- ❌ Tidak ada aturan ketat (orang bisa salah ketik tipe data).

Cara **profesional**: pakai **database**. Mirip Excel tapi **jauh lebih kuat**.

### Definisi

| Istilah | Artinya | Analogi |
|---|---|---|
| **Data** | Fakta mentah (nama, angka, tanggal) | Tulisan di selembar kertas |
| **Database** | Kumpulan data yang **terorganisir** | Lemari arsip yang rapi |
| **DBMS** (Database Management System) | **Software** yang mengelola database | Petugas arsip yang mengatur lemari |
| **RDBMS** (Relational DBMS) | DBMS dengan model **tabel + relasi** | Petugas arsip yang juga tahu hubungan antar dokumen |

**SQL Server, Oracle, PostgreSQL, MySQL** semuanya RDBMS. Mereka beda *brand* tapi konsepnya mirip.

```mermaid
flowchart LR
    Anda[Anda / Aplikasi] -->|kirim perintah SQL| DBMS[DBMS<br/>cth: SQL Server]
    DBMS -->|kelola| DB[(Database<br/>file di disk)]
    DBMS -->|kembalikan hasil| Anda
```

📖 [Explore relational data concepts](https://learn.microsoft.com/training/modules/explore-relational-data-offerings/) · [Describe concepts of relational data](https://learn.microsoft.com/training/modules/describe-concepts-of-relational-data/)

---

## 0.2 Apa itu SQL Server?

**SQL Server** = produk RDBMS dari Microsoft. Sudah ada sejak 1989. Saat ini versi terbaru adalah **SQL Server 2025**.

```mermaid
flowchart TB
    subgraph SQLServer[SQL Server Product]
        Engine[Database Engine<br/>otak yang mengelola data]
        Agent[SQL Server Agent<br/>scheduler untuk job otomatis]
        SSAS[Analysis Services<br/>untuk analytics/cube]
        SSIS[Integration Services<br/>untuk ETL]
        SSRS[Reporting Services<br/>untuk laporan]
    end

    Engine -.->|paling penting| Focus[Yang kita pelajari<br/>di learning plan ini]
```

> 💡 Untuk learning plan ini, fokus **utama** adalah **Database Engine**. Komponen lain (SSAS, SSIS, SSRS) di luar scope.

### "SQL" itu apa?

**SQL** = **S**tructured **Q**uery **L**anguage = bahasa standar untuk berkomunikasi dengan database. Dibuat tahun 1970-an.

**T-SQL** = **T**ransact-**SQL** = dialek SQL yang dipakai SQL Server (extension dari SQL standar dengan tambahan fitur Microsoft).

```sql
-- Contoh perintah SQL paling sederhana
SELECT 'Halo Dunia';
```

Ini perintah valid SQL Server. Hasilnya menampilkan teks "Halo Dunia".

📖 [What is SQL Server?](https://learn.microsoft.com/sql/sql-server/what-is-sql-server) · [Introduction to SQL Server 2022](https://learn.microsoft.com/training/modules/introduction-to-sql-server-2022/)

---

## 0.3 Edisi SQL Server

SQL Server punya beberapa edisi dengan harga & fitur berbeda:

| Edisi | Harga | Untuk siapa | Catatan |
|---|---|---|---|
| **Developer** | **GRATIS** | Developer/learning | **Fitur lengkap (sama Enterprise)**, tapi tidak boleh untuk produksi. **Pilih ini untuk belajar!** |
| **Express** | **GRATIS** | App kecil produksi | Database max 10 GB, RAM max 1.4 GB. |
| **Web** | Murah | Hosting web | Untuk web app shared hosting. |
| **Standard** | Berbayar | Bisnis menengah | Sebagian besar fitur, RAM max 128 GB. |
| **Enterprise** | Mahal | Enterprise | Semua fitur, scalability tanpa batas. |

⚠️ Untuk learning plan ini, **install Developer Edition** (gratis, fitur penuh).

📖 [Editions of SQL Server 2022](https://learn.microsoft.com/sql/sql-server/editions-and-components-of-sql-server-2022) · [Editions of SQL Server 2025](https://learn.microsoft.com/sql/sql-server/editions-and-components-of-sql-server-2025)

---

## 0.4 Tools — Apa yang Dipakai untuk Berinteraksi?

Anda tidak ngetik SQL langsung di "engine". Anda butuh **client tool**:

```mermaid
flowchart LR
    You[Anda] --> Tool{Pilih tool}
    Tool --> SSMS[SSMS<br/>SQL Server Management Studio<br/>Windows only<br/>⭐ standar industri]
    Tool --> VSC[VS Code mssql ext<br/>cross-platform<br/>⭐ pengganti ADS]
    Tool --> CLI[sqlcmd<br/>command line]

    SSMS & VSC & CLI -->|TDS protocol| Server[SQL Server]
```

### Rekomendasi
- **Windows** → install **SSMS** (paling lengkap, paling banyak referensi tutorial).
- **macOS / Linux / cross-platform** → pakai **VS Code + mssql extension** (rekomendasi resmi Microsoft).
- Untuk script otomatis → **sqlcmd**.

> ⚠️ **Azure Data Studio sudah pensiun (retired) per 28 Februari 2026.** Tidak ada update / security fix lagi. Pengganti resmi: **VS Code + MSSQL extension**.

📖 [Download SSMS](https://learn.microsoft.com/ssms/download-sql-server-management-studio-ssms) · [Quickstart: connect & query with SSMS](https://learn.microsoft.com/ssms/quickstarts/ssms-connect-query-sql-server) · [Connect with sqlcmd](https://learn.microsoft.com/sql/tools/sqlcmd/sqlcmd-connect-database-engine)

---

## 0.5 Install & Sample Database

### Step 1 — Install SQL Server Developer
- **Windows**: download dari learn.microsoft.com/sql.
- **macOS** (Apple Silicon/Intel): pakai Docker:
  ```bash
  docker pull mcr.microsoft.com/mssql/server:2022-latest
  docker run -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=YourStrong!Passw0rd" \
      -p 1433:1433 --name sqlserver -d mcr.microsoft.com/mssql/server:2022-latest
  ```
- **Linux**: ikuti panduan Microsoft.

### Step 2 — Install SSMS (Windows) atau VS Code + mssql (Mac/Linux)

### Step 3 — Restore AdventureWorks
**AdventureWorks** = sample database resmi Microsoft yang berisi data toko sepeda fiktif. Kita pakai banyak di lab.

```sql
-- Setelah restore, cek isinya
USE AdventureWorks2022;
SELECT TOP 5 * FROM Person.Person;
SELECT TOP 5 * FROM Sales.SalesOrderHeader;
```

📖 [AdventureWorks install & configure](https://learn.microsoft.com/sql/samples/adventureworks-install-configure)

---

## 0.6 Anatomy — Apa Isinya Database?

```mermaid
flowchart TB
    Server[SQL Server Instance]
    Server --> DB1[(Database: AdventureWorks)]
    Server --> DB2[(Database: WideWorldImporters)]
    Server --> DB3[(System DBs)]

    DB1 --> S1[Schema: Sales]
    DB1 --> S2[Schema: Person]
    DB1 --> S3[Schema: HumanResources]
    DB1 --> S4[Schema: dbo]

    S1 --> T1[Table: Customer]
    S1 --> T2[Table: SalesOrderHeader]
    S1 --> T3[Table: SalesOrderDetail]
    S1 --> V1[View: vSalesPerson]
    S1 --> SP1[Stored Procedure: uspGetOrders]

    T1 --> Cols[Columns:<br/>CustomerID INT<br/>FirstName NVARCHAR<br/>Email NVARCHAR<br/>...]
    T1 --> Rows[Rows: data baris<br/>1, 'Budi', 'budi@x.com'<br/>2, 'Siti', 'siti@x.com'<br/>...]
```

### Penjelasan setiap level

| Level | Analogi | Contoh |
|---|---|---|
| **Instance** | Sebuah "server" SQL Server (proses) | Komputer Anda yang menjalankan SQL Server |
| **Database** | Lemari arsip terpisah | `AdventureWorks` |
| **Schema** | Folder di dalam lemari | `Sales`, `Person`, `dbo` (default) |
| **Table** | Lembar Excel | `Sales.Customer` |
| **Column** | Kolom di Excel | `CustomerID`, `FirstName` |
| **Row** | Baris di Excel | Satu data customer |

> 💡 Cara baca nama: `Database.Schema.Table` → cth `AdventureWorks.Sales.Customer`. Atau cukup `Sales.Customer` jika sudah `USE AdventureWorks;`.

---

## 0.7 Tipe Data — Pilih yang Tepat

Setiap kolom **wajib** punya tipe data. Pilihan ini sangat memengaruhi storage dan performa.

### Kategori utama

```mermaid
flowchart TB
    Types[Tipe Data SQL Server]
    Types --> Num[Numerik]
    Types --> Str[String / Text]
    Types --> Date[Date & Time]
    Types --> Bin[Binary]
    Types --> Lain[Lain-lain]

    Num --> Int[INT family<br/>BIT TINYINT SMALLINT INT BIGINT]
    Num --> Dec[Pecahan presisi<br/>DECIMAL NUMERIC MONEY]
    Num --> Float[Pecahan aproksimasi<br/>FLOAT REAL]

    Str --> Char[Tetap panjang<br/>CHAR NCHAR]
    Str --> VChar[Variabel<br/>VARCHAR NVARCHAR]
    Str --> Big[Sangat besar<br/>VARCHAR MAX NVARCHAR MAX]

    Date --> Dt1[DATE]
    Date --> Dt2[DATETIME2]
    Date --> Dt3[DATETIMEOFFSET]
    Date --> Dt4[TIME]

    Bin --> VB[VARBINARY MAX<br/>file/gambar]

    Lain --> Bool[BIT<br/>0 atau 1]
    Lain --> UID[UNIQUEIDENTIFIER<br/>UUID]
    Lain --> XML[XML / JSON / SPATIAL]
```

### Aturan praktis pemula

| Anda mau simpan | Pakai | Bukan | Kenapa |
|---|---|---|---|
| ID auto-increment | `INT IDENTITY` | `BIGINT` | Hemat storage (4 vs 8 byte) |
| ID > 2 miliar | `BIGINT IDENTITY` | `INT` | INT habis di 2.1 miliar |
| Nama orang | `NVARCHAR(100)` | `VARCHAR(MAX)` | Unicode + ukuran spesifik |
| Email | `NVARCHAR(200)` | `VARCHAR(MAX)` | Sama |
| Boolean Y/N | `BIT` | `CHAR(1)` | 1 byte vs 1 byte tapi semantik jelas |
| Uang | `DECIMAL(18,2)` | `FLOAT` | FLOAT ada error pembulatan |
| Tanggal lahir | `DATE` | `DATETIME` | Cuma butuh tanggal |
| Tanggal & jam | `DATETIME2(0)` | `DATETIME` | DATETIME2 lebih akurat & hemat |
| Tanggal dengan timezone | `DATETIMEOFFSET` | `DATETIME` | Offset timezone tersimpan |
| Foto / dokumen | `VARBINARY(MAX)` | gunakan FileTable atau Blob | Tergantung use case |

⚠️ **Common mistake pemula**: pakai `NVARCHAR(MAX)` untuk semua text. Boros storage, index susah, sort lambat. Pakai panjang spesifik kalau tahu maksimumnya.

⚠️ **`N'string'`** = literal Unicode (NCHAR/NVARCHAR). **`'string'`** = ASCII (CHAR/VARCHAR). Kalau kolom NVARCHAR, gunakan `N'…'` supaya tidak ada implicit conversion.

```sql
-- Contoh tabel dengan tipe data tepat
CREATE TABLE Customer (
    CustomerId   INT IDENTITY(1,1)  NOT NULL PRIMARY KEY,
    FirstName    NVARCHAR(50)       NOT NULL,
    LastName     NVARCHAR(50)       NOT NULL,
    Email        NVARCHAR(200)      NOT NULL,
    BirthDate    DATE               NULL,
    IsActive     BIT                NOT NULL DEFAULT 1,
    Balance      DECIMAL(18, 2)     NOT NULL DEFAULT 0,
    CreatedAt    DATETIME2(0)       NOT NULL DEFAULT SYSUTCDATETIME()
);
```

📖 [Data types (T-SQL)](https://learn.microsoft.com/sql/t-sql/data-types/data-types-transact-sql)

---

## 0.8 Primary Key, Foreign Key, Constraint

### Primary Key (PK)
Kolom yang **unik** mengidentifikasi setiap baris. Tidak boleh NULL, tidak boleh duplikat.

```sql
CREATE TABLE Customer (
    CustomerId INT IDENTITY(1,1) PRIMARY KEY,  -- PK
    Email NVARCHAR(200) NOT NULL
);
```

### Foreign Key (FK)
Kolom yang **merujuk** ke PK tabel lain. Membentuk relasi.

```sql
CREATE TABLE [Order] (
    OrderId INT IDENTITY(1,1) PRIMARY KEY,
    CustomerId INT NOT NULL
        REFERENCES Customer(CustomerId),  -- FK ke Customer
    OrderDate DATE NOT NULL,
    Total DECIMAL(18,2) NOT NULL
);
```

### Diagram relasi

```mermaid
erDiagram
    Customer ||--o{ Order : "memiliki banyak"
    Order ||--|{ OrderItem : "berisi"
    Product ||--o{ OrderItem : "terjual sebagai"

    Customer {
        int CustomerId PK
        nvarchar FirstName
        nvarchar Email "UNIQUE"
    }
    Order {
        int OrderId PK
        int CustomerId FK
        date OrderDate
        decimal Total
    }
    OrderItem {
        int OrderItemId PK
        int OrderId FK
        int ProductId FK
        int Qty
    }
    Product {
        int ProductId PK
        nvarchar Name
        decimal Price
    }
```

Cara baca:
- `||--o{` = "satu" Customer punya "nol atau banyak" Order.
- `||--|{` = "satu" Order punya "satu atau banyak" OrderItem.

### Constraint Lain

| Constraint | Fungsi | Contoh |
|---|---|---|
| `NOT NULL` | Kolom wajib ada nilai | `Name NVARCHAR(100) NOT NULL` |
| `UNIQUE` | Nilai harus unik | `Email NVARCHAR(200) UNIQUE` |
| `CHECK` | Validasi nilai | `Age INT CHECK (Age >= 0)` |
| `DEFAULT` | Nilai default jika kosong | `CreatedAt DATETIME2 DEFAULT SYSUTCDATETIME()` |

📖 [Primary and foreign key constraints](https://learn.microsoft.com/sql/relational-databases/tables/primary-and-foreign-key-constraints)

---

## 0.9 T-SQL Crash Course

### SELECT — Membaca Data

```sql
-- Ambil semua kolom, semua baris
SELECT * FROM Sales.Customer;

-- Ambil kolom tertentu
SELECT CustomerID, AccountNumber FROM Sales.Customer;

-- Filter dengan WHERE
SELECT * FROM Sales.Customer WHERE TerritoryID = 1;

-- Urutkan
SELECT * FROM Sales.Customer ORDER BY ModifiedDate DESC;

-- Batasi jumlah baris
SELECT TOP 10 * FROM Sales.Customer;
```

### Operator WHERE umum

| Operator | Contoh |
|---|---|
| `=` `<>` `>` `<` `>=` `<=` | `WHERE Age >= 18` |
| `BETWEEN … AND …` | `WHERE OrderDate BETWEEN '2024-01-01' AND '2024-12-31'` |
| `IN (…)` | `WHERE Status IN ('A','B','C')` |
| `LIKE` | `WHERE Name LIKE 'Bud%'` (mulai dengan Bud) |
| `IS NULL` / `IS NOT NULL` | `WHERE Email IS NULL` |
| `AND` `OR` `NOT` | `WHERE Age >= 18 AND IsActive = 1` |

### INSERT — Menambah Data

```sql
INSERT INTO Customer (FirstName, LastName, Email)
VALUES ('Budi', 'Santoso', 'budi@example.com');

-- Insert banyak baris sekaligus
INSERT INTO Customer (FirstName, LastName, Email) VALUES
    ('Ani', 'Wijaya', 'ani@example.com'),
    ('Citra', 'Lestari', 'citra@example.com');
```

### UPDATE — Mengubah Data

```sql
UPDATE Customer
SET Email = 'budi.baru@example.com'
WHERE CustomerId = 1;
```

⚠️ **JANGAN LUPA WHERE!** Tanpa WHERE, **semua baris** akan ter-update. Kalau lupa, harus restore dari backup.

### DELETE — Menghapus Data

```sql
DELETE FROM Customer WHERE CustomerId = 1;
```

⚠️ Sama: **WAJIB pakai WHERE** kecuali memang ingin hapus semua.

💡 **Tips aman**: sebelum UPDATE/DELETE, coba dulu `SELECT` dengan WHERE yang sama untuk memastikan baris yang ditarget benar.

```sql
-- 1. Cek dulu (aman)
SELECT * FROM Customer WHERE CustomerId = 1;

-- 2. Baru update / delete
UPDATE Customer SET Email = '...' WHERE CustomerId = 1;
```

📖 [Lesson 1: Create and query database objects](https://learn.microsoft.com/sql/t-sql/lesson-1-creating-database-objects) · [SELECT (T-SQL)](https://learn.microsoft.com/sql/t-sql/queries/select-transact-sql) · [SELECT examples](https://learn.microsoft.com/sql/t-sql/queries/select-examples-transact-sql)

---

## 0.10 JOIN — Menggabungkan Tabel

Database relasional menyimpan data terpisah per tabel. **JOIN** menggabungkannya kembali.

### Tipe JOIN

```mermaid
flowchart TB
    J[JOIN Types]
    J --> Inner[INNER JOIN<br/>hanya yang match di KEDUA tabel]
    J --> Left[LEFT JOIN<br/>semua dari kiri + match dari kanan<br/>NULL jika tidak ada]
    J --> Right[RIGHT JOIN<br/>kebalikan LEFT<br/>jarang dipakai]
    J --> Full[FULL JOIN<br/>semua dari kedua tabel]
    J --> Cross[CROSS JOIN<br/>cartesian: semua x semua<br/>hati-hati hasil ledakan]
```

### Visualisasi Tipe JOIN

Bayangkan dua tabel sebagai dua himpunan **A** (kiri) dan **B** (kanan) yang saling berpotongan. Diagram klasik di bawah ini meringkas semua tipe JOIN:

<p align="center">
  <img src="assets/sql-joins.svg" alt="SQL Joins Venn Diagram" width="640">
</p>

<sub>Sumber gambar: [SQL Joins.svg](https://commons.wikimedia.org/wiki/File:SQL_Joins.svg) oleh Arbeck, lisensi [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), via Wikimedia Commons. Disimpan lokal di [`assets/sql-joins.svg`](assets/sql-joins.svg).</sub>

| JOIN | Bagian yang diambil | Setara himpunan | Baris dari sisi yang tak match |
|---|---|---|---|
| `INNER JOIN` | Hanya **irisan** | A ∩ B | dibuang |
| `LEFT JOIN` | Semua **A** + irisan | A | kolom B = `NULL` |
| `RIGHT JOIN` | Semua **B** + irisan | B | kolom A = `NULL` |
| `FULL OUTER JOIN` | **Semua** A & B | A ∪ B | sisi tak match = `NULL` |
| `CROSS JOIN` | Cartesian product | A × B | tidak ada kondisi join |

### Contoh

```sql
-- INNER JOIN: hanya order yang punya customer (dan customer yang punya order)
SELECT
    c.FirstName + ' ' + c.LastName AS Nama,
    o.OrderId,
    o.Total
FROM Customer c
INNER JOIN [Order] o ON o.CustomerId = c.CustomerId;

-- LEFT JOIN: semua customer, walau belum pernah order
SELECT
    c.FirstName + ' ' + c.LastName AS Nama,
    o.OrderId,         -- NULL kalau belum pernah order
    o.Total
FROM Customer c
LEFT JOIN [Order] o ON o.CustomerId = c.CustomerId;
```

### Multi-table JOIN

```sql
SELECT
    c.FirstName,
    o.OrderDate,
    p.Name AS ProductName,
    oi.Qty
FROM Customer c
INNER JOIN [Order] o ON o.CustomerId = c.CustomerId
INNER JOIN OrderItem oi ON oi.OrderId = o.OrderId
INNER JOIN Product p ON p.ProductId = oi.ProductId
WHERE o.OrderDate >= '2024-01-01';
```

📖 [Joins (SQL Server)](https://learn.microsoft.com/sql/relational-databases/performance/joins) · [FROM clause + JOIN](https://learn.microsoft.com/sql/t-sql/queries/from-transact-sql) · [Tutorial: SQL Joins](https://learn.microsoft.com/training/azure-databases/postgresql/basic-sql-join-tables/)

---

## 0.11 Aggregate, GROUP BY, HAVING

**Aggregate function** = "merangkum" banyak baris menjadi 1 nilai.

| Fungsi | Artinya |
|---|---|
| `COUNT(*)` | Jumlah baris |
| `COUNT(col)` | Jumlah baris dengan col tidak NULL |
| `SUM(col)` | Total |
| `AVG(col)` | Rata-rata |
| `MIN(col)` / `MAX(col)` | Terkecil / terbesar |

### Contoh sederhana

```sql
SELECT COUNT(*) AS TotalOrder FROM [Order];
-- Hasil: 1 baris, 1 angka

SELECT SUM(Total) AS Pendapatan FROM [Order] WHERE OrderDate >= '2024-01-01';
```

### GROUP BY — agregat per grup

```sql
-- Total pendapatan PER customer
SELECT
    CustomerId,
    COUNT(*)    AS JumlahOrder,
    SUM(Total)  AS Pendapatan
FROM [Order]
GROUP BY CustomerId;
```

### HAVING — filter setelah grouping

```sql
-- Customer yang pendapatannya > 1 juta
SELECT
    CustomerId,
    SUM(Total) AS Pendapatan
FROM [Order]
GROUP BY CustomerId
HAVING SUM(Total) > 1000000;
```

### Beda WHERE vs HAVING

```mermaid
flowchart LR
    Tabel[(Tabel)] --> Where[WHERE<br/>filter PER BARIS<br/>sebelum aggregate]
    Where --> Group[GROUP BY<br/>kelompokkan]
    Group --> Having[HAVING<br/>filter PER GRUP<br/>setelah aggregate]
    Having --> Hasil[Hasil]
```

📖 [GROUP BY](https://learn.microsoft.com/sql/t-sql/queries/select-group-by-transact-sql) · [Tutorial: aggregate & grouping](https://learn.microsoft.com/training/azure-databases/postgresql/basic-sql-aggregate-functions-grouping/)

---

## 0.12 Subquery & CTE

### Subquery — query di dalam query

```sql
-- Customer yang pernah order > 1 juta
SELECT *
FROM Customer
WHERE CustomerId IN (
    SELECT CustomerId
    FROM [Order]
    GROUP BY CustomerId
    HAVING SUM(Total) > 1000000
);
```

### CTE (Common Table Expression) — subquery yang lebih mudah dibaca

```sql
WITH BigSpenders AS (
    SELECT CustomerId, SUM(Total) AS TotalSpent
    FROM [Order]
    GROUP BY CustomerId
    HAVING SUM(Total) > 1000000
)
SELECT c.FirstName, b.TotalSpent
FROM Customer c
INNER JOIN BigSpenders b ON b.CustomerId = c.CustomerId
ORDER BY b.TotalSpent DESC;
```

CTE lebih disukai karena:
- ✅ Lebih mudah dibaca (top-down).
- ✅ Bisa di-reuse beberapa kali di query yang sama.
- ✅ Bisa **rekursif** (cth navigasi tree manager-employee).

📖 [WITH common_table_expression](https://learn.microsoft.com/sql/t-sql/queries/with-common-table-expression-transact-sql)

---

## 0.13 Built-in Functions

SQL Server punya **ratusan** built-in function. Yang paling sering dipakai:

### String

```sql
SELECT
    UPPER('budi'),                      -- 'BUDI'
    LOWER('BUDI'),                      -- 'budi'
    LEN('Hello'),                       -- 5
    LEFT('Hello World', 5),             -- 'Hello'
    RIGHT('Hello World', 5),            -- 'World'
    SUBSTRING('Hello World', 7, 5),     -- 'World'
    REPLACE('Hello', 'l', 'L'),         -- 'HeLLo'
    TRIM('   spasi   '),                -- 'spasi'
    CONCAT('Halo, ', 'Budi'),           -- 'Halo, Budi'
    CONCAT_WS(' ', 'A','B','C');        -- 'A B C'
```

### Date

```sql
SELECT
    GETDATE(),                          -- waktu sekarang (server local)
    SYSUTCDATETIME(),                   -- waktu UTC sekarang ⭐ recommended
    YEAR(GETDATE()),                    -- 2026
    MONTH(GETDATE()),                   -- 4
    DAY(GETDATE()),                     -- 29
    DATEADD(DAY, 7, GETDATE()),         -- tambah 7 hari
    DATEDIFF(DAY, '2024-01-01', GETDATE()),  -- selisih hari
    FORMAT(GETDATE(), 'yyyy-MM-dd');    -- format string
```

### Math

```sql
SELECT
    ABS(-15),                           -- 15
    ROUND(3.14159, 2),                  -- 3.14
    CEILING(3.1),                       -- 4
    FLOOR(3.9),                         -- 3
    POWER(2, 10),                       -- 1024
    SQRT(16);                           -- 4
```

📖 [Date & time functions](https://learn.microsoft.com/sql/t-sql/functions/date-and-time-data-types-and-functions-transact-sql) · [DATEADD](https://learn.microsoft.com/sql/t-sql/functions/dateadd-transact-sql) · [CONCAT](https://learn.microsoft.com/sql/t-sql/functions/concat-transact-sql)

---

## 0.14 NULL — "Tidak Diketahui"

`NULL` ≠ 0. NULL ≠ string kosong (`''`). NULL artinya **tidak ada nilai / belum tahu**.

```mermaid
flowchart LR
    Q[NULL = NULL?] -->|❌ Bukan TRUE| R[Hasilnya NULL juga!]
    Q2[NULL = anything] -->|❌| R
    Cek[Mau cek NULL?] -->|✅| IS[Pakai IS NULL atau IS NOT NULL]
```

### Aturan penting

```sql
-- ❌ SALAH
SELECT * FROM Customer WHERE Email = NULL;

-- ✅ BENAR
SELECT * FROM Customer WHERE Email IS NULL;

-- Aritmatika dengan NULL = NULL
SELECT 5 + NULL;           -- NULL (bukan 5!)
SELECT 'Halo ' + NULL;     -- NULL

-- ISNULL: ganti NULL dengan default
SELECT ISNULL(Email, '(no email)') FROM Customer;

-- COALESCE: ambil yang pertama bukan NULL
SELECT COALESCE(MobilePhone, HomePhone, '(no phone)') FROM Customer;
```

📖 [IS NULL](https://learn.microsoft.com/sql/t-sql/queries/is-null-transact-sql) · [ISNULL](https://learn.microsoft.com/sql/t-sql/functions/isnull-transact-sql) · [Handle null values](https://learn.microsoft.com/sql/connect/ado-net/sql/handle-null-values)

---

## 0.15 CASE / IIF / COALESCE

### CASE — if-then-else SQL

```sql
SELECT
    FirstName,
    Balance,
    CASE
        WHEN Balance >= 1000000 THEN 'VIP'
        WHEN Balance >= 100000  THEN 'Gold'
        WHEN Balance >= 10000   THEN 'Silver'
        ELSE 'Bronze'
    END AS Tier
FROM Customer;
```

### IIF — versi singkat untuk 2 cabang

```sql
SELECT FirstName, IIF(IsActive = 1, 'Aktif', 'Nonaktif') AS Status
FROM Customer;
```

### COALESCE vs ISNULL
- `ISNULL(a, b)` — hanya 2 argumen.
- `COALESCE(a, b, c, ...)` — banyak argumen, ANSI standard.

📖 [CASE](https://learn.microsoft.com/sql/t-sql/language-elements/case-transact-sql) · [IIF](https://learn.microsoft.com/sql/t-sql/functions/logical-functions-iif-transact-sql) · [COALESCE](https://learn.microsoft.com/sql/t-sql/language-elements/coalesce-transact-sql)

---

## 0.16 Window Functions — "Hitung Sambil Lihat Sekitar"

Window function = aggregate yang **tidak menggabungkan baris**, tapi tetap menghitung relatif terhadap "window" tertentu.

```sql
-- Ranking customer berdasarkan total pembelian
SELECT
    CustomerId,
    SUM(Total) AS TotalSpent,
    RANK() OVER (ORDER BY SUM(Total) DESC) AS PeringkatSeluruh
FROM [Order]
GROUP BY CustomerId;

-- Nomor urut dalam grup
SELECT
    OrderId,
    CustomerId,
    OrderDate,
    ROW_NUMBER() OVER (PARTITION BY CustomerId ORDER BY OrderDate) AS UrutOrderPerCustomer
FROM [Order];

-- Running total
SELECT
    OrderDate,
    Total,
    SUM(Total) OVER (ORDER BY OrderDate ROWS UNBOUNDED PRECEDING) AS RunningTotal
FROM [Order];
```

| Function | Untuk apa |
|---|---|
| `ROW_NUMBER()` | Nomor urut unik |
| `RANK()` / `DENSE_RANK()` | Ranking (dengan/tanpa skip nomor saat tie) |
| `LAG()` / `LEAD()` | Akses baris sebelumnya / berikutnya |
| `SUM/AVG/COUNT … OVER (…)` | Agregat geser |

📖 [OVER clause](https://learn.microsoft.com/sql/t-sql/queries/select-over-clause-transact-sql) · [Ranking functions](https://learn.microsoft.com/sql/t-sql/functions/ranking-functions-transact-sql)

---

## 0.17 View & Stored Procedure

### View — query yang disimpan & dipakai seperti tabel

```sql
CREATE VIEW vActiveCustomerOrders AS
SELECT c.CustomerId, c.FirstName, o.OrderDate, o.Total
FROM Customer c
INNER JOIN [Order] o ON o.CustomerId = c.CustomerId
WHERE c.IsActive = 1;

-- Pakai
SELECT * FROM vActiveCustomerOrders WHERE Total > 1000000;
```

### Stored Procedure (SP) — "fungsi" tersimpan dengan parameter

```sql
CREATE OR ALTER PROCEDURE GetCustomerOrders
    @CustomerId INT,
    @SinceDate DATE = '2024-01-01'    -- default
AS
BEGIN
    SET NOCOUNT ON;     -- praktek baik (lihat Phase 4)

    SELECT OrderId, OrderDate, Total
    FROM [Order]
    WHERE CustomerId = @CustomerId
      AND OrderDate >= @SinceDate
    ORDER BY OrderDate;
END;
GO

-- Eksekusi
EXEC GetCustomerOrders @CustomerId = 1;
EXEC GetCustomerOrders @CustomerId = 1, @SinceDate = '2025-01-01';
```

Kenapa pakai SP?
- ✅ Logic terpusat di database.
- ✅ Lebih aman dari SQL injection (parameterized).
- ✅ Plan di-cache → biasanya lebih cepat.

📖 [CREATE VIEW](https://learn.microsoft.com/sql/t-sql/statements/create-view-transact-sql) · [Create a stored procedure](https://learn.microsoft.com/sql/relational-databases/stored-procedures/create-a-stored-procedure) · [CREATE PROCEDURE](https://learn.microsoft.com/sql/t-sql/statements/create-procedure-transact-sql)

---

## 0.18 Transaction & ACID

**Transaction** = sekumpulan operasi yang dieksekusi sebagai **satu kesatuan** — semua sukses, atau semua dibatalkan.

### Contoh klasik: transfer uang

```sql
BEGIN TRANSACTION;

UPDATE Account SET Balance = Balance - 100000 WHERE Id = 1;  -- debit
UPDATE Account SET Balance = Balance + 100000 WHERE Id = 2;  -- credit

-- Jika kedua sukses
COMMIT TRANSACTION;

-- Jika ada error
-- ROLLBACK TRANSACTION;
```

⚠️ Bayangkan jika listrik mati setelah debit tapi sebelum credit. Tanpa transaction, uang **menghilang**! Dengan transaction, semua di-rollback otomatis.

### Versi production-grade dengan TRY/CATCH

```sql
BEGIN TRY
    BEGIN TRANSACTION;

    UPDATE Account SET Balance = Balance - 100000 WHERE Id = 1;
    UPDATE Account SET Balance = Balance + 100000 WHERE Id = 2;

    COMMIT TRANSACTION;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK TRANSACTION;
    THROW;       -- naikkan error ke caller
END CATCH;
```

### ACID — 4 Jaminan Transaction

```mermaid
flowchart LR
    ACID[ACID]
    ACID --> A[A: Atomicity<br/>Semua atau tidak sama sekali]
    ACID --> C[C: Consistency<br/>Database tetap valid sesuai aturan]
    ACID --> I[I: Isolation<br/>Transaksi paralel tidak saling kacau]
    ACID --> D[D: Durability<br/>Setelah COMMIT, data tahan crash]
```

📖 [Transactions (T-SQL)](https://learn.microsoft.com/sql/t-sql/language-elements/transactions-transact-sql) · [BEGIN TRANSACTION](https://learn.microsoft.com/sql/t-sql/language-elements/begin-transaction-transact-sql) · [COMMIT](https://learn.microsoft.com/sql/t-sql/language-elements/commit-transaction-transact-sql) · [ROLLBACK](https://learn.microsoft.com/sql/t-sql/language-elements/rollback-transaction-transact-sql)

---

## 0.19 Lock, Block, Deadlock

Untuk menjamin **Isolation**, SQL Server pakai **lock**.

### Tipe lock dasar (sederhana)

| Mode | Singkatan | Artinya |
|---|---|---|
| **Shared** | S | "Saya lagi baca, jangan diubah dulu" |
| **eXclusive** | X | "Saya lagi update, semua orang tunggu" |
| **Update** | U | Transisi sebelum X (cegah deadlock konversi) |
| **Intent** | IS, IX | "Saya berniat lock di level lebih dalam" |

### Compatibility matrix

|     | S    | U    | X    |
|-----|------|------|------|
| S   | ✅ ya | ✅ ya | ❌ tidak |
| U   | ✅ ya | ❌ tidak | ❌ tidak |
| X   | ❌ tidak | ❌ tidak | ❌ tidak |

### Blocking — wajar tapi harus singkat

```mermaid
sequenceDiagram
    participant A as Sesi A (UPDATE)
    participant Row as Baris #1
    participant B as Sesi B (SELECT)

    A->>Row: ambil X lock
    B->>Row: minta S lock → tunggu
    Note over B: BLOCKED
    A->>Row: COMMIT, release X
    Row-->>B: dapat S lock, jalan
```

### Deadlock — saling tunggu

```mermaid
sequenceDiagram
    participant A
    participant T1 as Tabel Account
    participant T2 as Tabel Audit
    participant B

    A->>T1: UPDATE Account (X lock)
    B->>T2: UPDATE Audit (X lock)
    A->>T2: minta UPDATE Audit (tunggu B)
    B->>T1: minta UPDATE Account (tunggu A)
    Note over A,B: 💀 DEADLOCK!<br/>SQL detect → pilih victim<br/>biasanya yang cost-nya lebih rendah → ROLLBACK
```

💡 SQL Server otomatis deteksi deadlock setiap ~5 detik dan pilih *victim*. Aplikasi yang baik harus siap **retry** transaction yang gagal karena deadlock (error 1205).

📖 [Transaction locking & row versioning guide](https://learn.microsoft.com/sql/relational-databases/sql-server-transaction-locking-and-row-versioning-guide) · [Understand & resolve blocking](https://learn.microsoft.com/troubleshoot/sql/database-engine/performance/understand-resolve-blocking)

---

## 0.20 Isolation Level

Kontrol seberapa **ketat** transaksi melihat perubahan transaksi lain.

### Fenomena yang dihindari

| Fenomena | Penjelasan |
|---|---|
| **Dirty Read** | Baca data yang **belum di-commit** sesi lain |
| **Non-repeatable Read** | Baca baris sama dua kali → hasil beda (sesi lain update) |
| **Phantom Read** | Baca range dua kali → muncul/hilang baris (sesi lain insert/delete) |

### Level

```mermaid
flowchart LR
    RU[READ UNCOMMITTED<br/>paling longgar<br/>boleh dirty read] -->|lebih ketat| RC
    RC[READ COMMITTED<br/>default SQL Server<br/>tidak dirty read] -->|alternatif| RCSI
    RC -->|lebih ketat| RR
    RCSI[READ COMMITTED SNAPSHOT<br/>RCSI<br/>pakai version store<br/>tidak blocking] --> SNAP
    RR[REPEATABLE READ<br/>baca ulang = sama] -->|lebih ketat| SER
    SNAP[SNAPSHOT<br/>konsisten sepanjang txn]
    SER[SERIALIZABLE<br/>paling ketat<br/>seperti antrian]
```

| Level | Dirty | Non-repeatable | Phantom | Performa |
|---|---|---|---|---|
| READ UNCOMMITTED | ✅ Boleh | ✅ | ✅ | Tercepat tapi data bisa salah |
| **READ COMMITTED** (default) | ❌ | ✅ | ✅ | OK, bisa blocking |
| **RCSI** ⭐ | ❌ | ✅ | ✅ | **Recommended OLTP** — baca tidak block writer |
| SNAPSHOT | ❌ | ❌ | ❌ | Konsisten, butuh version store |
| REPEATABLE READ | ❌ | ❌ | ✅ | Banyak lock |
| SERIALIZABLE | ❌ | ❌ | ❌ | Paling banyak lock, paling lambat |

### Aktifkan RCSI (sangat direkomendasikan)

```sql
ALTER DATABASE MyDb SET READ_COMMITTED_SNAPSHOT ON;
```

Setelah ini, READ COMMITTED otomatis pakai version store → SELECT tidak akan blocking UPDATE.

⚠️ Trade-off: tempdb workload bertambah karena version store di sana.

📖 [Transaction isolation levels](https://learn.microsoft.com/sql/t-sql/language-elements/transaction-isolation-levels) · [SET TRANSACTION ISOLATION LEVEL](https://learn.microsoft.com/sql/t-sql/statements/set-transaction-isolation-level-transact-sql)

---

## 0.21 Index — Pengenalan

**Tanpa index**: SQL harus baca **semua baris** untuk cari satu (Table Scan). Bayangkan cari "Bab 7" di buku 1000 halaman tanpa daftar isi.

**Dengan index**: navigasi cepat ke baris yang dituju (Index Seek). Mirip pakai daftar isi.

```mermaid
flowchart LR
    Q[WHERE Email='budi@x.com']
    Q -->|tanpa index| Scan[Table Scan<br/>baca SEMUA baris<br/>1 juta reads]
    Q -->|dengan index pada Email| Seek[Index Seek<br/>~3-4 reads]
```

### Tipe utama

| Tipe | Penjelasan |
|---|---|
| **Clustered Index** | Mengatur **urutan fisik** baris. **Maksimum 1** per tabel. PK biasanya jadi clustered. |
| **Nonclustered Index** | Struktur terpisah, leaf berisi key + pointer ke baris. Sampai 999 per tabel. |
| **Filtered Index** | Index dengan WHERE — cocok untuk subset kecil sering dicari. |
| **Columnstore** | Untuk analytical workload — kompresi 10×. |

### Contoh sederhana

```sql
-- Cek index existing
EXEC sp_helpindex 'Sales.SalesOrderHeader';

-- Buat index baru
CREATE NONCLUSTERED INDEX IX_Customer_Email
    ON Customer(Email);
```

⚠️ Index bukan sihir. Ada trade-off: **insert/update/delete** lebih lambat karena harus update index juga.

> 📚 Detail mendalam ada di **Phase 2 — Indexing & Statistics**.

📖 [Clustered & nonclustered indexes described](https://learn.microsoft.com/sql/relational-databases/indexes/clustered-and-nonclustered-indexes-described) · [Index design guide](https://learn.microsoft.com/sql/relational-databases/sql-server-index-design-guide) · [CREATE INDEX](https://learn.microsoft.com/sql/t-sql/statements/create-index-transact-sql)

---

## 0.22 Execution Plan — Pengenalan

**Execution Plan** = "resep" yang dipilih SQL Server untuk menjalankan query Anda. Ini adalah **alat tuning #1**.

### Cara aktifkan di SSMS

1. Tulis query Anda.
2. Tekan **Ctrl+M** (atau menu **Query → Include Actual Execution Plan**).
3. Jalankan query (F5).
4. Tab **Execution plan** muncul di samping hasil.

### Operator umum yang harus dikenal

```mermaid
flowchart LR
    Plan[Execution Plan]
    Plan --> Scan[Table Scan / Clustered Index Scan<br/>baca semua]
    Plan --> Seek[Index Seek<br/>terarah ⭐]
    Plan --> Lookup[Key Lookup / RID Lookup<br/>ambil kolom tambahan]
    Plan --> NL[Nested Loop Join<br/>cocok untuk sedikit baris]
    Plan --> HJ[Hash Match Join<br/>untuk banyak baris]
    Plan --> MJ[Merge Join<br/>untuk data sudah terurut]
    Plan --> Sort[Sort<br/>mahal jika tanpa index]
    Plan --> Filter[Filter / Compute Scalar]
```

### Cara baca singkat

- **Tebal panah** = banyak data mengalir.
- **% cost** di operator = relative cost.
- **Hover** operator → Estimated vs Actual rows. Jika **beda > 10×** = ada masalah statistik.
- **Warning kuning ⚠️** = perlu perhatian (spill, missing index, implicit conversion).

> 📚 Detail mendalam ada di **Phase 2 & 3**.

📖 [Display & save execution plans](https://learn.microsoft.com/sql/relational-databases/performance/display-and-save-execution-plans) · [Display estimated execution plan](https://learn.microsoft.com/sql/relational-databases/performance/display-the-estimated-execution-plan) · [Display actual execution plan](https://learn.microsoft.com/sql/relational-databases/performance/display-an-actual-execution-plan)

---

## 0.23 System Databases

Setiap instance SQL Server otomatis punya 4 database sistem yang **wajib ada**:

```mermaid
flowchart TB
    SQL[SQL Server Instance]
    SQL --> Master[(master<br/>info instance, login, config)]
    SQL --> Model[(model<br/>template untuk DB baru)]
    SQL --> MSDB[(msdb<br/>SQL Agent jobs, backup history)]
    SQL --> TempDB[(tempdb<br/>tempat kerja sementara)]
    SQL --> User[(database user Anda)]
```

| DB | Fungsi |
|---|---|
| **master** | Metadata instance: login, server config, daftar database lain. **Backup wajib!** |
| **model** | Template — setiap database baru di-clone dari sini. Ubah di sini = berlaku ke DB baru. |
| **msdb** | SQL Server Agent (jobs, schedules), backup history, mail. |
| **tempdb** | Database sementara global. Di-rebuild setiap restart. Tidak perlu di-backup. |

⚠️ **JANGAN** create user table di system database. Selalu di database user Anda sendiri.

📖 [System Databases](https://learn.microsoft.com/sql/relational-databases/databases/system-databases) · [tempdb database](https://learn.microsoft.com/sql/relational-databases/databases/tempdb-database)

---

## 0.24 Wait Statistics — Bahasa Tubuh SQL Server

Saat query *menunggu* sesuatu, SQL Server **mencatat** apa yang ditunggu sebagai **wait type**. Ini titik awal #1 troubleshooting performa.

```mermaid
sequenceDiagram
    participant Q as Query
    participant CPU
    participant Disk
    participant Lock
    participant Mem

    Q->>CPU: butuh CPU
    Note over Q: status: RUNNING
    Q->>Disk: minta data dari disk
    Note over Q: status: SUSPENDED<br/>wait_type: PAGEIOLATCH_SH
    Disk-->>Q: data
    Q->>Lock: minta lock (sesi lain pegang)
    Note over Q: status: SUSPENDED<br/>wait_type: LCK_M_S
```

### Top wait yang sering muncul

| Wait Type | Artinya | Aksi awal |
|---|---|---|
| `PAGEIOLATCH_*` | Nunggu data dari disk | Tambah memory? Index? Storage cepat? |
| `WRITELOG` | Nunggu log file ditulis | Storage log lambat → upgrade |
| `LCK_M_*` | Nunggu lock | Blocking → cek query yang lama |
| `CXPACKET` / `CXCONSUMER` | Paralel query | Setel MAXDOP & cost threshold |
| `SOS_SCHEDULER_YIELD` | Antri CPU | CPU bound → optimasi query / tambah core |
| `RESOURCE_SEMAPHORE` | Nunggu memory grant | Query minta memory besar |
| `PAGELATCH_*` (di tempdb) | Tempdb contention | Tambah file tempdb |
| `ASYNC_NETWORK_IO` | Client lambat ambil data | Bottleneck di aplikasi/network |

### Query top wait

```sql
SELECT TOP 10
    wait_type,
    waiting_tasks_count,
    wait_time_ms / 1000.0 AS wait_seconds,
    (wait_time_ms - signal_wait_time_ms) / 1000.0 AS resource_seconds
FROM sys.dm_os_wait_stats
WHERE wait_type NOT IN ('CLR_AUTO_EVENT','SLEEP_TASK','BROKER_TASK_STOP',
    'XE_DISPATCHER_WAIT','XE_TIMER_EVENT','SQLTRACE_INCREMENTAL_FLUSH_SLEEP',
    'WAITFOR','DIRTY_PAGE_POLL','HADR_FILESTREAM_IOMGR_IOCOMPLETION')
ORDER BY wait_time_ms DESC;
```

> 📚 Detail per wait type dibahas di Phase 4.

📖 [`sys.dm_os_wait_stats`](https://learn.microsoft.com/sql/relational-databases/system-dynamic-management-views/sys-dm-os-wait-stats-transact-sql)

---

## 0.25 DMV — Mata & Telinga Engine

**DMV** = **D**ynamic **M**anagement **V**iew = view sistem (`sys.dm_*`) yang menampilkan kondisi runtime SQL Server. Alat troubleshoot **paling penting**.

### 5 DMV yang wajib hapal

| DMV | Untuk apa |
|---|---|
| `sys.dm_exec_sessions` | Daftar sesi yang terkoneksi |
| `sys.dm_exec_requests` | Query yang sedang berjalan **sekarang** |
| `sys.dm_exec_sql_text(handle)` | Teks SQL dari sql_handle |
| `sys.dm_os_wait_stats` | Wait kumulatif sejak SQL start |
| `sys.dm_db_index_usage_stats` | Statistik pemakaian index |

### Snippet "apa yang sedang jalan"

```sql
SELECT
    r.session_id,
    r.status,
    r.command,
    r.wait_type,
    r.wait_time / 1000.0 AS wait_sec,
    r.blocking_session_id,
    r.cpu_time,
    r.total_elapsed_time / 1000.0 AS elapsed_sec,
    SUBSTRING(t.text,
        (r.statement_start_offset / 2) + 1,
        ((CASE r.statement_end_offset
              WHEN -1 THEN DATALENGTH(t.text)
              ELSE r.statement_end_offset
          END - r.statement_start_offset) / 2) + 1
    ) AS query_text
FROM sys.dm_exec_requests r
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
WHERE r.session_id <> @@SPID
  AND r.session_id > 50;   -- skip system sessions
```

📖 [Dynamic management views and functions](https://learn.microsoft.com/sql/relational-databases/system-dynamic-management-views/system-dynamic-management-views)

---

## 🧪 Lab Phase 0

### Lab 0.1 — Setup
1. Install SQL Server Developer Edition.
2. Install SSMS (atau VS Code mssql).
3. Restore AdventureWorks.
4. Connect & jalankan `SELECT @@VERSION;`.

### Lab 0.2 — T-SQL Practice (10 query)
Tulis 10 query di AdventureWorks. Aktifkan **Include Actual Execution Plan** (Ctrl+M):
1. Top 10 customer dengan order terbanyak.
2. Total pendapatan per tahun.
3. Produk yang tidak pernah dipesan (LEFT JOIN + IS NULL).
4. Customer dengan email belum diisi.
5. Tanggal hari ini ditambah 30 hari.
6. Karyawan dengan masa kerja > 5 tahun (DATEDIFF).
7. Ranking salesperson berdasarkan total sales (window function).
8. CTE untuk daftar produk per kategori.
9. Subquery: customer yang pernah beli produk kategori X.
10. CASE: classify order Small/Medium/Large.

### Lab 0.3 — Transaction Demo
```sql
-- Buat 2 tabel sederhana
CREATE TABLE TestAccount (Id INT PRIMARY KEY, Balance DECIMAL(18,2));
INSERT INTO TestAccount VALUES (1, 1000), (2, 1000);

-- Transfer dengan transaction
BEGIN TRY
    BEGIN TRAN;
    UPDATE TestAccount SET Balance = Balance - 500 WHERE Id = 1;
    -- coba bikin error: bagi nol
    SELECT 1/0;
    UPDATE TestAccount SET Balance = Balance + 500 WHERE Id = 2;
    COMMIT;
END TRY
BEGIN CATCH
    IF @@TRANCOUNT > 0 ROLLBACK;
    PRINT 'Error: ' + ERROR_MESSAGE();
END CATCH;

SELECT * FROM TestAccount;  -- balance harus tetap 1000+1000
```

### Lab 0.4 — Blocking Demo (2 sesi)
**Sesi A** (jangan commit dulu):
```sql
USE AdventureWorks2022;
BEGIN TRAN;
UPDATE Sales.Customer
   SET ModifiedDate = SYSUTCDATETIME()
 WHERE CustomerID = 1;
-- SELESAIKAN SAMPAI SINI, JANGAN COMMIT
```

**Sesi B** (akan blocked):
```sql
USE AdventureWorks2022;
SELECT * FROM Sales.Customer WHERE CustomerID = 1;
-- akan menggantung
```

**Sesi C** (cek blocking):
```sql
SELECT session_id, blocking_session_id, wait_type, wait_time
FROM sys.dm_exec_requests
WHERE blocking_session_id <> 0;
```

Setelah konfirmasi blocking, kembali ke Sesi A → `ROLLBACK;` → Sesi B selesai.

### Lab 0.5 — Aktifkan RCSI & ulang Lab 0.4
```sql
ALTER DATABASE AdventureWorks2022 SET READ_COMMITTED_SNAPSHOT ON;
```
Sekarang ulang Lab 0.4 — Sesi B **tidak lagi blocked**! Karena baca dari snapshot version store.

### Lab 0.6 — Wait Stats Baseline
```sql
-- Reset (di test instance saja!)
DBCC SQLPERF('sys.dm_os_wait_stats', CLEAR);

-- Jalankan workload acak 10 menit
-- ...

-- Ambil top 10 waits (script di section 0.24)
```

### Lab 0.7 — Execution Plan
1. Aktifkan Ctrl+M di SSMS.
2. Jalankan:
   ```sql
   SELECT * FROM Sales.SalesOrderHeader
   WHERE OrderDate >= '2014-06-01';
   ```
3. Klik tab **Execution plan** — cari operator paling mahal.
4. Ulangi dengan `OrderDate >= '2014-12-01'` — bandingkan plan.

---

## 🎯 Checklist Kompetensi Phase 0

Setelah selesai semua lab, Anda harus bisa:

**Konsep dasar**
- [ ] Bisa jelaskan apa itu RDBMS dengan analogi sederhana
- [ ] Bisa sebutkan 4 huruf ACID & artinya
- [ ] Tahu beda Database / Schema / Table / Row / Column
- [ ] Tahu fungsi 4 system database (master, model, msdb, tempdb)

**T-SQL**
- [ ] Bisa tulis SELECT dengan WHERE, ORDER BY, TOP
- [ ] Bisa tulis JOIN 3 tabel (INNER & LEFT)
- [ ] Bisa tulis GROUP BY + HAVING + agregat
- [ ] Bisa pakai CTE & subquery
- [ ] Bisa pakai CASE, COALESCE, IIF
- [ ] Bisa pakai window function dasar (ROW_NUMBER, RANK)
- [ ] Bisa create View & Stored Procedure

**Tipe data & desain**
- [ ] Tahu beda INT/BIGINT, VARCHAR/NVARCHAR, DATETIME/DATETIME2
- [ ] Tahu beda PK / FK / UNIQUE / CHECK / DEFAULT
- [ ] Bisa baca diagram ER

**Transaction & lock**
- [ ] Bisa pakai BEGIN/COMMIT/ROLLBACK + TRY/CATCH
- [ ] Bisa demo blocking di 2 sesi
- [ ] Tahu apa itu deadlock & cara SQL pilih victim
- [ ] Bisa jelaskan bedanya RCSI vs READ COMMITTED biasa
- [ ] Bisa aktifkan RCSI

**Diagnostik dasar**
- [ ] Bisa aktifkan & baca Execution Plan
- [ ] Bisa jalankan query untuk melihat top wait stats
- [ ] Bisa jalankan query untuk melihat sesi yang sedang jalan
- [ ] Tahu 5 DMV utama

---

## 🚀 Setelah Phase 0

Selamat! Anda sudah punya fondasi yang kokoh. Sekarang lanjut ke:

➡️ **[Phase 1 — Arsitektur SQL Server Engine](01-arsitektur-engine.md)** — pelajari **bagaimana** SQL Server bekerja di balik layar.

> 💡 **Tips**: jangan buru-buru. Phase 0 adalah fondasi. Kalau ada bagian yang masih bingung, ulang materi & lab-nya. Pemula yang sabar di fundamental akan sangat cepat mengerti phase berikutnya.
