# Phase 8 — Azure SQL Database (PaaS)

> **Tujuan:** menguasai tier-tier Azure SQL DB (termasuk Hyperscale & Serverless), automatic tuning, dan QPI.
> **Waktu:** 1 minggu.

---

## 8.1 Mental Model

```mermaid
flowchart TB
    subgraph PaaS[Azure SQL Database PaaS]
        Logical[Logical Server<br/>nama.database.windows.net]
        Logical --> DB1[(Database 1)]
        Logical --> DB2[(Database 2)]
        Logical --> EP[Elastic Pool<br/>shared resources]
        EP --> DBe1[(DB e1)]
        EP --> DBe2[(DB e2)]
    end

    App[App] -->|TDS 1433| Logical
    Logical -.->|firewall + AAD auth| App
```

⚠️ **"Logical server"** bukan VM; cuma container untuk database. Tidak ada engine instance yang bisa diakses.

---

## 8.2 Service Tier Map

```mermaid
flowchart TB
    Pick{Pilih model purchase}
    Pick --> DTU[DTU model<br/>Basic, Standard, Premium]
    Pick --> VCore[vCore model RECOMMENDED]

    VCore --> Prov[Provisioned compute]
    VCore --> Serv[Serverless compute<br/>auto-pause/resume]

    Prov --> GP[General Purpose<br/>storage remote]
    Prov --> BC[Business Critical<br/>storage local SSD]
    Prov --> HS[Hyperscale<br/>page server architecture]
    Serv --> GP
    Serv --> HS
```

| Tier | IO Latency | Max Size | Use Case |
|---|---|---|---|
| Basic / Standard / Premium (DTU) | varies | up to 4 TB | Legacy / simpler billing |
| GP Provisioned | ~5-10 ms | 4 TB | OLTP umum |
| GP Serverless | sama | 4 TB | Workload bursty / dev |
| BC | ~1-2 ms | 4 TB | OLTP latency-sensitive |
| **Hyperscale** | <2 ms read (cache) | **128 TB** | DB sangat besar, butuh fast scale |

📖 [Azure SQL Database service tiers](https://learn.microsoft.com/azure/azure-sql/database/service-tiers-sql-database-vcore)

---

## 8.3 Hyperscale — Arsitektur Berbeda

Hyperscale **memisahkan** compute, log, dan storage ke layanan terpisah → bisa **scale up & out cepat** dan ukuran sangat besar.

```mermaid
flowchart TB
    subgraph Compute[Compute Replicas]
        Pri[Primary Compute]
        Sec1[Read Replica 1]
        Sec2[Read Replica 2]
        Named[Named Replica<br/>untuk OLAP isolated]
    end

    subgraph LogService[Log Service]
        LS[Log Landing Zone]
    end

    subgraph Storage[Page Servers]
        PS1[(Page Server 1)]
        PS2[(Page Server 2)]
        PSn[...]
    end

    subgraph LongTerm[Long-term backup storage]
        AZSt[(Azure Storage RA-GRS)]
    end

    Pri -->|writes| LS
    LS -->|async apply| PS1 & PS2 & PSn
    LS -->|replicate| Sec1 & Sec2 & Named
    Pri & Sec1 & Sec2 & Named -->|read pages| PS1 & PS2 & PSn
    PS1 & PS2 & PSn -.->|backup| AZSt
```

Manfaat Hyperscale:
- **Auto-grow** sampai 100 TB tanpa downtime.
- **Fast restore/clone** (snapshot-based, beberapa menit).
- **Read scale-out** dengan replica atau **named replica** (terisolasi).

📖 [Hyperscale architecture](https://learn.microsoft.com/azure/azure-sql/database/hyperscale-architecture) · [Hyperscale named replica](https://learn.microsoft.com/azure/azure-sql/database/hyperscale-named-replica-configure) · [Hyperscale FAQ](https://learn.microsoft.com/azure/azure-sql/database/service-tier-hyperscale-frequently-asked-questions-faq)

---

## 8.4 Serverless — Auto-pause & Auto-resume

```mermaid
flowchart LR
    Active[Active queries] --> Auto[Auto-scale vCore<br/>min..max range]
    Idle[Idle > delay] --> Pause[Pause compute<br/>bayar storage saja]
    Conn[Connection masuk] --> Resume[Resume otomatis<br/>~30 detik]
```

```bash
# Buat serverless dengan auto-pause 60 menit
az sql db create \
    --name MyDb \
    --server myserver \
    --edition GeneralPurpose \
    --family Gen5 \
    --compute-model Serverless \
    --min-capacity 0.5 \
    --max-capacity 4 \
    --auto-pause-delay 60
```

⚠️ Cold start ~30 detik — app harus punya **retry logic** untuk error transient.

📖 [Serverless tier overview](https://learn.microsoft.com/azure/azure-sql/database/serverless-tier-overview)

---

## 8.5 Elastic Pool

Untuk **banyak database kecil dengan workload non-correlated** (cth SaaS multi-tenant). Resource shared → cost lebih rendah dibanding banyak single DB.

```mermaid
flowchart LR
    Pool[Elastic Pool<br/>16 eDTU / 4 vCore]
    Pool --> T1[(Tenant 1)]
    Pool --> T2[(Tenant 2)]
    Pool --> T3[(Tenant 3)]
    Pool --> Tn[(Tenant N)]
```

📖 [Elastic pools overview](https://learn.microsoft.com/azure/azure-sql/database/elastic-pool-overview)

---

## 8.6 Automatic Tuning — Powerful di SQL DB

Berbeda dengan MI, SQL DB bisa **CREATE_INDEX & DROP_INDEX otomatis**!

```mermaid
flowchart LR
    AT[Automatic Tuning]
    AT --> FLGP[FORCE_LAST_GOOD_PLAN ✓]
    AT --> CI[CREATE_INDEX ✓<br/>auto bikin index dari saran missing index]
    AT --> DI[DROP_INDEX ✓<br/>hapus index tidak terpakai/duplikat]
```

```sql
ALTER DATABASE current SET AUTOMATIC_TUNING (
    FORCE_LAST_GOOD_PLAN = ON,
    CREATE_INDEX = ON,
    DROP_INDEX = ON
);
```

Setelah aktif, automatic tuning **memantau** workload, melakukan rekomendasi → menerapkan → **memvalidasi** apakah perbaikan terjadi → **rollback** jika tidak.

⚠️ Untuk produksi sensitif, **mulai dengan mode "rekomendasi saja"** (lihat di portal), validasi manual sebelum aktifkan auto-apply.

📖 [Automatic tuning overview](https://learn.microsoft.com/azure/azure-sql/database/automatic-tuning-overview) · [Enable automatic tuning](https://learn.microsoft.com/azure/azure-sql/database/automatic-tuning-enable)

---

## 8.7 Database Advisor & Query Performance Insight (QPI)

```mermaid
flowchart LR
    QS[Query Store<br/>built-in & ON] --> Advisor[Database Advisor<br/>rekomendasi index, parameterization, schema]
    QS --> QPI[Query Performance Insight<br/>UI portal: top consumer]
    Advisor & QPI --> Tune[Manual review or auto-apply]
```

QPI menampilkan top query by CPU/IO/durasi/log dengan UI yang user-friendly — alternatif untuk yang belum nyaman dengan T-SQL Query Store.

📖 [Query Performance Insight](https://learn.microsoft.com/azure/azure-sql/database/query-performance-insight-use) · [Database Advisor](https://learn.microsoft.com/azure/azure-sql/database/database-advisor-implement-performance-recommendations)

---

## 8.8 Tuning Knob Spesifik SQL DB

| Knob | Catatan |
|---|---|
| Service tier (vCore, DTU) | **Tombol terbesar** — scale up/down via portal/API |
| `MAXDOP` (db scoped) | Default 8, set sesuai workload |
| Compatibility level | Naikkan ke 160 untuk semua IQP |
| `Read Scale-Out` | Aktif untuk koneksi `ApplicationIntent=ReadOnly` (BC tier) |
| Connection policy | Default **Redirect** untuk Azure VNet, Proxy untuk luar |
| Failover groups | DR cross-region |

```sql
ALTER DATABASE SCOPED CONFIGURATION SET MAXDOP = 4;
ALTER DATABASE current SET COMPATIBILITY_LEVEL = 160;
```

📖 [Performance guidance — SQL DB](https://learn.microsoft.com/azure/azure-sql/database/performance-guidance)

---

## 8.9 Connection Policy (sangat penting untuk latency)

```mermaid
flowchart LR
    App1[App di luar Azure] -->|forced Proxy| GW[Gateway:1433] --> DB[(Database)]
    App2[App di Azure VNet] -.->|optional Redirect| DB
```

- **Default policy** = Redirect untuk koneksi dari Azure (sama region), Proxy dari luar.
- **Redirect** lebih cepat (langsung ke node DB, port 11000–11999 perlu terbuka).
- **Proxy** semua via gateway — kompatibel dengan firewall ketat tapi 5–10× latency lebih tinggi.

📖 [Connectivity architecture](https://learn.microsoft.com/azure/azure-sql/database/connectivity-architecture) · [Change connection policy](https://learn.microsoft.com/azure/azure-sql/database/connectivity-settings)

---

## 8.10 Retry Logic untuk Transient Errors

PaaS = scaling, failover, throttling → expect **transient errors** (40197, 40501, 10928, dll). Aplikasi **wajib** punya retry handler.

### Pattern (Polly C# example)
```csharp
var retryPolicy = Policy
    .Handle<SqlException>(ex => IsTransient(ex.Number))
    .WaitAndRetryAsync(
        retryCount: 5,
        sleepDurationProvider: attempt =>
            TimeSpan.FromSeconds(Math.Pow(2, attempt)));   // exponential backoff
```

📖 [Troubleshoot transient errors & retry](https://learn.microsoft.com/azure/azure-sql/database/troubleshoot-common-connectivity-issues)

---

## 8.11 Failover Group (DR Cross-Region)

Sama konsep dengan MI — 2 endpoint listener (read-write & read-only) yang otomatis pindah saat failover.

```mermaid
flowchart LR
    P[(Primary - East US)] <-->|geo-rep async| S[(Secondary - West US)]
    L[Failover Group Listener:<br/>fg-app.database.windows.net]
    App --> L
    L -.-> P
```

📖 [Failover groups SQL DB](https://learn.microsoft.com/azure/azure-sql/database/failover-group-sql-db)

---

## 8.12 Cost Optimization

- **Right-size** tier (cek metrik DTU/vCore utilization, jangan over-provision).
- **Serverless** untuk dev/test atau workload variabel.
- **Reserved capacity** 1/3 tahun untuk steady → diskon ~30–55%.
- **Azure Hybrid Benefit** kalau ada lisensi SQL Server + SA.
- **Free offer** untuk eksplorasi.

📖 [Cost optimization (WAF — SQL DB)](https://learn.microsoft.com/azure/well-architected/service-guides/azure-sql-database) · [Free offer](https://learn.microsoft.com/azure/azure-sql/database/free-offer)

---

## 🧪 Lab Phase 8

### Lab 8.1 — Provision Serverless DB
Buat DB Serverless GP, min 0.5 vCore max 4 vCore, auto-pause 60 menit. Connect, jalankan query. Tunggu 1 jam, lihat status pause.

### Lab 8.2 — Aktifkan Automatic Tuning
Aktifkan ketiganya (FLGP, CREATE_INDEX, DROP_INDEX). Jalankan workload acak (kombinasi SELECT dengan WHERE bermacam kolom) selama beberapa jam. Cek **Performance Recommendations** di portal.

### Lab 8.3 — Query Performance Insight
Buka portal → Query Performance Insight → identifikasi top 5 query. Drill ke detail query plan.

### Lab 8.4 — Connection policy benchmark
Tulis app sederhana .NET/Python yang query 1000x. Test dari Azure VM same-region: bandingkan **Redirect** (default) vs **Proxy** (force ubah). Catat latency p50/p95.

### Lab 8.5 — Hyperscale demo
Provision database tier Hyperscale 4 vCore. Tambah 1 read replica. Test ApplicationIntent=ReadOnly routing.

---

## 🎯 Checklist Phase 8

- [ ] Bisa pilih tier yang tepat (Basic..Hyperscale)
- [ ] Tahu kapan pakai Serverless vs Provisioned
- [ ] Pernah aktifkan & validasi automatic tuning (3 opsi)
- [ ] Bisa pakai Query Performance Insight
- [ ] Tahu beda Redirect vs Proxy connection policy
- [ ] Bisa implement retry logic untuk transient error
- [ ] Pernah konfigurasi Failover Group
- [ ] Tahu opsi cost optimization

➡️ **Lanjut ke** [Phase 9 — Monitoring End-to-End](09-monitoring.md)
