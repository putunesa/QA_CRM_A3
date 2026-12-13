# Kartu Planka — QA Squad CRM A3 (2 Des 2026)

Cara pakai: buat kartu di daftar yang disebut, salin Judul, pasang Anggota & Label, salin Deskripsi, lalu buat checklist "Acceptance Criteria" dan "Definition of Done".


# A. Dokumen QA (daftar Done)

---
## Kartu 1
**Judul:** [QA] Revisi Dokumen QA v1.6 sesuai web week9 (alur See more) A3
**Daftar:** Done
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** High Priority, QA

**Deskripsi:**

**Document:** QA_TC_TS_UC_A3_Revisi_v1.6.docx

**Category:** Dokumentasi QA

**Related:** UC-A3-001 s.d. UC-A3-010 / TC1–TC50

**Web:** https://andima-crm-git-week9-deviden.vercel.app

**Summary:** Dokumen QA disusun ulang untuk web week9. Tombol Add New Task sudah tidak ada; form tugas sekarang dibuka dari My Tasks → "See more..." (kolom Detail) → "Lengkapi / Edit Laporan". Semua 50 test case dieksekusi ulang: 25 Passed, 23 Failed, 2 Skipped (penyimpanan sengaja tidak dilakukan agar data web tidak berubah).

**Yang diperbarui:**

1. Riwayat revisi versi 1.6.
2. Langkah dan prasyarat UC-A3-001 s.d. UC-A3-005 mengikuti alur See more.
3. Bab 6: hasil eksekusi TC1–TC50 (hasil aktual, status, bug).
4. Bab 7: temuan web yang belum sesuai FR/TR.
5. Bukti pengujian (51 screenshot) di folder Bukti_Pengujian_02Des2026.

**Checklist — Acceptance Criteria:**
- [x] Seluruh test case mengacu FR/TR A3 dan web week9.
- [x] Setiap TC Failed memiliki nomor bug.

**Checklist — Definition of Done:**
- [x] Dokumen v1.6 dan PDF pratinjau tersimpan.
- [ ] Dokumen dibagikan ke tim.

---
## Kartu 2
**Judul:** [QA] Bug Report web week9 — 22 bug (BUG-FN-001 s.d. 022) A3
**Daftar:** Done
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** High Priority, QA

**Deskripsi:**

**Document:** Bug_Report_A3_week9_02Des2026.docx

**Category:** Bug Report

**Related:** UC-A3-001 s.d. UC-A3-010

**Web:** https://andima-crm-git-week9-deviden.vercel.app

**Summary:** Semua penyimpangan dari FR/TR pada web week9 dicatat dalam 22 bug lengkap dengan langkah reproduksi, expected, actual, dan screenshot. Detail tiap bug ada di kartu bagian C.

**Isi:**

1. BUG-FN-001 — [Input My Task] Origin dan Destination tidak terkunci, masih bisa diketik bebas (Major (S3), High)
2. BUG-FN-002 — [Input My Task] Company bisa diganti, tetapi hanya Sales Executive yang ikut berubah sehingga data tidak cocok (Major (S3), High)
3. BUG-FN-003 — [Input My Task] Dropdown memuat semua company dengan Sales Executive berbeda, bukan hanya milik pasangan Field Agent (Major (S3), Medium)
4. BUG-FN-004 — [My Task] Tidak ada tombol Do My Task; tugas dibuka lewat See more... lalu Lengkapi / Edit Laporan (Minor (S4), Medium)
5. BUG-FN-005 — [Field Task Report Details] Tombol Lengkapi / Edit Laporan muncul sesaat dan bisa membuka form edit tugas yang sudah Has Issue/Completed (Major (S3), High)
6. BUG-FN-006 — [My Task] Status tugas di tabel berbeda dengan status di detail (Minor (S4), Medium)
7. BUG-FN-007 — [Input My Task – GPS] Koordinat tidak terekam otomatis; masih memakai tombol Pin Lokasi dan waktu dari browser (Major (S3), Medium)
8. BUG-FN-008 — [Input My Task – GPS] Bisa lanjut ke Dokumentasi tanpa koordinat GPS (Major (S3), High)
9. BUG-FN-009 — [Input My Task – Step 2] Foto wajib bisa diganti dengan file dari perangkat lewat tombol Replace (Major (S3), Medium)
10. BUG-FN-010 — [Input My Task – Step 2] Format dokumen tidak divalidasi: DOCX dan SVG diterima (Major (S3), Medium)
11. BUG-FN-011 — [Input My Task – Step 2] Unggahan yang gagal tetap tampil seolah berhasil (Major (S3), Medium)
12. BUG-FN-012 — [Input My Task – Issue] Done tanpa memilih Yes/No tetap dikirim seperti "No" (Major (S3), High)
13. BUG-FN-013 — [Input My Task – Issue] Batas catatan kendala 50 kata, bukan 100 kata (Minor (S4), Medium)
14. BUG-FN-014 — [Input My Task – Kamera] Alamat pada watermark memakai Origin tugas, bukan lokasi GPS (Minor (S4), Low)
15. BUG-FN-015 — [Navigasi] Bahasa ID tidak menerjemahkan tab dan tombol di My Task (Minor (S4), Low)
16. BUG-FN-016 — [Dashboard] Kartu KPI tanpa Assigned/In Progress dan Recent Jobs tanpa kolom Sales Executive (Minor (S4), Medium)
17. BUG-FN-017 — [Dashboard] Saat refresh tampil angka 0 dan "No job data available yet." sebelum data muncul (Minor (S4), Medium)
18. BUG-FN-018 — [Field Reports] Laporan Has Issue tidak tampil dan urutan kolom tidak sesuai FR (Major (S3), Medium)
19. BUG-FN-019 — [Field Reports – Worksheet] Latitude dan Longitude tidak tampil (Minor (S4), Medium)
20. BUG-FN-020 — [Field Reports] Klik status Completed memunculkan pop-up (Trivial (S5), Low)
21. BUG-FN-021 — [Field Reports] Tidak ada filter status, filter tanggal, dan ekspor (Minor (S4), Medium)
22. BUG-FN-022 — [My Task / Field Reports] Paginasi tetap tampil walau data ≤ 10 atau kosong (Trivial (S5), Low)

**Checklist — Acceptance Criteria:**
- [x] Setiap bug punya langkah, data uji, expected, actual, dan lampiran.

**Checklist — Definition of Done:**
- [x] Bug report dan PDF pratinjau tersimpan.
- [ ] Bug report dibagikan ke tim developer.


# B. Automation Katalon per Use Case (daftar Doing)

---
## Kartu 3
**Judul:** [QA] Automation Katalon UC-A3-001 — Memulai Tugas dan Memilih Data Referensi Pekerjaan A3
**Daftar:** Doing
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-001 (TC1, TC2, TC3, TC4, TC5)

**Requirement:** FR-A3-005 (FR-A3-005.2, FR-A3-005.7 s.d. FR-A3-005.9), TR-A3-002, TR-A3-003

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-001 Memulai Tugas dan Data Referensi · Test Suite TS_UC_A3_001

**Summary:** 5 test case UC-A3-001 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil eksekusi di dokumen v1.6):**

1. TC1 Memilih opsi dropdown referensi — Expected: Kelima data terisi otomatis dan terkunci → Failed (BUG-FN-001, BUG-FN-002)
2. TC2 Opsi dropdown belum dipilih — Expected: Tetap di Step 1, dropdown ditandai wajib → Passed
3. TC3 Mengganti opsi pekerjaan — Expected: Kelima data berganti sesuai opsi baru → Failed (BUG-FN-002)
4. TC4 Mengetik pada atribut terkunci — Expected: Origin tidak bisa diketik, nilai tetap → Failed (BUG-FN-001)
5. TC5 Memeriksa daftar opsi dropdown — Expected: Semua opsi milik 1 Sales Executive yang sama → Failed (BUG-FN-003)

**Checklist — Acceptance Criteria:**
- [x] TC1 dijalankan di Katalon — Failed (BUG-FN-001, BUG-FN-002)
- [x] TC2 dijalankan di Katalon — Passed
- [x] TC3 dijalankan di Katalon — Failed (BUG-FN-002)
- [x] TC4 dijalankan di Katalon — Failed (BUG-FN-001)
- [x] TC5 dijalankan di Katalon — Failed (BUG-FN-003)

**Checklist — Definition of Done:**
- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_001 dijalankan dan Report diekspor.
- [x] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---
## Kartu 4
**Judul:** [QA] Automation Katalon UC-A3-002 — Perekaman Koordinat GPS Otomatis A3
**Daftar:** Doing
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-002 (TC6, TC7, TC8, TC9, TC10)

**Requirement:** FR-A3-006 (FR-A3-006.3 s.d. FR-A3-006.6), TR-A3-004

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-002 Perekaman Koordinat GPS Otomatis · Test Suite TS_UC_A3_002

**Summary:** 5 test case UC-A3-002 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil eksekusi di dokumen v1.6):**

1. TC6 GPS diizinkan — Expected: Koordinat & timestamp tampil otomatis, tidak bisa diubah → Failed (BUG-FN-007)
2. TC7 Izin lokasi ditolak — Expected: Peringatan kendala GPS + tombol Coba Lagi → Passed
3. TC8 Izin ditolak lalu Coba Lagi — Expected: Koordinat terisi, Actual Cargo tetap → Passed
4. TC9 Ambil ulang GPS — Expected: Koordinat diperbarui, Actual Cargo tetap → Passed
5. TC10 Izin ditolak lalu lanjut ke Dokumentasi — Expected: Tombol ke Dokumentasi terkunci / tidak lanjut → Failed (BUG-FN-008)

**Checklist — Acceptance Criteria:**
- [ ] TC6 dijalankan di Katalon
- [ ] TC7 dijalankan di Katalon
- [ ] TC8 dijalankan di Katalon
- [ ] TC9 dijalankan di Katalon
- [ ] TC10 dijalankan di Katalon

**Checklist — Definition of Done:**
- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_002 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---
## Kartu 5
**Judul:** [QA] Automation Katalon UC-A3-003 — Pengisian Actual Cargo A3
**Daftar:** Doing
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-003 (TC11, TC12, TC13, TC14, TC15)

**Requirement:** FR-A3-006 (FR-A3-006.2, FR-A3-006.5, FR-A3-006.6), TR-A3-004

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-003 Pengisian Actual Cargo · Test Suite TS_UC_A3_003

**Summary:** 5 test case UC-A3-003 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil eksekusi di dokumen v1.6):**

1. TC11 Actual Cargo valid — Expected: Lanjut ke Dokumentasi → Passed
2. TC12 Piece Count kosong — Expected: Pesan "Piece Count is required." → Passed
3. TC13 Piece Count bukan angka — Expected: Pesan "Piece Count must be a positive number." → Passed
4. TC14 Actual Weight kosong — Expected: Pesan "Actual Weight is required." → Passed
5. TC15 Actual Weight nol — Expected: Pesan "Actual Weight must be a positive decimal number." → Passed

**Checklist — Acceptance Criteria:**
- [ ] TC11 dijalankan di Katalon
- [ ] TC12 dijalankan di Katalon
- [ ] TC13 dijalankan di Katalon
- [ ] TC14 dijalankan di Katalon
- [ ] TC15 dijalankan di Katalon

**Checklist — Definition of Done:**
- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_003 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---
## Kartu 6
**Judul:** [QA] Automation Katalon UC-A3-004 — Pengambilan Foto Wajib dan Unggah Dokumen A3
**Daftar:** Doing
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-004 (TC16, TC17, TC18, TC19, TC20)

**Requirement:** FR-A3-007 (FR-A3-007.1 s.d. FR-A3-007.6), TR-A3-005

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-004 Pengambilan Foto dan Unggah Dokumen · Test Suite TS_UC_A3_004

**Summary:** 5 test case UC-A3-004 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil eksekusi di dokumen v1.6):**

1. TC16 Foto dan dokumen lengkap — Expected: [4/4 Completed], dokumen tampil, Done aktif → Passed (– (temuan: BUG-FN-009, 011, 014))
2. TC17 Slot foto Angle 4 kosong — Expected: Done terkunci / pesan foto Angle 4 wajib → Passed
3. TC18 Dokumen Utama kosong — Expected: Pesan "Primary Document is required." → Passed
4. TC19 Dokumen Pendukung format DOCX — Expected: Berkas ditolak, pesan format tidak didukung → Failed (BUG-FN-010)
5. TC20 Mengganti Dokumen Utama — Expected: Berkas baru tampil, berkas lama hilang → Passed

**Checklist — Acceptance Criteria:**
- [ ] TC16 dijalankan di Katalon
- [ ] TC17 dijalankan di Katalon
- [ ] TC18 dijalankan di Katalon
- [ ] TC19 dijalankan di Katalon
- [ ] TC20 dijalankan di Katalon

**Checklist — Definition of Done:**
- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_004 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---
## Kartu 7
**Judul:** [QA] Automation Katalon UC-A3-005 — Finalisasi Tugas dan Pencatatan Kendala A3
**Daftar:** Doing
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-005 (TC21, TC22, TC23, TC24, TC25)

**Requirement:** FR-A3-008 (FR-A3-008.1 s.d. FR-A3-008.10), TR-A3-006

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-005 Finalisasi Tugas dan Pencatatan Kendala · Test Suite TS_UC_A3_005

**Summary:** 5 test case UC-A3-005 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil eksekusi di dokumen v1.6):**

1. TC21 Pilih No lalu Done — Expected: Task Completed, All Tasks +1 → Skipped
2. TC22 Pilih Yes dan isi catatan — Expected: Task Has Issue, tab Has Issue +1 → Skipped
3. TC23 Pilih Yes tanpa catatan — Expected: Pengiriman ditahan, catatan wajib diisi → Passed
4. TC24 Tidak memilih Yes No — Expected: Pengiriman ditahan, wajib pilih Yes/No → Failed (BUG-FN-012)
5. TC25 Catatan 105 kata — Expected: Input berhenti di 100 kata, penghitung 100 / 100 → Failed (BUG-FN-013)

**Checklist — Acceptance Criteria:**
- [ ] TC21 dijalankan di Katalon
- [ ] TC22 dijalankan di Katalon
- [ ] TC23 dijalankan di Katalon
- [ ] TC24 dijalankan di Katalon
- [ ] TC25 dijalankan di Katalon

**Checklist — Definition of Done:**
- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_005 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---
## Kartu 8
**Judul:** [QA] Automation Katalon UC-A3-006 — Navigasi Menu dan Pengalih Bahasa EN/ID A3
**Daftar:** Doing
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-006 (TC26, TC27, TC28, TC29, TC30)

**Requirement:** FR-A3-001 (FR-A3-001.1 s.d. FR-A3-001.8), TR-A3-001

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-006 Navigasi Menu dan Pengalih Bahasa · Test Suite TS_UC_A3_006

**Summary:** 5 test case UC-A3-006 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil eksekusi di dokumen v1.6):**

1. TC26 Struktur menu Field Agent — Expected: Tepat 3 menu berurutan, tanpa Need Backup → Passed
2. TC27 Berpindah menu — Expected: Rute berganti tanpa reload, sorotan berpindah → Passed
3. TC28 Mengganti bahasa ke ID — Expected: Seluruh label berbahasa Indonesia, data tidak berubah → Failed (BUG-FN-015)
4. TC29 Bahasa tetap setelah pindah halaman — Expected: Bahasa ID tetap dipakai → Passed
5. TC30 Akses tanpa sesi — Expected: Diarahkan ke halaman login → Passed

**Checklist — Acceptance Criteria:**
- [ ] TC26 dijalankan di Katalon
- [ ] TC27 dijalankan di Katalon
- [ ] TC28 dijalankan di Katalon
- [ ] TC29 dijalankan di Katalon
- [ ] TC30 dijalankan di Katalon

**Checklist — Definition of Done:**
- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_006 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---
## Kartu 9
**Judul:** [QA] Automation Katalon UC-A3-007 — Field Agent Dashboard A3
**Daftar:** Doing
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-007 (TC31, TC32, TC33, TC34, TC35)

**Requirement:** FR-A3-002, FR-A3-003, FR-A3-004, FR-A3-001.9 s.d. FR-A3-001.11, TR-A3-001

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-007 Field Agent Dashboard · Test Suite TS_UC_A3_007

**Summary:** 5 test case UC-A3-007 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil eksekusi di dokumen v1.6):**

1. TC31 Kartu KPI dashboard — Expected: Lima kartu status tampil → Failed (BUG-FN-016)
2. TC32 Donut Chart konsisten — Expected: Segmen dan persentase sama dengan kartu → Passed
3. TC33 Recent Jobs — Expected: Enam kolom sesuai urutan FR → Failed (BUG-FN-016)
4. TC34 Tautan navigasi cepat — Expected: Pindah ke halaman terkait → Passed
5. TC35 Skeleton loading saat refresh — Expected: Skeleton tampil lalu diganti data → Failed (BUG-FN-017)

**Checklist — Acceptance Criteria:**
- [ ] TC31 dijalankan di Katalon
- [ ] TC32 dijalankan di Katalon
- [ ] TC33 dijalankan di Katalon
- [ ] TC34 dijalankan di Katalon
- [ ] TC35 dijalankan di Katalon

**Checklist — Definition of Done:**
- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_007 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---
## Kartu 10
**Judul:** [QA] Automation Katalon UC-A3-008 — Field Reports dan Worksheet Read-Only A3
**Daftar:** Doing
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-008 (TC36, TC37, TC38, TC39, TC40)

**Requirement:** FR-A3-009 (FR-A3-009.1 s.d. FR-A3-009.6), TR-A3-007

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-008 Field Reports Read-Only · Test Suite TS_UC_A3_008

**Summary:** 5 test case UC-A3-008 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil eksekusi di dokumen v1.6):**

1. TC36 Daftar Field Reports — Expected: Kolom sesuai urutan FR, Sales Executive terisi → Failed (BUG-FN-018)
2. TC37 See More worksheet read-only — Expected: Worksheet lengkap dan tidak bisa diubah → Failed (BUG-FN-019)
3. TC38 Klik status Yes Issue — Expected: Pop-up detail issue tampil → Failed (BUG-FN-018)
4. TC39 Klik status No Complete — Expected: Tidak ada pop-up → Failed (BUG-FN-020)
5. TC40 Mengubah laporan selesai — Expected: Tidak ada kontrol ubah/hapus → Passed

**Checklist — Acceptance Criteria:**
- [ ] TC36 dijalankan di Katalon
- [ ] TC37 dijalankan di Katalon
- [ ] TC38 dijalankan di Katalon
- [ ] TC39 dijalankan di Katalon
- [ ] TC40 dijalankan di Katalon

**Checklist — Definition of Done:**
- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_008 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---
## Kartu 11
**Judul:** [QA] Automation Katalon UC-A3-009 — Daftar My Task: Pencarian, Filter Tab Status, dan Paginasi A3
**Daftar:** Doing
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-009 (TC41, TC42, TC43, TC44, TC45)

**Requirement:** FR-A3-005 (FR-A3-005.1 s.d. FR-A3-005.6), TR-A3-002

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-009 Daftar My Task Pencarian Filter Paginasi · Test Suite TS_UC_A3_009

**Summary:** 5 test case UC-A3-009 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil eksekusi di dokumen v1.6):**

1. TC41 Daftar My Task — Expected: Kolom sesuai FR, maks. 10 baris, paginasi sesuai jumlah data → Failed (BUG-FN-004, BUG-FN-022)
2. TC42 Mencari Job Number — Expected: Hanya baris yang cocok yang tampil → Passed
3. TC43 Menyaring dengan tab status — Expected: Empat tab tersedia, baris sesuai status → Failed (BUG-FN-004)
4. TC44 Kata kunci tidak ditemukan — Expected: Pesan data tidak ditemukan, paginasi disembunyikan → Failed (BUG-FN-022)
5. TC45 Mengosongkan pencarian — Expected: Daftar kembali seperti semula → Passed

**Checklist — Acceptance Criteria:**
- [ ] TC41 dijalankan di Katalon
- [ ] TC42 dijalankan di Katalon
- [ ] TC43 dijalankan di Katalon
- [ ] TC44 dijalankan di Katalon
- [ ] TC45 dijalankan di Katalon

**Checklist — Definition of Done:**
- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_009 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---
## Kartu 12
**Judul:** [QA] Automation Katalon UC-A3-010 — Pencarian, Filter, dan Ekspor Field Reports A3
**Daftar:** Doing
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-010 (TC46, TC47, TC48, TC49, TC50)

**Requirement:** TR-A3-007, FR-A3-009.1

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-010 Pencarian Filter Ekspor Field Reports · Test Suite TS_UC_A3_010

**Summary:** 5 test case UC-A3-010 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil eksekusi di dokumen v1.6):**

1. TC46 Paginasi Field Reports — Expected: 10 baris per halaman → Passed
2. TC47 Mencari laporan — Expected: Hanya laporan yang cocok yang tampil → Passed
3. TC48 Filter status dan rentang tanggal — Expected: Kontrol filter tersedia dan menyaring laporan → Failed (BUG-FN-021)
4. TC49 Ekspor laporan — Expected: Tombol ekspor tersedia dan berfungsi → Failed (BUG-FN-021)
5. TC50 Pencarian tanpa hasil — Expected: Empty state; ekspor dan paginasi disembunyikan → Failed (BUG-FN-022)

**Checklist — Acceptance Criteria:**
- [ ] TC46 dijalankan di Katalon
- [ ] TC47 dijalankan di Katalon
- [ ] TC48 dijalankan di Katalon
- [ ] TC49 dijalankan di Katalon
- [ ] TC50 dijalankan di Katalon

**Checklist — Definition of Done:**
- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_010 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.


# C. Bug web week9 (daftar To Do / Bug)

---
## Kartu 13
**Judul:** [BUG] BUG-FN-001 [Input My Task] Origin dan Destination tidak terkunci, masih bisa diketik bebas
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** High Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-001

**Related:** UC-A3-001 / TC1, TC4

**Modul:** My Task — Input My Task Step 1

**Requirement:** FR-A3-005.9; TR-A3-003 (Auto-Population & State Binding, Aturan Integrasi)

**Severity:** Major (S3)

**Priority:** High

**Data Uji:** Tugas: JOB-2611-0020 (PT Andalas Mitra Kargoh); Teks diketik: " Ketik Manual"

**Expected:** Origin dan Destination terisi otomatis dari opsi dropdown dan terkunci (read-only), sehingga tidak bisa diketik.

**Actual:** Origin dan Destination tidak memiliki atribut read-only. Teks yang diketik masuk ke Origin, nilainya menjadi "Kota Yog Ketik Manualyakarta (Jogja), D.I. Yogyakarta, Indonesia". Hanya Sales Executive yang terkunci.

**Lampiran:** TC4_origin_diketik.png, TC1_form_terisi.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** Ditemukan di TC1 (cek atribut read-only) dan TC4 (mengetik pada Origin).

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2611-0020, klik "See more..." di kolom Detail.
4. Pada pop-up Field Task Report Details, klik "Lengkapi / Edit Laporan" (tombol muncul saat detail sedang dimuat).
5. Form "Input My Task – Step 1 of 2" terbuka.
6. Klik kolom Origin, lalu ketik " Ketik Manual".

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-005.9).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 14
**Judul:** [BUG] BUG-FN-002 [Input My Task] Company bisa diganti, tetapi hanya Sales Executive yang ikut berubah sehingga data tidak cocok
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** High Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-002

**Related:** UC-A3-001 / TC1, TC3

**Modul:** My Task — Input My Task Step 1

**Requirement:** FR-A3-005.9; TR-A3-003 (Aturan Integrasi: nilai harus cocok dengan referensi pekerjaan yang valid)

**Severity:** Major (S3)

**Priority:** High

**Data Uji:** Tugas: JOB-2611-0020; Company awal: PT Andalas Mitra Kargoh → PT Borneo Sentosa Cargo

**Expected:** Data referensi terkunci sesuai tugas. Jika opsi pekerjaan diganti, kelima data (Job Number, Customer, Sales Executive, Origin, Destination) ikut berganti sesuai opsi baru.

**Actual:** Company bisa diganti. Sales Executive berubah menjadi "Satya Nugraha", tetapi Job Number tetap #JOB-2611-0020 dan Origin/Destination tetap Kota Yogyakarta → Kuala Lumpur. Data pada form jadi tidak cocok satu sama lain.

**Lampiran:** TC3_ganti_company.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** Risiko data mismatch jika laporan disimpan.

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2611-0020, klik "See more..." di kolom Detail.
4. Pada pop-up Field Task Report Details, klik "Lengkapi / Edit Laporan" (tombol muncul saat detail sedang dimuat).
5. Form "Input My Task – Step 1 of 2" terbuka.
6. Pada dropdown Company, ganti "PT Andalas Mitra Kargoh" menjadi "PT Borneo Sentosa Cargo".

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-005.9).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 15
**Judul:** [BUG] BUG-FN-003 [Input My Task] Dropdown memuat semua company dengan Sales Executive berbeda, bukan hanya milik pasangan Field Agent
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-003

**Related:** UC-A3-001 / TC5

**Modul:** My Task — Input My Task Step 1 (dropdown Company)

**Requirement:** FR-A3-005 Business Rules; TR-A3-003 (Aturan Integrasi: opsi difilter berdasarkan field_agent_id 1:1 sales_executive_id)

**Severity:** Major (S3)

**Priority:** Medium

**Data Uji:** Akun: Mariani Silaban (pasangan Sales Executive: Zefanya Christian Sutjahja)

**Expected:** Dropdown hanya berisi pekerjaan milik Field Agent yang login, sehingga semua opsi memiliki Sales Executive yang sama (Zefanya Christian Sutjahja).

**Actual:** Dropdown berisi 32 company. Sales Executive berbeda-beda: CV Multi Jasa Gacor → Kentson Thiodarent, PT Borneo Sentosa Cargo → Satya Nugraha, PT AYUTRANS UTAMA → Samuel Mulyadinata.

**Lampiran:** TC5_opsi_SE_berbeda.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** –

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2611-0020, klik "See more..." di kolom Detail.
4. Pada pop-up Field Task Report Details, klik "Lengkapi / Edit Laporan" (tombol muncul saat detail sedang dimuat).
5. Form "Input My Task – Step 1 of 2" terbuka.
6. Buka dropdown Company dan pilih beberapa opsi bergantian: PT Andalas Mitra Kargoh, CV Multi Jasa Gacor, PT Borneo Sentosa Cargo, PT AYUTRANS UTAMA.
7. Perhatikan nilai Sales Executive (HQ).

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-005 Business Rules).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 16
**Judul:** [BUG] BUG-FN-004 [My Task] Tidak ada tombol Do My Task; tugas dibuka lewat See more... lalu Lengkapi / Edit Laporan
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-004

**Related:** UC-A3-001, UC-A3-009 / TC1–TC5 (prasyarat), TC41, TC43

**Modul:** My Task — daftar tugas

**Requirement:** FR-A3-005.3, FR-A3-005.5, FR-A3-005.7

**Severity:** Minor (S4)

**Priority:** Medium

**Data Uji:** Akun: maria@andima.co.id

**Expected:** Kolom Action berisi tombol Do My Task untuk tugas berstatus Assigned. Saat diklik, status berubah menjadi In Progress dan formulir pengerjaan terbuka. Tersedia tab Assigned, In Progress, Completed, Has Issue.

**Actual:** Tidak ada kolom Action dan tombol Do My Task. Yang ada kolom Detail dengan tombol "See more..." (membuka pop-up detail laporan), lalu tombol "Lengkapi / Edit Laporan". Tab hanya All Tasks, Assignments (0), dan Has Issue. Tidak ada tugas Assigned, jadi perubahan status ke In Progress tidak bisa diuji.

**Lampiran:** MyTask_SeeMore_Assignments0.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** Add New Task sudah dihapus (sesuai FR-A3-005.2).

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul.
3. Perhatikan kolom tabel, tab status, dan tombol pada setiap baris.

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-005.3, FR-A3-005.5, FR-A3-005.7).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 17
**Judul:** [BUG] BUG-FN-005 [Field Task Report Details] Tombol Lengkapi / Edit Laporan muncul sesaat dan bisa membuka form edit tugas yang sudah Has Issue/Completed
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** High Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-005

**Related:** UC-A3-001 / TC1–TC5 (prasyarat)

**Modul:** My Task — pop-up Field Task Report Details

**Requirement:** TR-A3-007 (arsip laporan read-only); FR-A3-005.7

**Severity:** Major (S3)

**Priority:** High

**Data Uji:** Tugas: JOB-2611-0020 (Has Issue), JOB-2611-0022 (Completed)

**Expected:** Laporan yang sudah Completed/Has Issue bersifat read-only: tombol edit tidak tampil dan form edit tidak bisa dibuka.

**Actual:** Saat detail dimuat, tombol "Lengkapi / Edit Laporan" tampil dan bisa diklik. Setelah data selesai dimuat, tombol hilang. Jika diklik sebelum hilang, form Input My Task Step 1 untuk tugas tersebut terbuka dan bisa diisi ulang.

**Lampiran:** Detail_tombol_Lengkapi_saat_loading.png, TC1_form_terisi.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** Karena tidak ada tugas Assigned, TC1–TC5 hanya bisa dijalankan lewat celah ini.

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul.
3. Klik "See more..." pada JOB-2611-0020 (status Has Issue).
4. Selagi detail masih dimuat (± 1–10 detik), klik "Lengkapi / Edit Laporan".

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (TR-A3-007 (arsip laporan read-only)).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 18
**Judul:** [BUG] BUG-FN-006 [My Task] Status tugas di tabel berbeda dengan status di detail
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-006

**Related:** UC-A3-001 / TC1 (prasyarat)

**Modul:** My Task — daftar tugas & Field Task Report Details

**Requirement:** FR-A3-005 (Data Requirements: Status Task)

**Severity:** Minor (S4)

**Priority:** Medium

**Data Uji:** Tugas: JOB-2611-0022 (PT Nusantara Logistik Jaya)

**Expected:** Status tugas sama di tabel dan di detail.

**Actual:** Di tabel tertulis "Has Issue", tetapi di detail tertulis "Completed" dan "Issue Resolved". Saat detail masih dimuat, badge sempat menampilkan "Has Issue".

**Lampiran:** Detail_Completed_vs_list_HasIssue.png, MyTask_SeeMore_Assignments0.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** –

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks.
3. Lihat status JOB-2611-0022 di tabel.
4. Klik "See more..." pada JOB-2611-0022 dan tunggu detail selesai dimuat.

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-005 (Data Requirements: Status Task)).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 19
**Judul:** [BUG] BUG-FN-007 [Input My Task – GPS] Koordinat tidak terekam otomatis; masih memakai tombol Pin Lokasi dan waktu dari browser
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-007

**Related:** UC-A3-002 / TC6

**Modul:** Input My Task — Step 1 (GPS)

**Requirement:** FR-A3-006.3, FR-A3-006.4; TR-A3-004 (Geolocation tanpa cache, penghapusan pin manual, server-side timestamp)

**Severity:** Major (S3)

**Priority:** Medium

**Data Uji:** Lokasi Chrome: -6.104, 106.88 (izin diizinkan)

**Expected:** Koordinat origin dan destinasi terekam otomatis tanpa tombol pin; timestamp dibuat di server saat penyimpanan.

**Actual:** Sebelum Pin Lokasi diklik, status "GPS: Belum Terekam" dan Waktu "Belum terekam (Klik Pin)". Koordinat baru terisi setelah tombol Pin Lokasi diklik. Hanya satu titik yang direkam, dan waktu dibuat di browser lalu dikirim sebagai "serverTimestamp".

**Lampiran:** TC6_GPS_Pin_manual.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** –

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2611-0020, klik "See more..." di kolom Detail.
4. Pada pop-up Field Task Report Details, klik "Lengkapi / Edit Laporan" (tombol muncul saat detail sedang dimuat).
5. Form "Input My Task – Step 1 of 2" terbuka.
6. Perhatikan bagian GPS sebelum dan sesudah tombol "Pin Lokasi" diklik.

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-006.3, FR-A3-006.4).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 20
**Judul:** [BUG] BUG-FN-008 [Input My Task – GPS] Bisa lanjut ke Dokumentasi tanpa koordinat GPS
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** High Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-008

**Related:** UC-A3-002 / TC10

**Modul:** Input My Task — Step 1 (GPS)

**Requirement:** FR-A3-006.5

**Severity:** Major (S3)

**Priority:** High

**Data Uji:** Izin lokasi: ditolak; Piece Count 12; Actual Weight 245.5

**Expected:** Tombol menuju Dokumentasi tetap tertahan selama koordinat GPS belum terekam.

**Actual:** Halaman "Step 2 of 2" tetap terbuka walaupun GPS masih "Belum Terekam".

**Lampiran:** TC10_lanjut_tanpa_GPS.png, TC7_izin_ditolak.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** –

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2611-0020, klik "See more..." di kolom Detail.
4. Pada pop-up Field Task Report Details, klik "Lengkapi / Edit Laporan" (tombol muncul saat detail sedang dimuat).
5. Form "Input My Task – Step 1 of 2" terbuka.
6. Tolak izin lokasi di browser, klik Pin Lokasi (muncul pesan izin ditolak).
7. Isi Piece Count 12 dan Actual Weight 245.5, lalu klik "Proceed to Documentation".

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-006.5).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 21
**Judul:** [BUG] BUG-FN-009 [Input My Task – Step 2] Foto wajib bisa diganti dengan file dari perangkat lewat tombol Replace
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-009

**Related:** UC-A3-004 / TC16 (temuan tambahan)

**Modul:** Input My Task — Step 2 (Mandatory Photos)

**Requirement:** FR-A3-007.2; TR-A3-005 (Pembatasan Live Camera Stream)

**Severity:** Major (S3)

**Priority:** Medium

**Data Uji:** File: front_baru.jpg (dari penyimpanan perangkat)

**Expected:** Foto hanya bisa diambil dari kamera langsung; tidak ada opsi memilih file dari galeri/perangkat.

**Actual:** Tombol Replace membuka pemilih file (input image/* tanpa capture). File front_baru.jpg diterima dan menggantikan foto kamera Angle 1 tanpa pesan apa pun.

**Lampiran:** Foto_Replace_dari_file.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** Take Photo sudah memakai kamera langsung dan watermark (lihat Kamera_langsung.png).

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2611-0020, klik "See more..." di kolom Detail.
4. Pada pop-up Field Task Report Details, klik "Lengkapi / Edit Laporan" (tombol muncul saat detail sedang dimuat).
5. Form "Input My Task – Step 1 of 2" terbuka.
6. Klik Pin Lokasi (izin lokasi diizinkan), isi Piece Count 12 dan Actual Weight 245.5, lalu klik "Proceed to Documentation".
7. Halaman "Step 2 of 2" terbuka.
8. Ambil foto Angle 1 dengan Take Photo, lalu klik "Replace" pada Angle 1 dan pilih file front_baru.jpg dari komputer.

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-007.2).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 22
**Judul:** [BUG] BUG-FN-010 [Input My Task – Step 2] Format dokumen tidak divalidasi: DOCX dan SVG diterima
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-010

**Related:** UC-A3-004 / TC19

**Modul:** Input My Task — Step 2 (Mandatory Documents)

**Requirement:** FR-A3-007.5; TR-A3-005 (MIME: application/pdf, image/jpeg, image/png, image/webp)

**Severity:** Major (S3)

**Priority:** Medium

**Data Uji:** dokumen.docx, logo.svg

**Expected:** Berkas di luar PDF/JPEG/PNG/WEBP ditolak dengan pesan error format tidak didukung.

**Actual:** Kedua berkas diterima dan tampil di slot (dokumen.docx 0.0 KB, logo.svg 0.1 KB) tanpa pesan error.

**Lampiran:** TC19_docx_diterima.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** –

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2611-0020, klik "See more..." di kolom Detail.
4. Pada pop-up Field Task Report Details, klik "Lengkapi / Edit Laporan" (tombol muncul saat detail sedang dimuat).
5. Form "Input My Task – Step 1 of 2" terbuka.
6. Klik Pin Lokasi (izin lokasi diizinkan), isi Piece Count 12 dan Actual Weight 245.5, lalu klik "Proceed to Documentation".
7. Halaman "Step 2 of 2" terbuka.
8. Unggah dokumen.docx pada Supporting Document dan logo.svg pada Primary Document.

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-007.5).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 23
**Judul:** [BUG] BUG-FN-011 [Input My Task – Step 2] Unggahan yang gagal tetap tampil seolah berhasil
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-011

**Related:** UC-A3-004 / TC16 (temuan tambahan)

**Modul:** Input My Task — Step 2 (Mandatory Photos & Documents)

**Requirement:** FR-A3-007 (Error State: Unggahan berkas gagal)

**Severity:** Major (S3)

**Priority:** Medium

**Data Uji:** surat_jalan_DO.pdf, packing_list.pdf, 4 foto kamera

**Expected:** Jika unggahan gagal, sistem memberi tahu dan menyediakan opsi unggah ulang.

**Actual:** Semua request unggah gagal, tetapi foto dan dokumen tetap tampil dengan nama file dan ukuran (4/4 Completed), tanpa pesan gagal.

**Lampiran:** Upload_gagal_tidak_diberitahu.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** Kegagalan disimulasikan dengan memblokir request unggah agar tidak ada file tersimpan.

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2611-0020, klik "See more..." di kolom Detail.
4. Pada pop-up Field Task Report Details, klik "Lengkapi / Edit Laporan" (tombol muncul saat detail sedang dimuat).
5. Form "Input My Task – Step 1 of 2" terbuka.
6. Klik Pin Lokasi (izin lokasi diizinkan), isi Piece Count 12 dan Actual Weight 245.5, lalu klik "Proceed to Documentation".
7. Halaman "Step 2 of 2" terbuka.
8. Ambil 4 foto dan unggah 2 dokumen saat request POST /api/feature/field-agent/upload gagal (pada pengujian ini request sengaja diblokir).

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-007 (Error State: Unggahan berkas gagal)).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 24
**Judul:** [BUG] BUG-FN-012 [Input My Task – Issue] Done tanpa memilih Yes/No tetap dikirim seperti "No"
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** High Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-012

**Related:** UC-A3-005 / TC24

**Modul:** Input My Task — Step 2 (Are there any field issues / problems?)

**Requirement:** TR-A3-006 (status kendala wajib dipilih); FR-A3-008.3

**Severity:** Major (S3)

**Priority:** High

**Data Uji:** Problem/Issue: tidak dipilih

**Expected:** Pengiriman ditahan dengan pesan bahwa pilihan Yes/No wajib diisi.

**Actual:** Request POST /api/feature/A3-handover langsung dikirim dengan isi yang sama seperti memilih "No" (pada pengujian ini request diblokir sehingga muncul pop-up error).

**Lampiran:** TC24_tanpa_yes_no.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** –

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2611-0020, klik "See more..." di kolom Detail.
4. Pada pop-up Field Task Report Details, klik "Lengkapi / Edit Laporan" (tombol muncul saat detail sedang dimuat).
5. Form "Input My Task – Step 1 of 2" terbuka.
6. Klik Pin Lokasi (izin lokasi diizinkan), isi Piece Count 12 dan Actual Weight 245.5, lalu klik "Proceed to Documentation".
7. Halaman "Step 2 of 2" terbuka.
8. Ambil 4 foto dengan Take Photo → tombol kamera → "Use This Photo", lalu unggah surat_jalan_DO.pdf (Primary) dan packing_list.pdf (Supporting).
9. Jangan pilih No/Yes, lalu klik "Done (Complete Task)".

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (TR-A3-006 (status kendala wajib dipilih)).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 25
**Judul:** [BUG] BUG-FN-013 [Input My Task – Issue] Batas catatan kendala 50 kata, bukan 100 kata
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-013

**Related:** UC-A3-005 / TC25

**Modul:** Input My Task — Step 2 (Issue Notes)

**Requirement:** FR-A3-008.8 – FR-A3-008.10; TR-A3-006

**Severity:** Minor (S4)

**Priority:** Medium

**Data Uji:** Teks 105 kata

**Expected:** Input berhenti di 100 kata dan penghitung menampilkan "100 / 100 kata".

**Actual:** Placeholder "max 50 words"; teks berhenti di 50 kata dan penghitung "50 / 50 kata".

**Lampiran:** TC25_batas_50_kata.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** –

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2611-0020, klik "See more..." di kolom Detail.
4. Pada pop-up Field Task Report Details, klik "Lengkapi / Edit Laporan" (tombol muncul saat detail sedang dimuat).
5. Form "Input My Task – Step 1 of 2" terbuka.
6. Klik Pin Lokasi (izin lokasi diizinkan), isi Piece Count 12 dan Actual Weight 245.5, lalu klik "Proceed to Documentation".
7. Halaman "Step 2 of 2" terbuka.
8. Ambil 4 foto dengan Take Photo → tombol kamera → "Use This Photo", lalu unggah surat_jalan_DO.pdf (Primary) dan packing_list.pdf (Supporting).
9. Pilih "Yes", lalu ketik/tempel teks 105 kata (kata1 … kata105) di kolom catatan.

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-008.8 – FR-A3-008.10).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 26
**Judul:** [BUG] BUG-FN-014 [Input My Task – Kamera] Alamat pada watermark memakai Origin tugas, bukan lokasi GPS
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Low Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-014

**Related:** UC-A3-004 / TC16 (temuan tambahan)

**Modul:** Input My Task — Step 2 (Take Photo)

**Requirement:** FR-A3-007.3; TR-A3-005 (watermark Alamat, Lat/Long, Timestamp)

**Severity:** Minor (S4)

**Priority:** Low

**Data Uji:** GPS: -6.104, 106.88 (Tanjung Priok); Origin tugas: Kota Yogyakarta

**Expected:** Watermark berisi alamat lokasi pengambilan foto (hasil GPS) bersama koordinat dan waktu.

**Actual:** Watermark berisi "LAT: -6.104000, LON: 106.880000" tetapi alamatnya "ORIGIN: Kota Yogyakarta (Jogja), D.I. Yogyakarta, Indonesia", berbeda dengan lokasi GPS (Tanjung Priok).

**Lampiran:** Foto_watermark.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** –

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2611-0020, klik "See more..." di kolom Detail.
4. Pada pop-up Field Task Report Details, klik "Lengkapi / Edit Laporan" (tombol muncul saat detail sedang dimuat).
5. Form "Input My Task – Step 1 of 2" terbuka.
6. Klik Pin Lokasi (izin lokasi diizinkan), isi Piece Count 12 dan Actual Weight 245.5, lalu klik "Proceed to Documentation".
7. Halaman "Step 2 of 2" terbuka.
8. Klik Take Photo pada Angle 1, ambil foto, lalu lihat teks watermark.

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-007.3).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 27
**Judul:** [BUG] BUG-FN-015 [Navigasi] Bahasa ID tidak menerjemahkan tab dan tombol di My Task
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Low Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-015

**Related:** UC-A3-006 / TC28

**Modul:** Top bar — sakelar bahasa EN/ID, My Task

**Requirement:** FR-A3-001.7

**Severity:** Minor (S4)

**Priority:** Low

**Data Uji:** Bahasa: EN → ID

**Expected:** Semua label antarmuka berganti ke Bahasa Indonesia.

**Actual:** Menu, judul, dan kolom berganti, tetapi tab "All Tasks", "Assignments", "Has Issue", tombol "Print / Export Report", dan kolom "Sales" tetap berbahasa Inggris.

**Lampiran:** TC28_bahasa_ID_mytask.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** –

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik tombol "ID" di bilah atas.
3. Buka menu My Tasks.

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-001.7).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 28
**Judul:** [BUG] BUG-FN-016 [Dashboard] Kartu KPI tanpa Assigned/In Progress dan Recent Jobs tanpa kolom Sales Executive
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-016

**Related:** UC-A3-007 / TC31, TC33

**Modul:** Field Agent Dashboard

**Requirement:** FR-A3-002.1, FR-A3-003.3, FR-A3-004.2

**Severity:** Minor (S4)

**Priority:** Medium

**Data Uji:** Akun: maria@andima.co.id

**Expected:** Kartu: Total Task, Assigned, In Progress, Completed, Has Issue. Recent Jobs: Job Number, Sales Executive, Customer, Origin, Destination, Status.

**Actual:** Kartu hanya Total Task (27), Task Completed (19), Task Has Issue (8). Donut berisi Pending, Completed, Has Issue. Recent Jobs berisi Job Number, Customer, Origin, Destination, Status (tanpa Sales Executive).

**Lampiran:** TC31_TC33_dashboard.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** –

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Buka menu Field Agent Dashboard.
3. Perhatikan kartu KPI, Donut Chart, dan kolom tabel Recent Jobs.

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-002.1, FR-A3-003.3, FR-A3-004.2).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 29
**Judul:** [BUG] BUG-FN-017 [Dashboard] Saat refresh tampil angka 0 dan "No job data available yet." sebelum data muncul
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-017

**Related:** UC-A3-007 / TC35

**Modul:** Field Agent Dashboard

**Requirement:** FR-A3-001.9 – FR-A3-001.11

**Severity:** Minor (S4)

**Priority:** Medium

**Data Uji:** –

**Expected:** Selama data dimuat, tampil skeleton yang menyerupai kartu, grafik, dan tabel.

**Actual:** Kartu menampilkan 0, Donut "0 TOTAL TASKS", dan tabel "No job data available yet." sebelum angka asli muncul (My Task sudah memakai skeleton).

**Lampiran:** TC35_refresh_dashboard.png, Skeleton_MyTask.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** Angka 0 bisa membuat Field Agent mengira tidak punya tugas.

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Buka menu Field Agent Dashboard.
3. Tekan refresh browser dan amati 1–2 detik pertama.

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-001.9 – FR-A3-001.11).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 30
**Judul:** [BUG] BUG-FN-018 [Field Reports] Laporan Has Issue tidak tampil dan urutan kolom tidak sesuai FR
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-018

**Related:** UC-A3-008 / TC36, TC38

**Modul:** Field Reports

**Requirement:** FR-A3-009.1, FR-A3-009.2

**Severity:** Major (S3)

**Priority:** Medium

**Data Uji:** Akun: maria@andima.co.id (19 laporan Completed, 8 tugas Has Issue di My Task)

**Expected:** Field Reports berisi laporan Completed dan Has Issue, dengan kolom Sales Executive, Job Number, Customer, Origin, Destination, Status, Detail.

**Actual:** Semua 19 laporan berstatus Completed; 8 tugas Has Issue tidak muncul. Kolom: Job Number, Customer, Field Agent, Sales Executive, Origin, Destination, Status, Detail. Baris JOB-JKT-2401 kolom Field Agent "-".

**Lampiran:** TC36_field_reports.png, TC38_field_reports_hal2.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** Karena tidak ada laporan Has Issue, pop-up detail issue (FR-A3-009.5) tidak bisa diuji dari halaman ini.

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu Field Reports dan tunggu daftar laporan muncul.
3. Perhatikan kolom tabel dan status laporan di halaman 1 dan 2.

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-009.1, FR-A3-009.2).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 31
**Judul:** [BUG] BUG-FN-019 [Field Reports – Worksheet] Latitude dan Longitude tidak tampil
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-019

**Related:** UC-A3-008 / TC37

**Modul:** Field Reports — Field Task Report Details

**Requirement:** FR-A3-009.3; TR-A3-007 (worksheet read-only)

**Severity:** Minor (S4)

**Priority:** Medium

**Data Uji:** Laporan: JOB-2612-0001

**Expected:** Worksheet menampilkan koordinat GPS origin dan destinasi beserta timestamp.

**Actual:** Latitude dan Longitude tampil "-" (juga "Lat/Lon: -" di bagian Documentation), hanya ada alamat GPS.

**Lampiran:** TC37_worksheet.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** –

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu Field Reports dan tunggu daftar laporan muncul.
3. Klik "See more..." pada JOB-2612-0001 dan tunggu detail dimuat.

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-009.3).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 32
**Judul:** [BUG] BUG-FN-020 [Field Reports] Klik status Completed memunculkan pop-up
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Low Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-020

**Related:** UC-A3-008 / TC39

**Modul:** Field Reports — kolom Status

**Requirement:** FR-A3-009.4

**Severity:** Trivial (S5)

**Priority:** Low

**Data Uji:** Laporan: JOB-2612-0001 (Completed)

**Expected:** Status No / Complete dapat diklik tetapi tidak memunculkan pop-up apa pun.

**Actual:** Muncul pop-up "Problem Issue Details – No Issue Found".

**Lampiran:** TC39_popup_completed.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** –

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu Field Reports dan tunggu daftar laporan muncul.
3. Klik status "Completed" pada JOB-2612-0001.

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-009.4).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 33
**Judul:** [BUG] BUG-FN-021 [Field Reports] Tidak ada filter status, filter tanggal, dan ekspor
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Medium Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-021

**Related:** UC-A3-010 / TC48, TC49

**Modul:** Field Reports

**Requirement:** TR-A3-007 (filter status & rentang tanggal, ekspor CSV/PDF)

**Severity:** Minor (S4)

**Priority:** Medium

**Data Uji:** –

**Expected:** Tersedia filter status (Completed/Has Issue), filter rentang tanggal, dan ekspor CSV/PDF.

**Actual:** Hanya ada kotak pencarian. Tidak ada filter dan tombol ekspor; ekspor PDF hanya ada di My Task.

**Lampiran:** TC36_field_reports.png, TC49_ekspor_mytask.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** –

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu Field Reports dan tunggu daftar laporan muncul.
3. Cari kontrol filter status, filter tanggal, dan tombol ekspor.

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (TR-A3-007 (filter status & rentang tanggal, ekspor CSV/PDF)).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---
## Kartu 34
**Judul:** [BUG] BUG-FN-022 [My Task / Field Reports] Paginasi tetap tampil walau data ≤ 10 atau kosong
**Daftar:** To Do
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)
**Label:** Low Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-022

**Related:** UC-A3-009, UC-A3-010 / TC41, TC44, TC50

**Modul:** My Task, Field Reports

**Requirement:** FR-A3-005 Business Rules (paginasi disembunyikan bila ≤ 10 baris)

**Severity:** Trivial (S5)

**Priority:** Low

**Data Uji:** Kata kunci: zzzz-tidak-ada

**Expected:** Kontrol paginasi disembunyikan bila hasil ≤ 10 baris.

**Actual:** Kontrol "Per Page 10" dan tombol halaman "1" tetap tampil untuk 8 tugas maupun 0 hasil (sama di Field Reports).

**Lampiran:** TC44_tidak_ditemukan.png, TC50_laporan_tidak_ditemukan.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** –

**Langkah reproduksi:**

1. Buka https://andima-crm-git-week9-deviden.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul.
3. Perhatikan bagian bawah tabel (8 tugas).
4. Cari "zzzz-tidak-ada".

**Checklist — Acceptance Criteria:**
- [ ] Perilaku web sesuai Expected (FR-A3-005 Business Rules (paginasi disembunyikan bila ≤ 10 baris)).

**Checklist — Definition of Done:**
- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.
