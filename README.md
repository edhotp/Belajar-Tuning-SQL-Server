# 📘 Belajar Troubleshoot & Fine-Tuning SQL Server

> Materi pembelajaran berbahasa Indonesia untuk **troubleshoot dan fine-tuning SQL Server** — dari fundamental sampai Azure SQL.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Microsoft Learn](https://img.shields.io/badge/Sumber-Microsoft%20Learn-0078D4?logo=microsoft)](https://learn.microsoft.com/sql/)
[![Bahasa](https://img.shields.io/badge/Bahasa-Indonesia-red.svg)](#)

Mencakup **4 lingkungan deployment**:

- 🖥️  SQL Server **on-premise / Developer edition** (untuk lab lokal)
- ☁️  SQL Server **on Azure VM (IaaS)**
- 🔷  **Azure SQL Managed Instance** (PaaS)
- 🟦  **Azure SQL Database** (PaaS, termasuk Hyperscale & Serverless)

Disusun bertahap dari konsep paling dasar (apa itu database, T-SQL, ACID, isolation level) sampai topik advanced (Query Store, Intelligent Query Processing SQL 2022, Hyperscale page server, Database Watcher).

---

## 🚀 Mulai Belajar

➡️ **Buka [content/README.md](content/README.md)** untuk daftar isi lengkap, urutan belajar, dan flowchart navigasi.

### Roadmap 11 Phase

| # | Phase | File | Topik Utama |
|---|---|---|---|
| 0 | 🟢 **Fundamental Pemula** | [content/00-fundamental.md](content/00-fundamental.md) | Apa itu RDBMS, T-SQL CRUD, JOIN, ACID, isolation, lock, intro index/plan/DMV |
| 1 | 🏗️  Arsitektur Engine | [content/01-arsitektur-engine.md](content/01-arsitektur-engine.md) | Buffer pool, plan cache, optimizer, WAL, recovery model, SQLOS |
| 2 | 🌳 Indexing & Statistics | [content/02-indexing-statistics.md](content/02-indexing-statistics.md) | B-Tree, clustered/nonclustered, covering, lookup, statistik, fragmentasi, columnstore |
| 3 | 🔧 Tools | [content/03-tools.md](content/03-tools.md) | Query Store, top DMV, Extended Events, deadlock graph, troubleshooting workflow |
| 4 | 🎯 Tuning Methodology | [content/04-tuning-methodology.md](content/04-tuning-methodology.md) | Playbook 8-langkah, parameter sniffing, SARGability, tempdb, IQP, MGF |
| 5 | 🧭 Memilih Target Cloud | [content/05-memilih-target-cloud.md](content/05-memilih-target-cloud.md) | Decision tree VM vs MI vs DB, biaya, migrasi |
| 6 | 🖥️  SQL Server on Azure VM | [content/06-sql-on-azure-vm.md](content/06-sql-on-azure-vm.md) | VM size, storage caching, IaaS Agent, BPA, backup-to-URL |
| 7 | 🔷 Azure SQL Managed Instance | [content/07-azure-sql-mi.md](content/07-azure-sql-mi.md) | Service tier GP/BC, Intelligent Insights, Automatic Tuning, connection types |
| 8 | 🟦 Azure SQL Database | [content/08-azure-sql-database.md](content/08-azure-sql-database.md) | Service tier, Hyperscale, Serverless, Elastic Pool, QPI, retry logic |
| 9 | 📊 Monitoring End-to-End | [content/09-monitoring.md](content/09-monitoring.md) | Azure Monitor, Diagnostic Settings, KQL, Database Watcher, Arc, alert rules |
| 10 | 🏆 Capstone Projects | [content/10-capstone.md](content/10-capstone.md) | 3 project end-to-end + DP-300 cert path |

### Cara Belajar

```mermaid
flowchart LR
    A[Baca konsep] --> B[Lihat diagram]
    B --> C[Coba contoh kode di lab lokal]
    C --> D[Kerjakan exercise]
    D --> E[Catat insight & wait stats]
    E --> F[Lanjut phase berikutnya]
```

> 💡 **Tip**: jangan loncat. Phase 4 (Tuning Methodology) sangat bergantung pada Phase 1–3. Phase 6–8 bergantung pada pemahaman engine di Phase 1.

---

## 📦 Yang Anda Butuhkan

### Software (gratis)
- **SQL Server 2022/2025 Developer Edition** (Windows) atau **SQL Server di Docker** (macOS/Linux)
- **SSMS** untuk Windows — [download](https://learn.microsoft.com/sql/ssms/download-sql-server-management-studio-ssms)
- **VS Code + MSSQL extension** untuk cross-platform — [docs](https://learn.microsoft.com/sql/tools/visual-studio-code-extensions/mssql/mssql-extension-visual-studio-code) *(Azure Data Studio sudah retired Feb 2026)*
- **Sample database**: [AdventureWorks](https://learn.microsoft.com/sql/samples/adventureworks-install-configure) atau [Wide World Importers](https://learn.microsoft.com/sql/samples/wide-world-importers-what-is)

### Akun Cloud (untuk Phase 5–9)
- [Azure Free Account](https://azure.microsoft.com/free/) — kredit USD 200 untuk 30 hari
- [Azure SQL Database Free Offer](https://learn.microsoft.com/azure/azure-sql/database/free-offer) — selalu-gratis sampai 100k vCore-second/bulan
- [Microsoft Learn Sandbox](https://learn.microsoft.com/training/) — gratis tanpa subscription

---

## 🗺️ Sumber Referensi

Seluruh materi merujuk ke dokumentasi resmi **[Microsoft Learn](https://learn.microsoft.com/sql/)**. Setiap section di file [content/](content/) menyertakan link ke artikel sumber agar pembaca dapat membaca lebih dalam dan memverifikasi informasi terbaru.

Topik kunci yang banyak dirujuk:
- [SQL Server Database Engine](https://learn.microsoft.com/sql/relational-databases/database-engine-overview)
- [Query Store](https://learn.microsoft.com/sql/relational-databases/performance/monitoring-performance-by-using-the-query-store)
- [Intelligent Query Processing](https://learn.microsoft.com/sql/relational-databases/performance/intelligent-query-processing)
- [Wait Statistics & DMV](https://learn.microsoft.com/sql/relational-databases/system-dynamic-management-views/sys-dm-os-wait-stats-transact-sql)
- [Azure SQL documentation](https://learn.microsoft.com/azure/azure-sql/)
- [Database Watcher (preview)](https://learn.microsoft.com/azure/azure-sql/database-watcher-overview)

---

## 🤝 Kontribusi

Pull request untuk koreksi typo, perbaikan teknis, penambahan contoh, atau update terhadap perubahan Microsoft Learn dipersilakan. Untuk perubahan besar, buka [issue](https://github.com/edhotp/Belajar-Tuning-SQL-Server/issues) terlebih dahulu.

## 📄 Lisensi

Konten dirilis di bawah [MIT License](LICENSE). Bebas dipakai, dimodifikasi, dan didistribusikan ulang dengan menyertakan notice copyright.

---

## ⚠️ Disclaimer

Mohon baca dengan saksama sebelum menggunakan materi ini.

### 1. Materi pembelajaran independen — bukan dokumentasi resmi
Repository ini adalah **catatan belajar pribadi** dan **tidak berafiliasi dengan, didukung oleh, atau di-sponsor oleh Microsoft Corporation**. "Microsoft", "SQL Server", "Azure", "Azure SQL Database", "Azure SQL Managed Instance", "Microsoft Learn", dan logo terkait adalah merek dagang milik **Microsoft Corporation**.

### 2. Sumber resmi adalah Microsoft Learn
Selalu rujuk [learn.microsoft.com](https://learn.microsoft.com/sql/) sebagai **sumber kebenaran**. Apabila ada perbedaan antara materi di repo ini dan dokumentasi Microsoft, **dokumentasi Microsoft yang berlaku**. Produk dan layanan Microsoft dapat berubah sewaktu-waktu (fitur ditambah, di-deprecate, harga berubah, default berubah).

### 3. Disediakan apa adanya — tanpa jaminan
Materi disediakan **"AS IS"** tanpa jaminan apa pun, baik tersurat maupun tersirat. Penulis **tidak bertanggung jawab** atas kerugian, downtime, kehilangan data, biaya cloud yang membengkak, atau kerusakan lain yang timbul dari penggunaan informasi atau script di repo ini.

### 4. Jangan jalankan di production tanpa pengujian
Semua contoh kode, perintah `ALTER DATABASE`, konfigurasi `sp_configure`, trace flag, query DMV, dan setting Azure ditujukan untuk **lingkungan pembelajaran / lab**. **Wajib uji terlebih dahulu di non-production** dan pahami implikasi sebelum diterapkan ke environment produksi. Beberapa operasi (rebuild index, ubah isolation level, restart service) dapat menyebabkan blocking, downtime, atau peningkatan biaya.

### 5. Pertimbangan biaya cloud
Lab yang melibatkan Azure (provisioning VM, MI, SQL DB, Log Analytics, Database Watcher, dll.) **menimbulkan biaya** sesuai harga Microsoft Azure yang berlaku. Selalu **matikan / hapus resource** setelah lab selesai. Penulis tidak bertanggung jawab atas tagihan Azure yang timbul.

### 6. Keamanan & kredensial
Contoh password seperti `YourStrong!Passw0rd` **hanya untuk demo lokal** — **jangan pernah dipakai di environment nyata**. Selalu gunakan password kuat unik, Azure Key Vault, Managed Identity, atau credential manager untuk production.

### 7. Akurasi & versi
Materi ditulis berdasarkan informasi yang berlaku per **April 2026**. Default value, batas (limit), nama tier, dan ketersediaan fitur dapat **berubah seiring waktu**. Periksa selalu dokumentasi resmi terbaru sebelum mengambil keputusan arsitektur.

### 8. Kontribusi pihak ketiga & link eksternal
Repo ini me-link ke artikel Microsoft Learn dan sumber pihak ketiga lainnya. Penulis **tidak mengontrol** dan **tidak menjamin** isi situs eksternal tersebut.

### 9. Tidak menyertakan konten berhak cipta tanpa atribusi
Penjelasan ditulis ulang dengan kata-kata sendiri; contoh kode merupakan idiom umum SQL/T-SQL atau adaptasi konsep dari dokumentasi publik dengan link ke sumber. **Tidak ada salinan substansial** dari konten Microsoft Learn yang dimasukkan tanpa atribusi.

> Dengan menggunakan, membaca, atau men-fork repository ini, Anda dianggap setuju dengan disclaimer di atas.

---

<sub>Dibuat untuk komunitas SQL Server & Azure Data Indonesia.</sub>
