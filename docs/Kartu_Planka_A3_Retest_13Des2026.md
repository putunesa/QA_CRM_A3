# Kartu Planka — QA Squad CRM A3 (Retest 13 Des 2026)

Web uji ulang: https://andima-crm-bersatu-67.vercel.app (13 Desember 2026, akun maria@andima.co.id, tugas JOB-2612-0004). Hasil: 28 Passed, 20 Failed, 2 Skipped. Bug: 7 Fixed → dipindah ke Done; 15 masih Open → tetap di To Do dengan catatan retest; 2 bug baru (BUG-FN-023, 024) → To Do. Kartu automation Katalon tetap di Doing sampai Test Suite dijalankan ulang di Katalon Studio.

Cara pakai: perbarui kartu lama sesuai isi di bawah (judul sama dengan kartu sebelumnya), pindahkan daftar bila berubah, lalu centang checklist. Kartu bertanda [BARU] dibuat sebagai kartu baru.

# A. Dokumen QA (daftar Done)

---

## Kartu 1

**Judul:** [QA] Revisi Dokumen QA v1.6 sesuai web week9 (alur See more) A3\
**Daftar:** Done\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Update 13 Des 2026:** Diganti oleh kartu dokumen retest di bawah (v1.7 dan Bug Report Retest 13 Des 2026); kartu ini tetap di Done sebagai arsip.

---

## Kartu 2

**Judul:** [QA] Bug Report web week9 — 22 bug (BUG-FN-001 s.d. 022) A3\
**Daftar:** Done\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Update 13 Des 2026:** Diganti oleh kartu dokumen retest di bawah (v1.7 dan Bug Report Retest 13 Des 2026); kartu ini tetap di Done sebagai arsip.

---

## Kartu 3 [BARU]

**Judul:** [QA] Revisi Dokumen QA v1.7 — retest web hasil perbaikan (13 Des 2026) A3\
**Daftar:** Done\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** High Priority, QA

**Deskripsi:**

**Document:** QA_TC_TS_UC_A3_Revisi_v1.7.docx (+ PRATINJAU PDF)

**Category:** Dokumentasi QA

**Related:** UC-A3-001 s.d. UC-A3-010 / TC1–TC50

**Web:** https://andima-crm-bersatu-67.vercel.app

**Summary:** Seluruh 50 test case diuji ulang setelah developer memperbaiki web. Hasil: 28 Passed, 20 Failed, 2 Skipped (sebelumnya 25 Passed, 23 Failed, 2 Skipped).

**Yang diperbarui:**

1. Riwayat revisi versi 1.7.
2. Alur UC-A3-001: See more... langsung mengklaim tugas dan membuka form (pop-up detail & Lengkapi / Edit Laporan sudah tidak ada).
3. Data uji UC-A3-001 s.d. UC-A3-005 memakai JOB-2612-0004 (JOB-2612-0005 sudah Completed pada 12 Des 2026).
4. Pesan validasi baru (pop-up "Incomplete Form Details"), field baru Job Type & Commodity.
5. Bab 6 hasil TC1–TC50 dan Bab 7 temuan web terbaru; 10 gambar diganti screenshot 13 Des 2026.
6. Bukti pengujian (68 screenshot) di folder Bukti_Pengujian_13Des2026.

**Checklist — Acceptance Criteria:**

- [x] Seluruh test case diuji ulang di web terbaru.
- [x] Setiap TC Failed memiliki nomor bug.

**Checklist — Definition of Done:**

- [x] Dokumen v1.7 dan PDF pratinjau tersimpan.
- [ ] Dokumen dibagikan ke tim.

---

## Kartu 4 [BARU]

**Judul:** [QA] Bug Report Retest 13 Des 2026 — 24 bug (7 Fixed, 17 Open) A3\
**Daftar:** Done\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** High Priority, QA

**Deskripsi:**

**Document:** Bug_Report_A3_Retest_13Des2026.docx (+ PRATINJAU PDF)

**Category:** Bug Report

**Related:** UC-A3-001 s.d. UC-A3-010

**Web:** https://andima-crm-bersatu-67.vercel.app

**Summary:** Ke-22 bug lama diuji ulang; setiap bug kini punya baris "Hasil Retest (13/12/2026)" lengkap dengan screenshot. Ditambah 2 bug baru.

**Status tiap bug:**

1. BUG-FN-001 — Open (Masih terjadi)
2. BUG-FN-002 — Open (Masih terjadi)
3. BUG-FN-003 — Open (Masih terjadi)
4. BUG-FN-004 — Open (Berubah, belum sesuai)
5. BUG-FN-005 — Fixed (Sudah diperbaiki)
6. BUG-FN-006 — Fixed (Tidak terulang)
7. BUG-FN-007 — Open (Masih terjadi)
8. BUG-FN-008 — Open (Masih terjadi)
9. BUG-FN-009 — Fixed (Sudah diperbaiki)
10. BUG-FN-010 — Open (Sebagian diperbaiki)
11. BUG-FN-011 — Open (Masih terjadi)
12. BUG-FN-012 — Open (Masih terjadi)
13. BUG-FN-013 — Open (Berubah, belum sesuai)
14. BUG-FN-014 — Fixed (Sudah diperbaiki (lihat BUG-FN-023))
15. BUG-FN-015 — Open (Masih terjadi)
16. BUG-FN-016 — Open (Masih terjadi)
17. BUG-FN-017 — Fixed (Sudah diperbaiki)
18. BUG-FN-018 — Open (Masih terjadi)
19. BUG-FN-019 — Fixed (Sudah diperbaiki)
20. BUG-FN-020 — Fixed (Sudah diperbaiki)
21. BUG-FN-021 — Open (Sebagian diperbaiki)
22. BUG-FN-022 — Open (Masih terjadi)
23. BUG-FN-023 — Open (baru)
24. BUG-FN-024 — Open (baru)

**Checklist — Acceptance Criteria:**

- [x] Setiap bug punya hasil retest dan bukti screenshot.

**Checklist — Definition of Done:**

- [x] Bug report retest dan PDF pratinjau tersimpan.
- [ ] Bug report dibagikan ke tim developer.

# B. Automation Katalon per Use Case (daftar Doing)

---

## Kartu 5

**Judul:** [QA] Automation Katalon UC-A3-001 — Memulai Tugas dan Memilih Data Referensi Pekerjaan A3\
**Daftar:** Doing\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-001 (TC1, TC2, TC3, TC4, TC5)

**Requirement:** FR-A3-005 (FR-A3-005.2, FR-A3-005.7 s.d. FR-A3-005.9), TR-A3-002, TR-A3-003

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-001 Memulai Tugas dan Data Referensi · Test Suite TS_UC_A3_001

**Summary:** 5 test case UC-A3-001 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil retest 13 Des 2026, dokumen v1.7):**

1. TC1 Memilih opsi dropdown referensi — Expected: Kelima data terisi otomatis dan terkunci → Failed (BUG-FN-001, BUG-FN-002)
2. TC2 Opsi dropdown belum dipilih — Expected: Tetap di Step 1, dropdown ditandai wajib → Passed
3. TC3 Mengganti opsi pekerjaan — Expected: Kelima data berganti sesuai opsi baru → Failed (BUG-FN-002)
4. TC4 Mengetik pada atribut terkunci — Expected: Origin tidak bisa diketik, nilai tetap → Failed (BUG-FN-001)
5. TC5 Memeriksa daftar opsi dropdown — Expected: Semua opsi milik 1 Sales Executive yang sama → Failed (BUG-FN-003)

**Update 13 Des 2026:** Script diperbarui: tugas uji JOB-2612-0004; langkah Lengkapi / Edit Laporan diganti menunggu "Step 1 of 2"; dropdown <select> diganti combobox (button_input-customer, dyn_option_Company, button_Clear_Company, dyn_field_ById, input_Search_Origin, dyn_option_Custom). Test Suite TS_UC_A3_001 perlu dijalankan ulang dari Katalon Studio (Run, Chrome) lalu Report diekspor; kartu tetap di Doing sampai itu dilakukan.

**Checklist — Acceptance Criteria:**

- [x] TC1 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-001, BUG-FN-002)
- [x] TC2 dijalankan ulang (13 Des 2026) — Passed
- [x] TC3 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-002)
- [x] TC4 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-001)
- [x] TC5 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-003)

**Checklist — Definition of Done:**

- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_001 dijalankan dan Report diekspor.
- [x] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---

## Kartu 6

**Judul:** [QA] Automation Katalon UC-A3-002 — Perekaman Koordinat GPS Otomatis A3\
**Daftar:** Doing\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-002 (TC6, TC7, TC8, TC9, TC10)

**Requirement:** FR-A3-006 (FR-A3-006.3 s.d. FR-A3-006.6), TR-A3-004

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-002 Perekaman Koordinat GPS Otomatis · Test Suite TS_UC_A3_002

**Summary:** 5 test case UC-A3-002 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil retest 13 Des 2026, dokumen v1.7):**

1. TC6 GPS diizinkan — Expected: Koordinat & timestamp tampil otomatis, tidak bisa diubah → Failed (BUG-FN-007, BUG-FN-023)
2. TC7 Izin lokasi ditolak — Expected: Peringatan kendala GPS + tombol Coba Lagi → Passed
3. TC8 Izin ditolak lalu Coba Lagi — Expected: Koordinat terisi, Actual Cargo tetap → Passed
4. TC9 Ambil ulang GPS — Expected: Koordinat diperbarui, Actual Cargo tetap → Passed (– (temuan: BUG-FN-023))
5. TC10 Izin ditolak lalu lanjut ke Dokumentasi — Expected: Tombol ke Dokumentasi terkunci / tidak lanjut → Failed (BUG-FN-008)

**Update 13 Des 2026:** Script diperbarui: tugas uji JOB-2612-0004 (JOB-2612-0005 sudah Completed sehingga See more... tidak ditemukan — penyebab UC-3/UC-2 gagal dijalankan), pemblokir request hanya mengizinkan CLAIM untuk jobNumber, Commodity diisi sebelum Proceed. Test Suite TS_UC_A3_002 perlu dijalankan ulang dari Katalon Studio (Run, Chrome) lalu Report diekspor; kartu tetap di Doing sampai itu dilakukan.

**Checklist — Acceptance Criteria:**

- [x] TC6 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-007, BUG-FN-023)
- [x] TC7 dijalankan ulang (13 Des 2026) — Passed
- [x] TC8 dijalankan ulang (13 Des 2026) — Passed
- [x] TC9 dijalankan ulang (13 Des 2026) — Passed (– (temuan: BUG-FN-023))
- [x] TC10 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-008)

**Checklist — Definition of Done:**

- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_002 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---

## Kartu 7

**Judul:** [QA] Automation Katalon UC-A3-003 — Pengisian Actual Cargo A3\
**Daftar:** Doing\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-003 (TC11, TC12, TC13, TC14, TC15)

**Requirement:** FR-A3-006 (FR-A3-006.2, FR-A3-006.5, FR-A3-006.6), TR-A3-004

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-003 Pengisian Actual Cargo · Test Suite TS_UC_A3_003

**Summary:** 5 test case UC-A3-003 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil retest 13 Des 2026, dokumen v1.7):**

1. TC11 Actual Cargo valid — Expected: Lanjut ke Dokumentasi → Passed
2. TC12 Piece Count kosong — Expected: Pesan "Piece Count is required." → Passed
3. TC13 Piece Count bukan angka — Expected: Pesan "Piece Count must be a positive number." → Passed
4. TC14 Actual Weight kosong — Expected: Pesan "Actual Weight is required." → Passed
5. TC15 Actual Weight nol — Expected: Pesan "Actual Weight must be a positive decimal number." → Passed

**Update 13 Des 2026:** Script diperbarui: tugas uji JOB-2612-0004 (sebelumnya JOB-2612-0005 yang sudah Completed sehingga TC11–TC15 tidak bisa dijalankan), langkah Lengkapi dihapus, Commodity diisi, expectedMessage TC12 menjadi "Piece Count is still empty.". Test Suite TS_UC_A3_003 perlu dijalankan ulang dari Katalon Studio (Run, Chrome) lalu Report diekspor; kartu tetap di Doing sampai itu dilakukan.

**Checklist — Acceptance Criteria:**

- [x] TC11 dijalankan ulang (13 Des 2026) — Passed
- [x] TC12 dijalankan ulang (13 Des 2026) — Passed
- [x] TC13 dijalankan ulang (13 Des 2026) — Passed
- [x] TC14 dijalankan ulang (13 Des 2026) — Passed
- [x] TC15 dijalankan ulang (13 Des 2026) — Passed

**Checklist — Definition of Done:**

- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_003 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---

## Kartu 8

**Judul:** [QA] Automation Katalon UC-A3-004 — Pengambilan Foto Wajib dan Unggah Dokumen A3\
**Daftar:** Doing\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-004 (TC16, TC17, TC18, TC19, TC20)

**Requirement:** FR-A3-007 (FR-A3-007.1 s.d. FR-A3-007.6), TR-A3-005

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-004 Pengambilan Foto dan Unggah Dokumen · Test Suite TS_UC_A3_004

**Summary:** 5 test case UC-A3-004 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil retest 13 Des 2026, dokumen v1.7):**

1. TC16 Foto dan dokumen lengkap — Expected: [4/4 Completed], dokumen tampil, Done aktif → Passed (– (temuan: BUG-FN-011))
2. TC17 Slot foto Angle 4 kosong — Expected: Done terkunci / pesan foto Angle 4 wajib → Passed
3. TC18 Dokumen Utama kosong — Expected: Pesan "Primary Document is required." → Passed
4. TC19 Dokumen Pendukung format DOCX — Expected: Berkas ditolak, pesan format tidak didukung → Failed (BUG-FN-010)
5. TC20 Mengganti Dokumen Utama — Expected: Berkas baru tampil, berkas lama hilang → Passed

**Update 13 Des 2026:** Script diperbarui: tugas uji JOB-2612-0004, kamera tanpa tombol Use This Photo (dibuat opsional), button_Shutter = aria-label Take Photo, expectedMessage TC17/TC18 mengikuti pesan baru. Test Suite TS_UC_A3_004 perlu dijalankan ulang dari Katalon Studio (Run, Chrome) lalu Report diekspor; kartu tetap di Doing sampai itu dilakukan.

**Checklist — Acceptance Criteria:**

- [x] TC16 dijalankan ulang (13 Des 2026) — Passed (– (temuan: BUG-FN-011))
- [x] TC17 dijalankan ulang (13 Des 2026) — Passed
- [x] TC18 dijalankan ulang (13 Des 2026) — Passed
- [x] TC19 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-010)
- [x] TC20 dijalankan ulang (13 Des 2026) — Passed

**Checklist — Definition of Done:**

- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_004 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---

## Kartu 9

**Judul:** [QA] Automation Katalon UC-A3-005 — Finalisasi Tugas dan Pencatatan Kendala A3\
**Daftar:** Doing\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-005 (TC21, TC22, TC23, TC24, TC25)

**Requirement:** FR-A3-008 (FR-A3-008.1 s.d. FR-A3-008.10), TR-A3-006

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-005 Finalisasi Tugas dan Pencatatan Kendala · Test Suite TS_UC_A3_005

**Summary:** 5 test case UC-A3-005 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil retest 13 Des 2026, dokumen v1.7):**

1. TC21 Pilih No lalu Done — Expected: Task Completed, All Tasks +1 → Skipped
2. TC22 Pilih Yes dan isi catatan — Expected: Task Has Issue, tab Has Issue +1 → Skipped
3. TC23 Pilih Yes tanpa catatan — Expected: Pengiriman ditahan, catatan wajib diisi → Passed
4. TC24 Tidak memilih Yes No — Expected: Pengiriman ditahan, wajib pilih Yes/No → Failed (BUG-FN-012)
5. TC25 Catatan 105 kata — Expected: Input berhenti di 100 kata, penghitung 100 / 100 → Failed (BUG-FN-013)

**Update 13 Des 2026:** Script diperbarui: tugas uji JOB-2612-0004, opsi Yes/No kini div (dyn_issue_option), TC24 mengecek opsi No tidak terpilih otomatis, expectedMessage TC23 mengikuti pesan baru. Test Suite TS_UC_A3_005 perlu dijalankan ulang dari Katalon Studio (Run, Chrome) lalu Report diekspor; kartu tetap di Doing sampai itu dilakukan.

**Checklist — Acceptance Criteria:**

- [x] TC21 dijalankan ulang (13 Des 2026) — Skipped
- [x] TC22 dijalankan ulang (13 Des 2026) — Skipped
- [x] TC23 dijalankan ulang (13 Des 2026) — Passed
- [x] TC24 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-012)
- [x] TC25 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-013)

**Checklist — Definition of Done:**

- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_005 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---

## Kartu 10

**Judul:** [QA] Automation Katalon UC-A3-006 — Navigasi Menu dan Pengalih Bahasa EN/ID A3\
**Daftar:** Doing\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-006 (TC26, TC27, TC28, TC29, TC30)

**Requirement:** FR-A3-001 (FR-A3-001.1 s.d. FR-A3-001.8), TR-A3-001

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-006 Navigasi Menu dan Pengalih Bahasa · Test Suite TS_UC_A3_006

**Summary:** 5 test case UC-A3-006 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil retest 13 Des 2026, dokumen v1.7):**

1. TC26 Struktur menu Field Agent — Expected: Tepat 3 menu berurutan, tanpa Need Backup → Passed
2. TC27 Berpindah menu — Expected: Rute berganti tanpa reload, sorotan berpindah → Passed
3. TC28 Mengganti bahasa ke ID — Expected: Seluruh label berbahasa Indonesia, data tidak berubah → Failed (BUG-FN-015)
4. TC29 Bahasa tetap setelah pindah halaman — Expected: Bahasa ID tetap dipakai → Passed
5. TC30 Akses tanpa sesi — Expected: Diarahkan ke halaman login → Passed

**Update 13 Des 2026:** Script tidak berubah; hasil diverifikasi ulang di web terbaru. Test Suite TS_UC_A3_006 perlu dijalankan ulang dari Katalon Studio (Run, Chrome) lalu Report diekspor; kartu tetap di Doing sampai itu dilakukan.

**Checklist — Acceptance Criteria:**

- [x] TC26 dijalankan ulang (13 Des 2026) — Passed
- [x] TC27 dijalankan ulang (13 Des 2026) — Passed
- [x] TC28 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-015)
- [x] TC29 dijalankan ulang (13 Des 2026) — Passed
- [x] TC30 dijalankan ulang (13 Des 2026) — Passed

**Checklist — Definition of Done:**

- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_006 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---

## Kartu 11

**Judul:** [QA] Automation Katalon UC-A3-007 — Field Agent Dashboard A3\
**Daftar:** Doing\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-007 (TC31, TC32, TC33, TC34, TC35)

**Requirement:** FR-A3-002, FR-A3-003, FR-A3-004, FR-A3-001.9 s.d. FR-A3-001.11, TR-A3-001

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-007 Field Agent Dashboard · Test Suite TS_UC_A3_007

**Summary:** 5 test case UC-A3-007 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil retest 13 Des 2026, dokumen v1.7):**

1. TC31 Kartu KPI dashboard — Expected: Lima kartu status tampil → Failed (BUG-FN-016)
2. TC32 Donut Chart konsisten — Expected: Segmen dan persentase sama dengan kartu → Passed
3. TC33 Recent Jobs — Expected: Enam kolom sesuai urutan FR → Failed (BUG-FN-016)
4. TC34 Tautan navigasi cepat — Expected: Pindah ke halaman terkait → Passed
5. TC35 Skeleton loading saat refresh — Expected: Skeleton tampil lalu diganti data → Passed

**Update 13 Des 2026:** Script tidak berubah; hasil diverifikasi ulang di web terbaru. Test Suite TS_UC_A3_007 perlu dijalankan ulang dari Katalon Studio (Run, Chrome) lalu Report diekspor; kartu tetap di Doing sampai itu dilakukan.

**Checklist — Acceptance Criteria:**

- [x] TC31 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-016)
- [x] TC32 dijalankan ulang (13 Des 2026) — Passed
- [x] TC33 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-016)
- [x] TC34 dijalankan ulang (13 Des 2026) — Passed
- [x] TC35 dijalankan ulang (13 Des 2026) — Passed

**Checklist — Definition of Done:**

- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_007 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---

## Kartu 12

**Judul:** [QA] Automation Katalon UC-A3-008 — Field Reports dan Worksheet Read-Only A3\
**Daftar:** Doing\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-008 (TC36, TC37, TC38, TC39, TC40)

**Requirement:** FR-A3-009 (FR-A3-009.1 s.d. FR-A3-009.6), TR-A3-007

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-008 Field Reports Read-Only · Test Suite TS_UC_A3_008

**Summary:** 5 test case UC-A3-008 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil retest 13 Des 2026, dokumen v1.7):**

1. TC36 Daftar Field Reports — Expected: Kolom sesuai urutan FR, Sales Executive terisi → Failed (BUG-FN-018)
2. TC37 See More worksheet read-only — Expected: Worksheet lengkap dan tidak bisa diubah → Passed
3. TC38 Klik status Yes Issue — Expected: Pop-up detail issue tampil → Failed (BUG-FN-018)
4. TC39 Klik status No Complete — Expected: Tidak ada pop-up → Passed
5. TC40 Mengubah laporan selesai — Expected: Tidak ada kontrol ubah/hapus → Passed

**Update 13 Des 2026:** Script tidak berubah; hasil diverifikasi ulang di web terbaru. Test Suite TS_UC_A3_008 perlu dijalankan ulang dari Katalon Studio (Run, Chrome) lalu Report diekspor; kartu tetap di Doing sampai itu dilakukan.

**Checklist — Acceptance Criteria:**

- [x] TC36 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-018)
- [x] TC37 dijalankan ulang (13 Des 2026) — Passed
- [x] TC38 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-018)
- [x] TC39 dijalankan ulang (13 Des 2026) — Passed
- [x] TC40 dijalankan ulang (13 Des 2026) — Passed

**Checklist — Definition of Done:**

- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_008 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---

## Kartu 13

**Judul:** [QA] Automation Katalon UC-A3-009 — Daftar My Task: Pencarian, Filter Tab Status, dan Paginasi A3\
**Daftar:** Doing\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-009 (TC41, TC42, TC43, TC44, TC45)

**Requirement:** FR-A3-005 (FR-A3-005.1 s.d. FR-A3-005.6), TR-A3-002

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-009 Daftar My Task Pencarian Filter Paginasi · Test Suite TS_UC_A3_009

**Summary:** 5 test case UC-A3-009 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil retest 13 Des 2026, dokumen v1.7):**

1. TC41 Daftar My Task — Expected: Kolom sesuai FR, maks. 10 baris, paginasi sesuai jumlah data → Failed (BUG-FN-004, BUG-FN-022)
2. TC42 Mencari Job Number — Expected: Hanya baris yang cocok yang tampil → Passed
3. TC43 Menyaring dengan tab status — Expected: Empat tab tersedia, baris sesuai status → Failed (BUG-FN-004)
4. TC44 Kata kunci tidak ditemukan — Expected: Pesan data tidak ditemukan, paginasi disembunyikan → Failed (BUG-FN-022)
5. TC45 Mengosongkan pencarian — Expected: Daftar kembali seperti semula → Passed

**Update 13 Des 2026:** Script tidak berubah; hasil diverifikasi ulang di web terbaru. Test Suite TS_UC_A3_009 perlu dijalankan ulang dari Katalon Studio (Run, Chrome) lalu Report diekspor; kartu tetap di Doing sampai itu dilakukan.

**Checklist — Acceptance Criteria:**

- [x] TC41 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-004, BUG-FN-022)
- [x] TC42 dijalankan ulang (13 Des 2026) — Passed
- [x] TC43 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-004)
- [x] TC44 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-022)
- [x] TC45 dijalankan ulang (13 Des 2026) — Passed

**Checklist — Definition of Done:**

- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_009 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

---

## Kartu 14

**Judul:** [QA] Automation Katalon UC-A3-010 — Pencarian, Filter, dan Ekspor Field Reports A3\
**Daftar:** Doing\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** Medium Priority, QA

**Deskripsi:**

**Category:** Automation Testing (Katalon)

**Related:** UC-A3-010 (TC46, TC47, TC48, TC49, TC50)

**Requirement:** TR-A3-007, FR-A3-009.1

**Katalon:** Project QA_CRM_A3 → Test Cases/UC-A3-010 Pencarian Filter Ekspor Field Reports · Test Suite TS_UC_A3_010

**Summary:** 5 test case UC-A3-010 dibuat di Katalon untuk web week9: langkah seperti hasil Record Web, data uji di tab Variables (tanpa Excel), object dinamis (dyn_), verifikasi sesuai Expected, dan screenshot tiap TC di folder Screenshots.

**Test case (hasil retest 13 Des 2026, dokumen v1.7):**

1. TC46 Paginasi Field Reports — Expected: 10 baris per halaman → Passed
2. TC47 Mencari laporan — Expected: Hanya laporan yang cocok yang tampil → Passed
3. TC48 Filter status dan rentang tanggal — Expected: Kontrol filter tersedia dan menyaring laporan → Failed (BUG-FN-021)
4. TC49 Ekspor laporan — Expected: Tombol ekspor tersedia dan berfungsi → Failed (BUG-FN-021)
5. TC50 Pencarian tanpa hasil — Expected: Empty state; ekspor dan paginasi disembunyikan → Failed (BUG-FN-022)

**Update 13 Des 2026:** Script tidak berubah; hasil diverifikasi ulang di web terbaru. Test Suite TS_UC_A3_010 perlu dijalankan ulang dari Katalon Studio (Run, Chrome) lalu Report diekspor; kartu tetap di Doing sampai itu dilakukan.

**Checklist — Acceptance Criteria:**

- [x] TC46 dijalankan ulang (13 Des 2026) — Passed
- [x] TC47 dijalankan ulang (13 Des 2026) — Passed
- [x] TC48 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-021)
- [x] TC49 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-021)
- [x] TC50 dijalankan ulang (13 Des 2026) — Failed (BUG-FN-022)

**Checklist — Definition of Done:**

- [x] Script 5 test case tersedia di Katalon.
- [ ] Test Suite TS_UC_A3_010 dijalankan dan Report diekspor.
- [ ] Screenshot tiap TC tersimpan.
- [x] TC Failed sudah tercatat di Bug Report.

# C. Bug — hasil retest 13 Des 2026

Bug yang sudah diperbaiki (daftar Done): BUG-FN-005, BUG-FN-006, BUG-FN-009, BUG-FN-014, BUG-FN-017, BUG-FN-019, BUG-FN-020. Bug yang masih Open tetap di To Do.

---

## Kartu 15

**Judul:** [BUG] BUG-FN-001 [Input My Task] Origin dan Destination tidak terkunci, masih bisa diketik bebas\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** High Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-001

**Related:** UC-A3-001 / TC1, TC4

**Modul:** My Task — Input My Task Step 1

**Requirement:** FR-A3-005.9; TR-A3-003 (Auto-Population & State Binding, Aturan Integrasi)

**Severity:** Major (S3)

**Priority:** High

**Data Uji:** Tugas: JOB-2612-0004 (PT CEVA AIR OCEAN INDONESIA); Teks diketik: " Ketik Manual"

**Expected:** Origin dan Destination terisi otomatis dari opsi dropdown dan terkunci (read-only), sehingga tidak bisa diketik.

**Actual:** Origin dan Destination tidak memiliki atribut read-only. Teks yang diketik masuk ke Origin, nilainya menjadi "Kota Yog Ketik Manualyakarta (Jogja), D.I. Yogyakarta, Indonesia". Hanya Sales Executive yang terkunci.

**Lampiran:** TC4_origin_diketik.png, TC1_form_terisi.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** Ditemukan di TC1 (cek atribut read-only) dan TC4 (mengetik pada Origin).

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Masih terjadi. Origin/Destination tidak lagi berupa input teks, tetapi combobox yang masih bisa diganti dan menerima teks bebas lewat opsi Use "…" (TC1, TC4). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2612-0004, klik "See more..." di kolom Detail.
4. Form "Input My Task – Step 1 of 2" terbuka.
5. Klik kolom Origin, lalu ketik " Ketik Manual".

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (FR-A3-005.9).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 16

**Judul:** [BUG] BUG-FN-002 [Input My Task] Company bisa diganti, tetapi hanya Sales Executive yang ikut berubah sehingga data tidak cocok\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** High Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-002

**Related:** UC-A3-001 / TC1, TC3

**Modul:** My Task — Input My Task Step 1

**Requirement:** FR-A3-005.9; TR-A3-003 (Aturan Integrasi: nilai harus cocok dengan referensi pekerjaan yang valid)

**Severity:** Major (S3)

**Priority:** High

**Data Uji:** Tugas: JOB-2612-0004; Company awal: PT Andalas Mitra Kargoh → PT Borneo Sentosa Cargo

**Expected:** Data referensi terkunci sesuai tugas. Jika opsi pekerjaan diganti, kelima data (Job Number, Customer, Sales Executive, Origin, Destination) ikut berganti sesuai opsi baru.

**Actual:** Company bisa diganti. Sales Executive berubah menjadi "Satya Nugraha", tetapi Job Number tetap #JOB-2612-0004 dan Origin/Destination tetap Kota Yogyakarta → Kuala Lumpur. Data pada form jadi tidak cocok satu sama lain.

**Lampiran:** TC3_ganti_company.png (folder Bukti_Pengujian_02Des2026)

**Catatan:** Risiko data mismatch jika laporan disimpan.

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Masih terjadi. Company masih bisa diganti; hanya Sales Executive yang ikut berubah (PT Borneo Sentosa Cargo → Satya Nugraha), Job Number/Origin/Destination tetap (TC3). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2612-0004, klik "See more..." di kolom Detail.
4. Form "Input My Task – Step 1 of 2" terbuka.
5. Pada dropdown Company, ganti "PT Andalas Mitra Kargoh" menjadi "PT Borneo Sentosa Cargo".

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (FR-A3-005.9).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 17

**Judul:** [BUG] BUG-FN-003 [Input My Task] Dropdown memuat semua company dengan Sales Executive berbeda, bukan hanya milik pasangan Field Agent\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Masih terjadi. Combobox Company masih berisi 32 company dengan 4 Sales Executive berbeda dan beberapa tanpa sales (TC5). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2612-0004, klik "See more..." di kolom Detail.
4. Form "Input My Task – Step 1 of 2" terbuka.
5. Buka dropdown Company dan pilih beberapa opsi bergantian: PT Andalas Mitra Kargoh, CV Multi Jasa Gacor, PT Borneo Sentosa Cargo, PT AYUTRANS UTAMA.
6. Perhatikan nilai Sales Executive (HQ).

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (FR-A3-005 Business Rules).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 18

**Judul:** [BUG] BUG-FN-004 [My Task] Tidak ada tombol Do My Task; tugas dibuka lewat See more... lalu Lengkapi / Edit Laporan\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Berubah, belum sesuai. Masih tanpa tombol Do My Task. Klik See more... kini langsung mengklaim tugas (PATCH /api/feature/A3-tasks action CLAIM) dan membuka form; tab masih 3 (TC41, TC43). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul.
3. Perhatikan kolom tabel, tab status, dan tombol pada setiap baris.

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (FR-A3-005.3, FR-A3-005.5, FR-A3-005.7).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 19

**Judul:** [BUG] BUG-FN-007 [Input My Task – GPS] Koordinat tidak terekam otomatis; masih memakai tombol Pin Lokasi dan waktu dari browser\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Masih terjadi. GPS masih menunggu klik Pin Lokasi; waktu masih dari browser (serverTimestamp dikirim dari klien) (TC6). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2612-0004, klik "See more..." di kolom Detail.
4. Form "Input My Task – Step 1 of 2" terbuka.
5. Perhatikan bagian GPS sebelum dan sesudah tombol "Pin Lokasi" diklik.

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (FR-A3-006.3, FR-A3-006.4).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 20

**Judul:** [BUG] BUG-FN-008 [Input My Task – GPS] Bisa lanjut ke Dokumentasi tanpa koordinat GPS\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Masih terjadi. Tanpa koordinat GPS, Proceed to Documentation tetap membuka Step 2 (TC10). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2612-0004, klik "See more..." di kolom Detail.
4. Form "Input My Task – Step 1 of 2" terbuka.
5. Tolak izin lokasi di browser, klik Pin Lokasi (muncul pesan izin ditolak).
6. Isi Piece Count 12 dan Actual Weight 245.5, lalu klik "Proceed to Documentation".

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (FR-A3-006.5).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 21

**Judul:** [BUG] BUG-FN-010 [Input My Task – Step 2] Format dokumen tidak divalidasi: DOCX dan SVG diterima\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Sebagian diperbaiki. Input dokumen sudah memakai accept ".pdf,image/*", tetapi DOCX tetap diterima saat dipilih dan SVG tetap lolos sebagai gambar (TC19). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2612-0004, klik "See more..." di kolom Detail.
4. Form "Input My Task – Step 1 of 2" terbuka.
5. Klik Pin Lokasi (izin lokasi diizinkan), isi Piece Count 12 dan Actual Weight 245.5, lalu klik "Proceed to Documentation".
6. Halaman "Step 2 of 2" terbuka.
7. Unggah dokumen.docx pada Supporting Document dan logo.svg pada Primary Document.

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (FR-A3-007.5).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 22

**Judul:** [BUG] BUG-FN-011 [Input My Task – Step 2] Unggahan yang gagal tetap tampil seolah berhasil\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Masih terjadi. Request unggah yang gagal (diblokir) tetap ditampilkan seolah berhasil, tanpa pesan error (TC16). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2612-0004, klik "See more..." di kolom Detail.
4. Form "Input My Task – Step 1 of 2" terbuka.
5. Klik Pin Lokasi (izin lokasi diizinkan), isi Piece Count 12 dan Actual Weight 245.5, lalu klik "Proceed to Documentation".
6. Halaman "Step 2 of 2" terbuka.
7. Ambil 4 foto dan unggah 2 dokumen saat request POST /api/feature/field-agent/upload gagal (pada pengujian ini request sengaja diblokir).

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (FR-A3-007 (Error State: Unggahan berkas gagal)).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 23

**Judul:** [BUG] BUG-FN-012 [Input My Task – Issue] Done tanpa memilih Yes/No tetap dikirim seperti "No"\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Masih terjadi. Opsi No sudah terpilih otomatis saat Step 2 dibuka; Done langsung mengirim data seperti No (TC24). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2612-0004, klik "See more..." di kolom Detail.
4. Form "Input My Task – Step 1 of 2" terbuka.
5. Klik Pin Lokasi (izin lokasi diizinkan), isi Piece Count 12 dan Actual Weight 245.5, lalu klik "Proceed to Documentation".
6. Halaman "Step 2 of 2" terbuka.
7. Ambil 4 foto dengan Take Photo → tombol kamera → "Use This Photo", lalu unggah surat_jalan_DO.pdf (Primary) dan packing_list.pdf (Supporting).
8. Jangan pilih No/Yes, lalu klik "Done (Complete Task)".

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (TR-A3-006 (status kendala wajib dipilih)).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 24

**Judul:** [BUG] BUG-FN-013 [Input My Task – Issue] Batas catatan kendala 50 kata, bukan 100 kata\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Berubah, belum sesuai. Batas catatan kini 250 karakter (± 37 kata), bukan 100 kata (TC25). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2612-0004, klik "See more..." di kolom Detail.
4. Form "Input My Task – Step 1 of 2" terbuka.
5. Klik Pin Lokasi (izin lokasi diizinkan), isi Piece Count 12 dan Actual Weight 245.5, lalu klik "Proceed to Documentation".
6. Halaman "Step 2 of 2" terbuka.
7. Ambil 4 foto dengan Take Photo → tombol kamera → "Use This Photo", lalu unggah surat_jalan_DO.pdf (Primary) dan packing_list.pdf (Supporting).
8. Pilih "Yes", lalu ketik/tempel teks 105 kata (kata1 … kata105) di kolom catatan.

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (FR-A3-008.8 – FR-A3-008.10).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 25

**Judul:** [BUG] BUG-FN-015 [Navigasi] Bahasa ID tidak menerjemahkan tab dan tombol di My Task\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Masih terjadi. Tab All Tasks, Assignments, Has Issue, Print / Export Report, kolom Sales, dan label In Progress belum diterjemahkan (TC28). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik tombol "ID" di bilah atas.
3. Buka menu My Tasks.

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (FR-A3-001.7).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 26

**Judul:** [BUG] BUG-FN-016 [Dashboard] Kartu KPI tanpa Assigned/In Progress dan Recent Jobs tanpa kolom Sales Executive\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Masih terjadi. Kartu KPI masih 3 (tanpa Assigned dan In Progress); Recent Jobs tanpa Sales Executive (TC31, TC33). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Buka menu Field Agent Dashboard.
3. Perhatikan kartu KPI, Donut Chart, dan kolom tabel Recent Jobs.

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (FR-A3-002.1, FR-A3-003.3, FR-A3-004.2).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 27

**Judul:** [BUG] BUG-FN-018 [Field Reports] Laporan Has Issue tidak tampil dan urutan kolom tidak sesuai FR\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Masih terjadi. Field Reports hanya berisi laporan Completed (21); urutan kolom masih berbeda dari FR dan ada kolom Field Agent/Completed Date (TC36, TC38). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu Field Reports dan tunggu daftar laporan muncul.
3. Perhatikan kolom tabel dan status laporan di halaman 1 dan 2.

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (FR-A3-009.1, FR-A3-009.2).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 28

**Judul:** [BUG] BUG-FN-021 [Field Reports] Tidak ada filter status, filter tanggal, dan ekspor\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Sebagian diperbaiki. Sudah ada filter periode (All Periods/Today/This Week/This Month), tetapi belum ada filter status, rentang tanggal, dan tombol ekspor (TC48, TC49). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu Field Reports dan tunggu daftar laporan muncul.
3. Cari kontrol filter status, filter tanggal, dan tombol ekspor.

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (TR-A3-007 (filter status & rentang tanggal, ekspor CSV/PDF)).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 29

**Judul:** [BUG] BUG-FN-022 [My Task / Field Reports] Paginasi tetap tampil walau data ≤ 10 atau kosong\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Open — Masih terjadi. Paginasi tetap tampil walau data ≤ 10 atau kosong (TC41, TC44, TC50). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul.
3. Perhatikan bagian bawah tabel (8 tugas).
4. Cari "zzzz-tidak-ada".

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected (FR-A3-005 Business Rules (paginasi disembunyikan bila ≤ 10 baris)).

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 30

**Judul:** [BUG] BUG-FN-005 [Field Task Report Details] Tombol Lengkapi / Edit Laporan muncul sesaat dan bisa membuka form edit tugas yang sudah Has Issue/Completed\
**Daftar:** Done\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Fixed — Sudah diperbaiki. Baris Has Issue/In Progress tidak lagi punya tombol; tombol Lengkapi / Edit Laporan sudah tidak ada. Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul.
3. Klik "See more..." pada JOB-2611-0020 (status Has Issue).
4. Selagi detail masih dimuat (± 1–10 detik), klik "Lengkapi / Edit Laporan".

**Checklist — Acceptance Criteria:**

- [x] Perilaku web sesuai Expected (TR-A3-007 (arsip laporan read-only)).

**Checklist — Definition of Done:**

- [x] Diperbaiki developer.
- [x] Di-retest QA (13 Des 2026) dan TC terkait Passed.

---

## Kartu 31

**Judul:** [BUG] BUG-FN-006 [My Task] Status tugas di tabel berbeda dengan status di detail\
**Daftar:** Done\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Fixed — Tidak terulang. Pop-up detail tugas di My Task sudah dihapus; See more... langsung membuka form, sehingga perbedaan status tabel vs detail tidak terjadi lagi. Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks.
3. Lihat status JOB-2611-0022 di tabel.
4. Klik "See more..." pada JOB-2611-0022 dan tunggu detail selesai dimuat.

**Checklist — Acceptance Criteria:**

- [x] Perilaku web sesuai Expected (FR-A3-005 (Data Requirements: Status Task)).

**Checklist — Definition of Done:**

- [x] Diperbaiki developer.
- [x] Di-retest QA (13 Des 2026) dan TC terkait Passed.

---

## Kartu 32

**Judul:** [BUG] BUG-FN-009 [Input My Task – Step 2] Foto wajib bisa diganti dengan file dari perangkat lewat tombol Replace\
**Daftar:** Done\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Fixed — Sudah diperbaiki. Slot foto hanya punya Take Photo (kamera langsung); tombol Replace dari file sudah tidak ada (TC16). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2611-0020, klik "See more..." di kolom Detail.
4. Pada pop-up Field Task Report Details, klik "Lengkapi / Edit Laporan" (tombol muncul saat detail sedang dimuat).
5. Form "Input My Task – Step 1 of 2" terbuka.
6. Klik Pin Lokasi (izin lokasi diizinkan), isi Piece Count 12 dan Actual Weight 245.5, lalu klik "Proceed to Documentation".
7. Halaman "Step 2 of 2" terbuka.
8. Ambil foto Angle 1 dengan Take Photo, lalu klik "Replace" pada Angle 1 dan pilih file front_baru.jpg dari komputer.

**Checklist — Acceptance Criteria:**

- [x] Perilaku web sesuai Expected (FR-A3-007.2).

**Checklist — Definition of Done:**

- [x] Diperbaiki developer.
- [x] Di-retest QA (13 Des 2026) dan TC terkait Passed.

---

## Kartu 33

**Judul:** [BUG] BUG-FN-014 [Input My Task – Kamera] Alamat pada watermark memakai Origin tugas, bukan lokasi GPS\
**Daftar:** Done\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Fixed — Sudah diperbaiki (lihat BUG-FN-023). Watermark kini memakai alamat hasil GPS (mis. Tanjung Priok). Namun caranya dengan menimpa Origin tugas — dicatat sebagai BUG-FN-023. Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks dan tunggu daftar tugas muncul (± 5–15 detik).
3. Pada baris JOB-2611-0020, klik "See more..." di kolom Detail.
4. Pada pop-up Field Task Report Details, klik "Lengkapi / Edit Laporan" (tombol muncul saat detail sedang dimuat).
5. Form "Input My Task – Step 1 of 2" terbuka.
6. Klik Pin Lokasi (izin lokasi diizinkan), isi Piece Count 12 dan Actual Weight 245.5, lalu klik "Proceed to Documentation".
7. Halaman "Step 2 of 2" terbuka.
8. Klik Take Photo pada Angle 1, ambil foto, lalu lihat teks watermark.

**Checklist — Acceptance Criteria:**

- [x] Perilaku web sesuai Expected (FR-A3-007.3).

**Checklist — Definition of Done:**

- [x] Diperbaiki developer.
- [x] Di-retest QA (13 Des 2026) dan TC terkait Passed.

---

## Kartu 34

**Judul:** [BUG] BUG-FN-017 [Dashboard] Saat refresh tampil angka 0 dan "No job data available yet." sebelum data muncul\
**Daftar:** Done\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Fixed — Sudah diperbaiki. Saat refresh tampil skeleton lalu data; angka 0 dan "No job data available yet." tidak muncul lagi (TC35). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Buka menu Field Agent Dashboard.
3. Tekan refresh browser dan amati 1–2 detik pertama.

**Checklist — Acceptance Criteria:**

- [x] Perilaku web sesuai Expected (FR-A3-001.9 – FR-A3-001.11).

**Checklist — Definition of Done:**

- [x] Diperbaiki developer.
- [x] Di-retest QA (13 Des 2026) dan TC terkait Passed.

---

## Kartu 35

**Judul:** [BUG] BUG-FN-019 [Field Reports – Worksheet] Latitude dan Longitude tidak tampil\
**Daftar:** Done\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Fixed — Sudah diperbaiki. Worksheet menampilkan Latitude -7.777557 dan Longitude 110.417192 (TC37). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu Field Reports dan tunggu daftar laporan muncul.
3. Klik "See more..." pada JOB-2612-0001 dan tunggu detail dimuat.

**Checklist — Acceptance Criteria:**

- [x] Perilaku web sesuai Expected (FR-A3-009.3).

**Checklist — Definition of Done:**

- [x] Diperbaiki developer.
- [x] Di-retest QA (13 Des 2026) dan TC terkait Passed.

---

## Kartu 36

**Judul:** [BUG] BUG-FN-020 [Field Reports] Klik status Completed memunculkan pop-up\
**Daftar:** Done\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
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

**Retest 13/12/2026 (https://andima-crm-bersatu-67.vercel.app):** Fixed — Sudah diperbaiki. Klik status Completed tidak memunculkan pop-up (TC39). Bukti: folder Bukti_Pengujian_13Des2026.

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu Field Reports dan tunggu daftar laporan muncul.
3. Klik status "Completed" pada JOB-2612-0001.

**Checklist — Acceptance Criteria:**

- [x] Perilaku web sesuai Expected (FR-A3-009.4).

**Checklist — Definition of Done:**

- [x] Diperbaiki developer.
- [x] Di-retest QA (13 Des 2026) dan TC terkait Passed.

---

## Kartu 37 [BARU]

**Judul:** [BUG] BUG-FN-023 [Input My Task – GPS] Pin Lokasi menimpa Origin tugas dengan alamat hasil GPS\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** High Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-023

**Related:** UC-A3-002 / TC6, TC9 (temuan pada TC16)

**Modul:** My Task — Input My Task Step 1 (GPS & Origin)

**Requirement:** FR-A3-005.9 (Origin terisi dari tugas dan terkunci); TR-A3-003; FR-A3-006.3 (GPS dicatat terpisah sebagai lokasi serah terima)

**Severity:** Major (S3)

**Priority:** High

**Data Uji:** Tugas: JOB-2612-0004 (Origin tugas: Depok, Jawa, Indonesia); Lokasi GPS: -6.104, 106.88 lalu -7.2, 112.73

**Expected:** Origin tetap sesuai tugas (Depok, Jawa, Indonesia) dan terkunci; alamat GPS disimpan sebagai lokasi serah terima terpisah (GPS Recorded Location).

**Actual:** Setelah Pin Lokasi, Origin berubah menjadi "Tanjung Priok, Jawa, Indonesia"; setelah lokasi dipindah dan Pin ulang, Origin berubah lagi menjadi "Pabean Cantian, Jawa, Indonesia". Data yang dikirim (location) juga memakai alamat GPS ini.

**Lampiran:** TC6.png, TC9.png (folder Bukti_Pengujian_13Des2026)

**Catatan:** Muncul setelah perbaikan BUG-FN-014 (watermark kini memakai alamat GPS).

**Langkah reproduksi:**

1. Buka https://andima-crm-bersatu-67.vercel.app/login, lalu login dengan akun maria@andima.co.id / maria321*! (Field Agent: Mariani Silaban).
2. Klik menu My Tasks, lalu klik "See more..." pada baris JOB-2612-0004 (form Input My Task terbuka).
3. Perhatikan Origin = "Depok, Jawa, Indonesia".
4. Izinkan lokasi (Chrome: -6.104, 106.88), lalu klik Pin Lokasi.
5. Perhatikan nilai Origin dan watermark foto di Step 2.

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected.

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.

---

## Kartu 38 [BARU]

**Judul:** [BUG] BUG-FN-024 [My Task] Klik "See more..." langsung mengklaim tugas tanpa konfirmasi dan status di tabel tetap "Assignment"\
**Daftar:** To Do\
**Anggota:** NP (Ni Putu Nesa Aryani Dewi), KS (Kadek Suargita)\
**Label:** Medium Priority, Bug

**Deskripsi:**

**Bug ID:** BUG-FN-024

**Related:** UC-A3-001 / TC1–TC25 (prasyarat), TC41, TC43

**Modul:** My Task — daftar tugas

**Requirement:** FR-A3-005.7 (tombol Do My Task; status berubah ke In Progress); FR-A3-005 Data Requirements (status konsisten)

**Severity:** Minor (S4)

**Priority:** Medium

**Data Uji:** Tugas: JOB-2612-0004 (Assignment)

**Expected:** Tugas baru diklaim setelah Field Agent menekan tombol aksi yang jelas (Do My Task) dan statusnya berubah menjadi In Progress di semua tampilan.

**Actual:** Klik "See more..." (yang terlihat seperti tombol lihat detail) langsung mengirim PATCH /api/feature/A3-tasks {"action":"CLAIM"} tanpa konfirmasi. Setelah dimuat ulang, tanggal tugas berubah menjadi 13 Des 2026 13:20, tetapi status di tabel tetap "Assignment" dan tab Assignments tetap 3.

**Lampiran:** TC41.png (folder Bukti_Pengujian_13Des2026)

**Catatan:** QA hanya mengizinkan CLAIM untuk JOB-2612-0004 (disetujui tim) agar form UC-A3-001 s.d. UC-A3-005 bisa diuji; semua request simpan/unggah lain tetap diblokir.

**Langkah reproduksi:**

1. Login sebagai maria@andima.co.id.
2. Klik menu My Tasks; JOB-2612-0004 berstatus Assignment (tanggal 06 Des 2026 02:22).
3. Klik "See more..." pada JOB-2612-0004.
4. Tutup form (Cancel), lalu muat ulang daftar My Task.

**Checklist — Acceptance Criteria:**

- [ ] Perilaku web sesuai Expected.

**Checklist — Definition of Done:**

- [ ] Diperbaiki developer.
- [ ] Di-retest QA dan TC terkait Passed.
