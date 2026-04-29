# Phase 10 — Capstone Projects

> **Tujuan:** menyatukan semua phase ke dalam **proyek end-to-end** yang menghasilkan portfolio nyata.
> **Waktu:** 2 minggu per project. Pilih **minimal 1**, idealnya 2.

---

## 10.1 Pemilihan Project

```mermaid
flowchart TB
    Start{Pilih Capstone}
    Start --> A[A. Migration & Tune<br/>cocok jika fokus migrasi cloud]
    Start --> B[B. Performance Investigation<br/>cocok jika fokus troubleshooting]
    Start --> C[C. Observability Stack<br/>cocok jika fokus operations / SRE]
```

**Tips**: dokumentasikan project di repo Git Anda — ini jadi portfolio kuat saat melamar role DBA/DataOps.

---

## 10.2 Capstone A — Migration & Tune

### Skenario
Anda punya database OLTP **WideWorldImporters** lokal. Tugas: migrasi ke salah satu target Azure SQL, tune sebelum & sesudah, dokumentasikan perbaikan.

### Arsitektur

```mermaid
flowchart LR
    OnPrem[(WWI on-prem<br/>SQL 2022 Dev)] -->|DMA assess| Decision{Pilih target}
    Decision -->|simple| ToVM[SQL on Azure VM]
    Decision -->|enterprise feature| ToMI[Managed Instance]
    Decision -->|modern app| ToDB[SQL Database]

    ToVM & ToMI & ToDB --> Baseline[Baseline workload<br/>HammerDB / WWI workload]
    Baseline --> Tune[Iterasi tuning]
    Tune --> Report[Report sebelum vs sesudah]
```

### Step-by-Step
1. **Setup**
   - Restore WWI ke SQL Server lokal.
   - Aktifkan Query Store, jalankan **WWI workload script** baseline 1 jam → catat metrik.

2. **Assessment**
   - Run [Data Migration Assistant](https://learn.microsoft.com/sql/dma/dma-overview) ke target Azure SQL DB & MI.
   - Review breaking changes & feature parity.

3. **Migrasi**
   - Pilih target (VM/MI/DB).
   - Pakai metode terbaik:
     - VM: backup .bak → restore via Blob URL.
     - MI: [Link feature](https://learn.microsoft.com/azure/azure-sql/managed-instance/managed-instance-link-feature-overview) atau DMS.
     - DB: DMS atau BACPAC.

4. **Baseline Cloud**
   - Jalankan workload sama di target Azure.
   - Catat: TPS, p50/p95 latency, top waits, top queries.

5. **Identifikasi Regresi**
   - Cari minimum **3 query** yang lebih lambat di cloud.
   - Pakai Query Store comparison.

6. **Tune**
   - Solusi: covering index, Query Store hint, automatic tuning, scale tier, partitioning, dst.

7. **Validate**
   - Ulang workload, ukur perbaikan.

8. **Dokumentasikan**
   - README dengan grafik before/after.
   - Daftar keputusan & alasan.

### Deliverable
- Repo Git dengan: scripts/, screenshots/, REPORT.md.
- Minimum **1 grafik** improvement (latency / TPS).

📖 [WideWorldImporters workload script](https://learn.microsoft.com/sql/samples/wide-world-importers-perf-run-workload)

---

## 10.3 Capstone B — Performance Investigation

### Skenario
Provision **Azure SQL Database tier kecil**, jalankan workload OLTP berisik (HammerDB TPC-C). Bottleneck pasti muncul. Tugas: identifikasi & naikkan throughput **minimal +50%**.

### Arsitektur

```mermaid
flowchart LR
    HD[HammerDB VUser] --> DB[(Azure SQL DB<br/>GP 4 vCore)]
    DB --> QS[Query Store]
    DB --> Metrics[Azure Monitor]

    QS --> Diag[Diagnose:<br/>top waits, top queries, plan]
    Metrics --> Diag
    Diag --> Hyp[Hipotesis & fix]
    Hyp --> Rerun[Rerun benchmark]
    Rerun -->|ulang sampai +50% TPS| Diag
```

### Step-by-Step
1. **Setup**
   - Provision SQL DB GP_S_Gen5_4 atau S2 (DTU).
   - Install **HammerDB** di VM lain.
   - Setup TPC-C schema di DB target.

2. **Baseline**
   - Jalankan TPC-C dengan 50 vUser, 30 menit → catat **NOPM/TPM**.
   - Capture: top waits, top queries, plan top 5.

3. **Diagnose**
   - Bottleneck: CPU? IO? log writes? throttling DTU?
   - Jika throttling → coba scale tier atau optimasi query dulu (lebih murah).

4. **Iterasi Fix**
   - Tuning #1: index missing dari DMV.
   - Tuning #2: rewrite proc parameter sniffing.
   - Tuning #3: aktifkan Automatic Tuning + IQP (compat 160).
   - Tuning #4: scale tier jika perlu.
   - Tuning #5: connection pool & retry di app.

5. **Verifikasi**
   - Ulang benchmark setelah tiap iterasi → pastikan TPS naik.

6. **Report**
   - Timeline keputusan + grafik TPS vs perubahan.

### Deliverable
- Markdown report dengan ≥ 3 iterasi tuning + grafik.
- Skrip diagnose yang dipakai (folder `scripts/`).

📖 HammerDB official: hammerdb.com (third-party, banyak dirujuk MS Learn).

---

## 10.4 Capstone C — Observability Stack

### Skenario
Bangun **monitoring fleet** untuk 3 database campuran (VM + MI + DB), lengkap dengan dashboard, alert, dan runbook.

### Arsitektur

```mermaid
flowchart TB
    subgraph Targets
        V[(SQL on VM)]
        M[(Managed Instance)]
        D[(SQL Database)]
    end

    subgraph Telemetry
        AM[Azure Monitor metrics]
        LAW[(Log Analytics central)]
        DW[Database Watcher<br/>untuk MI & DB]
    end

    subgraph Layer3[Visualization & Alerting]
        Wb[Azure Workbook unified]
        AG[Action Group]
        Teams[Teams notification]
    end

    V & M & D --> AM
    V & M & D --> LAW
    M & D --> DW
    AM & LAW --> Wb
    DW --> Wb
    AM & LAW --> AG --> Teams
```

### Step-by-Step
1. **Provision** 3 database (tier termurah cukup):
   - SQL VM D2s_v5 + SQL Developer.
   - MI GP 4 vCore (atau pakai Free if available).
   - SQL DB GP_S 0.5–4 vCore Serverless.

2. **Diagnostic Settings**
   - Buat 1 Log Analytics Workspace pusat.
   - Aktifkan diagnostic settings (semua category) → kirim ke workspace.

3. **Database Watcher**
   - Provision watcher → tambah MI & DB sebagai target.
   - Pilih ADX free cluster atau Fabric trial sebagai datastore.

4. **Workbook**
   - Buat Azure Workbook dengan 6 panel:
     1. CPU/DTU trend
     2. Top wait types
     3. Top queries by duration (KQL ke Query Store log)
     4. Deadlock count per jam
     5. Failed connection count
     6. Storage growth

5. **Alert Rules** (minimum 5)
   - CPU > 80% / 10 menit
   - DTU > 90% / 5 menit
   - Storage > 85%
   - Deadlock > 0 / 5 menit
   - Failed connection > 50 / 15 menit

6. **Action Group** → Teams webhook + email.

7. **Runbook**
   - Tulis runbook 1 halaman per alert: "Apa artinya, langkah triage, eskalasi ke siapa".

8. **Validation Drill**
   - Trigger artificial issue (deadlock, CPU spike).
   - Konfirmasi alert masuk Teams.
   - Walkthrough runbook.

### Deliverable
- Workbook JSON exported.
- Daftar alert rules (Bicep/Terraform/ARM template).
- Folder `runbooks/` markdown.
- Demo screenshot/video alert flow.

---

## 10.5 Setelah Capstone — Next Steps

```mermaid
flowchart LR
    Capstone[Selesai Capstone] --> Cert[Sertifikasi]
    Capstone --> Real[Real-world project]
    Capstone --> Community[Kontribusi community]

    Cert --> DP300[DP-300 Azure SQL Admin]
    Cert --> DP203[DP-203 Data Engineering]
    Real --> Job[Apply DBA/DataOps role]
    Community --> Blog[Tulis blog]
    Community --> OS[Kontribusi open source toolkit]
```

### Sertifikasi Selaras
- **DP-300** — Microsoft Azure Database Administrator Associate (paling relevan).
- **DP-203** — Azure Data Engineer Associate.
- **DP-080** — Querying Data with T-SQL (entry).

📖 [DP-300 study guide](https://learn.microsoft.com/credentials/certifications/exams/dp-300/) · [DP-300 learning path](https://learn.microsoft.com/training/courses/dp-300t00)

### Komunitas & Blog
- **techcommunity.microsoft.com/azure-sql**
- **techcommunity.microsoft.com/sql-server**
- **PASS Data Community**
- Twitter/X: hashtag #SqlServer #AzureSQL

### Tooling Open-Source Populer (Pelengkap MS Learn)
- `sp_WhoIsActive` — Adam Machanic
- **First Responder Kit** — Brent Ozar
- **dbatools** — PowerShell module
- **DBCC CLONEDATABASE** — built-in untuk debugging plan tanpa data

---

## 10.6 Final Checklist Kompetensi

🎯 Setelah menyelesaikan capstone, Anda **harus** bisa:

- [ ] Membaca actual execution plan & menjelaskan operator yang dipilih
- [ ] Mendiagnosis high CPU dengan top waits & top queries
- [ ] Menyelesaikan parameter sniffing dengan ≥ 3 cara berbeda
- [ ] Mendesain covering index berbasis missing index DMV
- [ ] Mengekstrak & membaca deadlock graph
- [ ] Memilih SQL on VM vs MI vs DB berdasarkan requirement
- [ ] Konfigurasi tempdb, storage, VM size optimal di Azure VM
- [ ] Mengaktifkan Automatic Tuning & validasi rekomendasi
- [ ] Menulis retry-aware connection string + memilih connection policy
- [ ] Membangun monitoring stack lengkap (DW + Azure Monitor + alert + workbook)
- [ ] Menjelaskan kapan pakai Columnstore, In-Memory OLTP, Partitioning
- [ ] Menjalankan SQL Assessment API / BPA & memprioritaskan finding

---

## 10.7 Kembali ke Index

🎉 **Selamat!** Anda telah menyelesaikan learning plan 10-phase.

➡️ Kembali ke [README index](README.md) untuk review materi.

> 💡 Belajar SQL Server tidak pernah selesai — fitur baru terus muncul (SQL Server vNext, Hyperscale enhancements, AI-driven tuning). Subscribe blog Microsoft & follow `learn.microsoft.com/sql` untuk update.

**Selamat berkarir sebagai SQL/Azure Data professional! 🚀**
