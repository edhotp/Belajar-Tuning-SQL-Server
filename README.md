# Belajar Troubleshoot & Fine-Tuning SQL Server

Materi pembelajaran berbahasa Indonesia untuk **troubleshoot dan fine-tuning SQL Server**, mencakup:

- **SQL Server fundamental** (untuk pemula absolut)
- **SQL Server on Azure VM (IaaS)**
- **Azure SQL Managed Instance**
- **Azure SQL Database (PaaS)**

Disusun bertahap dari konsep paling dasar (apa itu database, T-SQL, ACID) sampai topik advanced (Query Store, Intelligent Query Processing, Hyperscale, Database Watcher).

## Mulai Belajar

➡️ Buka [content/README.md](content/README.md) untuk daftar isi lengkap dan urutan belajar.

| Phase | Topik |
|---|---|
| 0 | Fundamental untuk pemula |
| 1 | Arsitektur SQL Server Engine |
| 2 | Indexing & Statistics |
| 3 | Tools: Query Store, DMV, Extended Events |
| 4 | Tuning Methodology |
| 5 | Memilih Target Cloud (VM vs MI vs DB) |
| 6 | SQL Server on Azure VM |
| 7 | Azure SQL Managed Instance |
| 8 | Azure SQL Database (PaaS) |
| 9 | Monitoring End-to-End |
| 10 | Capstone Projects |

## Sumber Referensi

Seluruh materi merujuk ke dokumentasi resmi **[Microsoft Learn](https://learn.microsoft.com/sql/)**. Setiap bagian menyertakan link ke artikel sumber agar pembaca dapat membaca lebih dalam dan memverifikasi informasi terbaru.

## Cara Berkontribusi

Pull request untuk koreksi typo, perbaikan teknis, atau penambahan contoh dipersilakan. Untuk perubahan besar, buka issue terlebih dahulu untuk diskusi.

## Lisensi

Konten dirilis di bawah [MIT License](LICENSE). Bebas dipakai, dimodifikasi, dan didistribusikan ulang dengan menyertakan notice copyright.

---

## ⚠️ Disclaimer

Mohon baca dengan saksama sebelum menggunakan materi ini.

1. **Materi pembelajaran independen — bukan dokumentasi resmi.**
   Repository ini adalah **catatan belajar pribadi** dan **tidak berafiliasi dengan, didukung oleh, atau di-sponsor oleh Microsoft Corporation**. "Microsoft", "SQL Server", "Azure", "Azure SQL Database", "Azure SQL Managed Instance", "Microsoft Learn", dan logo terkait adalah merek dagang milik Microsoft Corporation.

2. **Sumber resmi adalah Microsoft Learn.**
   Selalu rujuk [learn.microsoft.com](https://learn.microsoft.com/sql/) sebagai **sumber kebenaran**. Apabila ada perbedaan antara materi di repo ini dan dokumentasi Microsoft, **dokumentasi Microsoft yang berlaku**. Produk dan layanan Microsoft dapat berubah sewaktu-waktu (fitur ditambah, di-deprecate, harga berubah, default berubah).

3. **Disediakan apa adanya — tanpa jaminan.**
   Materi disediakan **"AS IS"** tanpa jaminan apa pun, baik tersurat maupun tersirat. Penulis **tidak bertanggung jawab** atas kerugian, downtime, kehilangan data, biaya cloud yang membengkak, atau kerusakan lain yang timbul dari penggunaan informasi atau script di repo ini.

4. **Jangan jalankan di production tanpa pengujian.**
   Semua contoh kode, perintah `ALTER DATABASE`, konfigurasi `sp_configure`, trace flag, query DMV, dan setting Azure ditujukan untuk **lingkungan pembelajaran / lab**. **Wajib uji terlebih dahulu di non-production** dan pahami implikasi sebelum diterapkan ke environment produksi. Beberapa operasi (rebuild index, ubah isolation level, restart service) dapat menyebabkan blocking, downtime, atau peningkatan biaya.

5. **Pertimbangan biaya cloud.**
   Lab yang melibatkan Azure (provisioning VM, MI, SQL DB, Log Analytics, Database Watcher, dll.) **menimbulkan biaya** sesuai harga Microsoft Azure yang berlaku. Selalu **matikan / hapus resource** setelah lab selesai. Penulis tidak bertanggung jawab atas tagihan Azure yang timbul.

6. **Keamanan & kredensial.**
   Contoh password seperti `YourStrong!Passw0rd` **hanya untuk demo lokal** — **jangan pernah dipakai di environment nyata**. Selalu gunakan password kuat unik, Azure Key Vault, Managed Identity, atau credential manager untuk production.

7. **Akurasi & versi.**
   Materi ditulis berdasarkan informasi yang berlaku per **April 2026**. Default value, batas (limit), nama tier, dan ketersediaan fitur dapat **berubah seiring waktu**. Periksa selalu dokumentasi resmi terbaru sebelum mengambil keputusan arsitektur.

8. **Kontribusi pihak ketiga & link eksternal.**
   Repo ini me-link ke artikel Microsoft Learn dan sumber pihak ketiga lainnya. Penulis **tidak mengontrol** dan **tidak menjamin** isi situs eksternal tersebut.

9. **Tidak menyertakan konten berhak cipta tanpa atribusi.**
   Penjelasan ditulis ulang dengan kata-kata sendiri, contoh kode merupakan idiom umum SQL/T-SQL atau adaptasi konsep dari dokumentasi publik dengan link ke sumber. Tidak ada salinan substansial dari konten Microsoft Learn yang dimasukkan tanpa atribusi.

Dengan menggunakan / membaca / men-fork repository ini, Anda setuju dengan disclaimer di atas.
