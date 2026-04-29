# Phase 3 — Tools Wajib: Query Store, DMV, Extended Events

> **Tujuan:** menguasai **3 alat detektif** utama: Query Store (riwayat), DMV (real-time), Extended Events (tracing ringan).
> **Waktu:** 1 minggu.

---

## 3.1 Posisi Ketiga Tool

```mermaid
flowchart TB
    subgraph Detective[Tools Troubleshoot]
        QS[Query Store<br/>📼 Black box recorder<br/>HISTORIS]
        DMV[DMV<br/>🔬 Microscope<br/>REAL-TIME snapshot]
        XE[Extended Events<br/>🎙️ Tracing ringan<br/>EVENT-DRIVEN]
    end

    Issue[Performance Issue?]
    Issue --> When{Kapan terjadi?}
    When -->|Sudah lewat| QS
    When -->|Sedang terjadi| DMV
    When -->|Akan terjadi lagi| XE
```

---

## 3.2 Query Store — "Black Box" Database

Query Store mencatat **otomatis**: teks query, plan, runtime stats (CPU, IO, durasi), dan wait stats per query.

```mermaid
flowchart LR
    Q[Query jalan] --> Cap[Capture per interval]
    Cap --> Plan[Plan store]
    Cap --> Stats[Runtime stats]
    Cap --> Waits[Wait stats per query]
    Plan & Stats & Waits --> Report[SSMS Reports & T-SQL views]
    Plan -->|jika regresi| Force[Force plan lama]
```

### Aktifkan
```sql
ALTER DATABASE MyDb SET QUERY_STORE = ON;

ALTER DATABASE MyDb SET QUERY_STORE (
    OPERATION_MODE = READ_WRITE,
    DATA_FLUSH_INTERVAL_SECONDS = 900,
    INTERVAL_LENGTH_MINUTES = 30,
    MAX_STORAGE_SIZE_MB = 1000,
    QUERY_CAPTURE_MODE = AUTO,         -- jangan capture trivial
    SIZE_BASED_CLEANUP_MODE = AUTO,
    WAIT_STATS_CAPTURE_MODE = ON
);
```

> ✅ **Default ON** di Azure SQL DB & MI, dan SQL Server 2022 untuk database baru.

### Report Bawaan SSMS
Object Explorer → database → **Query Store** → expand:
- **Top Resource Consuming Queries** — siapa paling boros CPU/IO/durasi.
- **Regressed Queries** — performa turun setelah waktu tertentu.
- **Queries With Forced Plans**
- **Queries With High Variation** — performa tidak stabil (sering parameter sniffing).
- **Tracked Queries** — pin satu query untuk dimonitor.

### Force Plan
Jika setelah upgrade / update stats sebuah query pakai plan baru yang lebih lambat:
```sql
-- Lihat history plan untuk query_id 42
SELECT plan_id, count_executions, avg_duration, last_execution_time
FROM sys.query_store_runtime_stats rs
JOIN sys.query_store_plan p ON rs.plan_id = p.plan_id
WHERE p.query_id = 42;

-- Force plan_id terbaik
EXEC sp_query_store_force_plan @query_id = 42, @plan_id = 17;

-- Atau un-force
EXEC sp_query_store_unforce_plan @query_id = 42, @plan_id = 17;
```

### Query Store Hints (SQL 2022 / Azure SQL)
Apply hint **tanpa edit code aplikasi**:
```sql
EXEC sp_query_store_set_hints @query_id = 42, @query_hints = N'OPTION (RECOMPILE, MAXDOP 1)';
```

📖 [Tune performance with the Query Store](https://learn.microsoft.com/sql/relational-databases/performance/tune-performance-with-the-query-store) · [Best practices for managing the Query Store](https://learn.microsoft.com/sql/relational-databases/performance/manage-the-query-store) · [Query Store hints](https://learn.microsoft.com/sql/relational-databases/performance/query-store-hints)

---

## 3.3 DMV — Real-time Snapshot

### "First Responder" Toolkit

```sql
-- 1. Apa yang berjalan SEKARANG?
SELECT
    r.session_id, s.login_name, r.status, r.command,
    r.wait_type, r.wait_time, r.blocking_session_id,
    r.cpu_time, r.total_elapsed_time, r.percent_complete,
    SUBSTRING(t.text, r.statement_start_offset/2+1,
        (CASE r.statement_end_offset WHEN -1
            THEN DATALENGTH(t.text) ELSE r.statement_end_offset
         END - r.statement_start_offset)/2+1) AS sql_text,
    qp.query_plan
FROM sys.dm_exec_requests r
JOIN sys.dm_exec_sessions s ON r.session_id = s.session_id
CROSS APPLY sys.dm_exec_sql_text(r.sql_handle) t
CROSS APPLY sys.dm_exec_query_plan(r.plan_handle) qp
WHERE r.session_id <> @@SPID AND s.is_user_process = 1
ORDER BY r.cpu_time DESC;
```

```sql
-- 2. Top 10 query paling boros CPU agregat
SELECT TOP 10
    qs.execution_count,
    qs.total_worker_time/1000 AS total_cpu_ms,
    qs.total_worker_time/qs.execution_count/1000 AS avg_cpu_ms,
    qs.total_logical_reads/qs.execution_count AS avg_reads,
    SUBSTRING(t.text, qs.statement_start_offset/2+1, 200) AS query_snippet
FROM sys.dm_exec_query_stats qs
CROSS APPLY sys.dm_exec_sql_text(qs.sql_handle) t
ORDER BY qs.total_worker_time DESC;
```

```sql
-- 3. Top 10 wait types
SELECT TOP 10
    wait_type,
    waiting_tasks_count,
    wait_time_ms / 1000 AS wait_seconds,
    (wait_time_ms - signal_wait_time_ms) / 1000 AS resource_seconds
FROM sys.dm_os_wait_stats
WHERE wait_type NOT IN ('CLR_AUTO_EVENT','SLEEP_TASK','BROKER_TASK_STOP',
    'XE_DISPATCHER_WAIT','XE_TIMER_EVENT','SQLTRACE_INCREMENTAL_FLUSH_SLEEP',
    'WAITFOR','DIRTY_PAGE_POLL','HADR_FILESTREAM_IOMGR_IOCOMPLETION')
ORDER BY wait_time_ms DESC;
```

```sql
-- 4. Blocking chain
SELECT
    blocking_session_id AS blocker,
    session_id AS blocked,
    wait_type, wait_time, wait_resource,
    DB_NAME(database_id) AS db
FROM sys.dm_exec_requests
WHERE blocking_session_id <> 0;
```

```sql
-- 5. Lock yang sedang dipegang
SELECT
    request_session_id AS session_id,
    resource_type, resource_database_id, resource_associated_entity_id,
    request_mode, request_status
FROM sys.dm_tran_locks
WHERE request_session_id <> @@SPID;
```

💡 **Komunitas tooling**: skrip open-source seperti `sp_WhoIsActive` (Adam Machanic) atau **First Responder Kit** (Brent Ozar) sangat populer dan dirujuk MS — boleh dipakai sebagai pelengkap.

📖 [Dynamic management views and functions](https://learn.microsoft.com/sql/relational-databases/system-dynamic-management-views/system-dynamic-management-views)

---

## 3.4 Extended Events — Tracing Modern

Pengganti SQL Profiler. **Sangat ringan** (overhead < 5%).

```mermaid
flowchart LR
    Event[Event<br/>cth: sql_statement_completed]
    Event --> Pred[Predicate<br/>filter cth: duration > 1s]
    Pred --> Action[Action<br/>cth: capture session_id, sql_text]
    Action --> Target[Target<br/>ring_buffer / event_file / histogram]
```

### Buat session capture query lambat
```sql
CREATE EVENT SESSION [SlowQueries] ON SERVER
ADD EVENT sqlserver.sql_statement_completed (
    ACTION (sqlserver.client_app_name, sqlserver.database_name,
            sqlserver.sql_text, sqlserver.session_id)
    WHERE duration > 1000000  -- mikrodetik = 1 detik
)
ADD TARGET package0.event_file (
    SET filename = N'C:\XE\SlowQueries.xel',
        max_file_size = 100, max_rollover_files = 5
)
WITH (MAX_MEMORY = 4096 KB, EVENT_RETENTION_MODE = ALLOW_SINGLE_EVENT_LOSS);

ALTER EVENT SESSION [SlowQueries] ON SERVER STATE = START;
```

### Baca hasil
SSMS → Management → Extended Events → Sessions → klik kanan target → **View Target Data**.

### Session bawaan: `system_health`
Selalu jalan, menyimpan **deadlock graph**, error parah, blocked process > 30s.

```sql
-- Ambil deadlock terakhir dari system_health
SELECT
    xed.value('@timestamp', 'datetime2') AS event_time,
    xed.query('.') AS deadlock_xml
FROM (
    SELECT CAST(target_data AS XML) AS x
    FROM sys.dm_xe_session_targets st
    JOIN sys.dm_xe_sessions s ON s.address = st.event_session_address
    WHERE s.name = 'system_health' AND st.target_name = 'ring_buffer'
) t
CROSS APPLY t.x.nodes('//RingBufferTarget/event[@name="xml_deadlock_report"]') AS d(xed)
ORDER BY event_time DESC;
```

📖 [Extended Events overview](https://learn.microsoft.com/sql/relational-databases/extended-events/extended-events) · [Quickstart: Extended Events](https://learn.microsoft.com/sql/relational-databases/extended-events/quick-start-extended-events-in-sql-server) · [Use the system_health session](https://learn.microsoft.com/sql/relational-databases/extended-events/use-the-system-health-session)

---

## 3.5 Deadlock Graph — Cara Membaca

```mermaid
sequenceDiagram
    participant A as Sesi 67 (SELECT)
    participant T1 as Resource: KEY lock di table A
    participant T2 as Resource: KEY lock di table B
    participant B as Sesi 89 (UPDATE)

    A->>T1: hold S
    B->>T2: hold X
    A->>T2: wants S → blocked by X
    B->>T1: wants X → blocked by S
    Note over A,B: Deadlock detected.<br/>Victim: sesi 67 (cost lebih rendah)
```

Saat baca deadlock XML, perhatikan:
- **`<process>` victim** = yang di-rollback.
- **`<resource-list>`** = lock apa yang diperebutkan.
- **`<inputbuf>`** = SQL text masing-masing sesi.
- **Akar masalah** sering: urutan akses tabel berbeda antara dua transaksi.

📖 [Deadlocks guide](https://learn.microsoft.com/sql/relational-databases/sql-server-deadlocks-guide)

---

## 3.6 SSMS Activity Monitor & Performance Dashboard

- **Activity Monitor** (SSMS Ctrl+Alt+A) — overview cepat: waits, IO, processes.
- **Performance Dashboard** (built-in di SSMS modern) — set report siap pakai.

📖 [Performance Dashboard](https://learn.microsoft.com/sql/relational-databases/performance/performance-dashboard) · [Performance monitoring & tuning tools](https://learn.microsoft.com/sql/relational-databases/performance/performance-monitoring-and-tuning-tools)

---

## 3.7 Workflow Troubleshoot dengan 3 Tools

```mermaid
flowchart TB
    Start[Keluhan: 'DB lambat'] --> RT{Sedang terjadi?}
    RT -->|Ya| DMVChk[DMV: dm_exec_requests<br/>blocking, wait_type]
    RT -->|Tidak| QSChk[Query Store:<br/>Top consumers, Regressed]

    DMVChk --> Found1{Ketemu pelaku?}
    QSChk --> Found2{Ketemu pelaku?}

    Found1 -->|Ya| Fix
    Found2 -->|Ya| Fix
    Found1 -->|Tidak| XEChk[Setup XE session<br/>tunggu kambuh]
    Found2 -->|Tidak| XEChk
    XEChk --> Found3{Tertangkap?}
    Found3 -->|Ya| Fix
    Fix[Hipotesis & uji perbaikan]
```

---

## 🧪 Lab Phase 3

### Lab 3.1 — Aktifkan Query Store
1. Aktifkan di database AdventureWorks (script 3.2).
2. Jalankan workload acak 15 menit.
3. Buka SSMS → Top Resource Consuming Queries.

### Lab 3.2 — Force plan
1. Buat stored proc dengan parameter skewed.
2. Jalankan dengan parameter "kecil" → catat plan A.
3. Bersihkan cache (`DBCC FREEPROCCACHE`).
4. Jalankan dengan parameter "besar" → catat plan B.
5. Force plan A via SSMS, observasi.

### Lab 3.3 — DMV first responder
Saat workload jalan, eksekusi 5 query DMV di section 3.3, catat hasilnya.

### Lab 3.4 — XEvents capture slow query
Buat session script 3.4, trigger query lambat (cth `WAITFOR DELAY '00:00:02';`), baca event file.

### Lab 3.5 — Trigger & baca deadlock
```sql
-- Sesi A
BEGIN TRAN;
UPDATE TableA SET Col = 1 WHERE Id = 1;
WAITFOR DELAY '00:00:05';
UPDATE TableB SET Col = 1 WHERE Id = 1;
COMMIT;

-- Sesi B (paralel)
BEGIN TRAN;
UPDATE TableB SET Col = 2 WHERE Id = 1;
WAITFOR DELAY '00:00:05';
UPDATE TableA SET Col = 2 WHERE Id = 1;
COMMIT;
```
Salah satunya akan jadi victim. Ekstrak deadlock XML dari `system_health` (script 3.4).

---

## 🎯 Checklist Phase 3

- [ ] Bisa aktifkan & konfigurasi Query Store
- [ ] Bisa pakai 5 report Query Store di SSMS
- [ ] Bisa force & un-force plan
- [ ] Bisa apply Query Store hint (SQL 2022)
- [ ] Hapal 5 DMV utama (requests, query_stats, wait_stats, missing_index, index_usage)
- [ ] Bisa buat XEvents session sederhana
- [ ] Bisa baca deadlock graph dari `system_health`

➡️ **Lanjut ke** [Phase 4 — Tuning Methodology](04-tuning-methodology.md)
