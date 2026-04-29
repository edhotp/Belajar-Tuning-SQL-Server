# Phase 9 — Monitoring End-to-End

> **Tujuan:** membangun **observability** *production-grade* untuk semua tipe deployment (VM, MI, DB, Arc).
> **Waktu:** 1 minggu.

---

## 9.1 Strategi Layered

```mermaid
flowchart TB
    subgraph L1[Layer 1 - Real-time / Detective]
        DMV[DMV queries]
        QS[Query Store reports]
        Act[SSMS Activity Monitor]
    end

    subgraph L2[Layer 2 - Telemetry & Aggregation]
        AM[Azure Monitor metrics]
        LA[Log Analytics resource logs]
        DW[Database Watcher]
    end

    subgraph L3[Layer 3 - Visualization & Alert]
        Wb[Azure Workbooks / Dashboards]
        AL[Alert rules + Action Groups]
        Power[Power BI / Grafana]
    end

    L1 -.->|spot check| Engineer
    L2 --> L3
    L3 -->|Email/Teams/Webhook| OnCall[On-call team]
```

---

## 9.2 Azure Monitor untuk Azure SQL

```mermaid
flowchart LR
    subgraph Sources
        DB[(Azure SQL DB)]
        MI[(Managed Instance)]
        VM[(SQL on VM)]
    end

    DB & MI -->|Metrics| AMM[Azure Monitor Metrics<br/>retention 93 hari]
    DB & MI -->|Diagnostic Settings| LAW[(Log Analytics Workspace)]
    DB & MI -->|Diagnostic Settings| EH[(Event Hub stream)]
    DB & MI -->|Diagnostic Settings| BS[(Blob Storage archive)]

    LAW --> KQL[KQL queries]
    LAW --> Wb[Workbooks]
    AMM --> Alert[Alert rules]
    KQL --> Alert
```

### Aktifkan Diagnostic Settings
Portal → resource → Diagnostic settings → Add → pilih kategori log:
- **SQLInsights** — output Intelligent Insights.
- **AutomaticTuning**, **QueryStoreRuntimeStatistics**, **QueryStoreWaitStatistics**.
- **Errors**, **DatabaseWaitStatistics**, **Timeouts**, **Blocks**, **Deadlocks**.
- **AllMetrics** (CPU, DTU, storage, dll).

📖 [Monitor Azure SQL Database](https://learn.microsoft.com/azure/azure-sql/database/monitoring-sql-database-azure-monitor) · [Monitor MI](https://learn.microsoft.com/azure/azure-sql/managed-instance/monitoring-sql-managed-instance-azure-monitor)

---

## 9.3 KQL — Bahasa Query Log Analytics

5 query wajib bisa:

```kusto
// 1. Top 10 long-running queries (24 jam terakhir)
AzureDiagnostics
| where Category == "QueryStoreRuntimeStatistics"
| where TimeGenerated > ago(24h)
| extend duration_ms = todouble(avg_duration_d) / 1000
| top 10 by duration_ms desc
| project TimeGenerated, query_id_d, duration_ms, count_executions_d
```

```kusto
// 2. Deadlock count per jam
AzureDiagnostics
| where Category == "SQLSecurityAuditEvents" or Category == "Errors"
| where Message contains "deadlock"
| summarize count() by bin(TimeGenerated, 1h)
| render timechart
```

```kusto
// 3. Top wait stats (1 hari)
AzureDiagnostics
| where Category == "DatabaseWaitStatistics"
| where TimeGenerated > ago(24h)
| summarize total_wait_ms = sum(delta_wait_time_ms_d) by wait_type_s
| top 10 by total_wait_ms desc
```

```kusto
// 4. Errors per jam
AzureDiagnostics
| where Category == "Errors"
| summarize count() by error_number_d, bin(TimeGenerated, 1h)
| render timechart
```

```kusto
// 5. CPU & DTU trend
AzureMetrics
| where ResourceProvider == "MICROSOFT.SQL"
| where MetricName in ("cpu_percent","dtu_consumption_percent")
| summarize avg(Average) by MetricName, bin(TimeGenerated, 5m)
| render timechart
```

📖 [KQL quick reference](https://learn.microsoft.com/azure/data-explorer/kql-quick-reference)

---

## 9.4 Database Watcher (Preview) — Recommended

Solusi monitoring **terkelola** Microsoft untuk Azure SQL DB & MI. Telemetri dikirim ke **Azure Data Explorer (ADX)** atau **Fabric Real-Time Analytics**.

```mermaid
flowchart LR
    subgraph Targets
        DB1[(SQL DB 1)]
        DB2[(SQL DB 2)]
        MI1[(MI)]
    end

    DBW[Database Watcher<br/>service]
    DBW -->|kumpulkan| Targets
    DBW -->|simpan| ADX[(Azure Data Explorer<br/>atau Fabric RTA)]
    ADX --> Dash[Built-in dashboards:<br/>top queries, waits, sessions, indexes]
    ADX --> KQL[Custom KQL]
```

### Fitur
- Built-in dashboard: **top queries, top waits, sessions, blocking, indexes, schema info, errors**.
- **Per-query depth & per-database telemetry** — lebih kaya dari Azure Monitor platform metrics yang sifatnya level-server/database aggregate.
- Telemetri **bersarang per database** — multi-tenant ready.
- Data store fleksibel: **Azure Data Explorer (ADX)** atau **Microsoft Fabric Real-Time Analytics**.

> ⚠️ **"SQL Insights" lama** (yang pakai Azure Monitor + Telegraf VM) sudah **retired**. Gunakan Database Watcher untuk Azure SQL atau **Arc-enabled SQL monitoring** untuk SQL Server on-prem/VM.

📖 [Database watcher overview](https://learn.microsoft.com/azure/azure-sql/database-watcher-overview) · [Quickstart](https://learn.microsoft.com/azure/azure-sql/database-watcher-quickstart) · [Manage watcher](https://learn.microsoft.com/azure/azure-sql/database-watcher-manage) · [Datasets](https://learn.microsoft.com/azure/azure-sql/database-watcher-data) · [Analyze (KQL)](https://learn.microsoft.com/azure/azure-sql/database-watcher-analyze)

---

## 9.5 Arc-enabled SQL Server Monitoring

Untuk SQL Server **on-prem atau di VM** (non-Azure), onboard ke **Azure Arc** → bisa pakai monitoring Azure-native.

```mermaid
flowchart LR
    OnPrem[(SQL Server<br/>on-prem / VM)] -->|Arc agent| Arc[Azure Arc]
    Arc --> AM[Azure Monitor]
    AM --> Wb[Workbooks & Alerts]
```

📖 [Monitor SQL Server enabled by Azure Arc](https://learn.microsoft.com/sql/sql-server/azure-arc/sql-monitoring)

---

## 9.6 Alert Rules

Setup **proactive alerting** supaya masalah ditemukan sebelum user mengeluh.

### Contoh Alert Wajib

| Metric / Log | Threshold | Severity |
|---|---|---|
| `cpu_percent` | > 80% selama 10 menit | Sev 2 |
| `dtu_consumption_percent` | > 90% selama 5 menit | Sev 2 |
| `storage_percent` | > 85% | Sev 1 |
| Deadlock count | > 0 dalam 5 menit | Sev 3 |
| `connection_failed` | > 50 dalam 15 menit | Sev 2 |
| Failover event | tiap kali | Sev 1 |
| Backup failure | tiap kali | Sev 1 |

### Action Group
Email, SMS, Teams webhook, ITSM (ServiceNow), Logic App, Azure Function.

📖 [Create alerts for Azure SQL DB](https://learn.microsoft.com/azure/azure-sql/database/alerts-insights-configure-portal)

---

## 9.7 Visualization

```mermaid
flowchart LR
    LAW[(Log Analytics)] --> Wb[Azure Workbooks<br/>built-in & custom]
    LAW --> Grafana[Azure Managed Grafana]
    ADX[(Azure Data Explorer)] --> Grafana
    LAW --> PowerBI[Power BI]
```

- **Workbooks** — sudah ada template untuk Azure SQL.
- **Managed Grafana** — bisa connect Azure Monitor & ADX.
- **Power BI** — untuk laporan ke management.

📖 [Azure Workbooks](https://learn.microsoft.com/azure/azure-monitor/visualize/workbooks-overview)

---

## 9.8 Security Baseline

Tuning ≠ hanya performa. Hardening juga wajib.

- TDE (Transparent Data Encryption) — default ON.
- Auditing → Log Analytics / Storage / Event Hub.
- **Microsoft Defender for SQL** — threat detection (SQL injection, abnormal access).
- Private Endpoint daripada Public.
- Azure AD authentication daripada SQL auth.

📖 [Azure security baseline for Azure SQL](https://learn.microsoft.com/security/benchmark/azure/baselines/azure-sql-security-baseline)

---

## 9.9 Reference Architecture Monitoring

```mermaid
flowchart TB
    subgraph Workloads
        V[(SQL on VM)]
        M[(MI)]
        D[(SQL DB)]
        A[(SQL Arc on-prem)]
    end

    subgraph Telemetry
        AM[Azure Monitor]
        LAW[(Log Analytics central)]
        DW[Database Watcher]
        Defender[Defender for SQL]
    end

    subgraph Visualization
        Wb[Workbook unified dashboard]
        Grafana
    end

    subgraph Action
        AG[Action Group]
        Teams[Teams channel]
        Pager[PagerDuty]
        ITSM[ServiceNow]
    end

    V & M & D & A --> AM
    V & M & D & A --> LAW
    M & D --> DW
    V & M & D & A --> Defender

    AM --> Wb
    LAW --> Wb
    DW --> Grafana

    AM --> AG
    LAW --> AG
    AG --> Teams & Pager & ITSM
```

---

## 🧪 Lab Phase 9

### Lab 9.1 — Diagnostic Settings ke Log Analytics
1. Buat Log Analytics Workspace.
2. Aktifkan diagnostic settings di SQL DB (semua kategori) → kirim ke workspace.
3. Generate workload, tunggu 15 menit.
4. Tulis 5 KQL di section 9.3.

### Lab 9.2 — Database Watcher
1. Provision watcher (pakai ADX free cluster atau Fabric trial).
2. Tambah target DB & MI.
3. Eksplor dashboard built-in.

### Lab 9.3 — Alert Rule
Buat alert "CPU > 80% selama 5 menit" → email Anda. Trigger workload heavy untuk konfirmasi.

### Lab 9.4 — Workbook
Buka portal → Workbooks → template "SQL Database Performance Insights". Customize sesuai kebutuhan.

### Lab 9.5 — Arc Onboard (opsional)
Pasang Arc agent di SQL Server lokal/VM. Aktifkan SQL Server monitoring extension.

---

## 🎯 Checklist Phase 9

- [ ] Bisa aktifkan Diagnostic Settings ke Log Analytics
- [ ] Bisa tulis 5 KQL untuk SQL telemetry
- [ ] Bisa provision & navigasi Database Watcher
- [ ] Bisa buat alert rule + action group
- [ ] Tahu beda Database Watcher vs Azure Monitor vs Arc monitoring
- [ ] Tahu opsi visualization (Workbook, Grafana, Power BI)
- [ ] Tahu komponen security baseline

➡️ **Lanjut ke** [Phase 10 — Capstone Projects](10-capstone.md)
