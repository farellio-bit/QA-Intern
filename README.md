# Assessment QA — Reservasi Kursi Workshop Mini

Jawaban assessment untuk formulir reservasi workshop WS-A. Semua data bersifat sintetis. Observasi O01–O03 dinilai **berdasarkan rekaman packet** (build QA-rc1). Penulis tidak mereproduksi sendiri, tidak mengklaim frekuensi, dan tidak memastikan akar sebab. Semua test case baru berstatus **Belum dijalankan**, dan patch CH01 **tidak** dinyatakan berhasil.

**Daftar isi**

1. [Pahami Requirement](#bagian-1--pahami-requirement)
2. [Rancang 10 Test Case](#bagian-2--rancang-10-test-case)
3. [Evaluasi Observasi dan Bug Report](#bagian-3--evaluasi-observasi-dan-bug-report)
4. [Severity dan Priority](#bagian-4--severity-dan-priority-sementara)
5. [Retest dan Regression](#bagian-5--retest-dan-regression-berdasarkan-ch01)
6. [Evaluasi Saran AI](#bagian-6--evaluasi-saran-ai)
7. [Deklarasi Penggunaan AI](#deklarasi-penggunaan-ai)
8. [Catatan Bagian yang Belum Selesai](#catatan-bagian-yang-belum-selesai)

---

## Bagian 1 — Pahami Requirement

### Ringkasan alur

1. **Input kode.** Kode wajib diisi. Spasi awal/akhir dihapus dan huruf diubah ke kapital, lalu format divalidasi: tepat 1 huruf A–Z diikuti 3 digit. Spasi di tengah tidak valid. Kode disimpan dalam bentuk normalisasi. *(RQ01)*
2. **Input jumlah.** Jumlah harus bilangan bulat 1–5, kedua batas termasuk. Kosong, bukan angka, pecahan, 0, negatif, dan nilai di atas 5 ditolak. *(RQ02)*
3. **Ketersediaan dan duplikasi.** Jumlah harus ≤ sisa kursi, dan tepat sama dengan sisa diperbolehkan. Kode normalisasi belum boleh punya reservasi aktif di workshop yang sama, sehingga `' p001 '` setara dengan `P001`. *(RQ03, RQ04, RQ08)*
4. **Berhasil.** Sistem membuat tepat satu record aktif berisi ID unik, workshop, kode normalisasi, dan jumlah. Sisa kursi berkurang sebesar jumlah, dan konfirmasi menyebut ID serta jumlah. *(RQ05, RQ08)*
5. **Ditolak.** Sistem menampilkan pesan yang menjelaskan bidang/alasan. Tidak ada record baru, sisa kursi tetap, dan tidak ada konfirmasi berhasil. Kalimat pesan tidak harus identik. *(RQ06)*

### Pertanyaan klarifikasi, dampak, dan asumsi kerja

| # | Pertanyaan | Dampak ke testing | Asumsi kerja |
|---|---|---|---|
| K1 | Jika tombol **Daftar** diklik dua kali dengan cepat dengan input valid, apakah hasil yang diharapkan tetap satu record? *(RQ03, RQ05, RQ07)* | RQ05 mensyaratkan tepat satu record per permintaan, tetapi perilaku klik ganda tidak diatur, dan uji konkurensi tidak diwajibkan (RQ07). Expected untuk skenario ini belum bisa ditetapkan. | Setiap case memakai satu klik. Klik ganda dicatat sebagai risiko, tidak diuji, dan tidak diklaim hasilnya. |
| K2 | Apakah input Jumlah dengan spasi atau nol di depan (misalnya `' 3 '` atau `05`) dianggap bilangan bulat valid? *(RQ02)* | RQ02 tidak mengatur normalisasi untuk jumlah, sehingga expected untuk variasi ini ambigu. | Semua case memakai angka sederhana tanpa spasi dan tanpa nol di depan, sesuai arahan RQ02. Variasi ini dicatat sebagai gap. |

**Di luar scope (ditandai, tidak ditunda):**

- Perubahan/pembatalan reservasi, pembayaran, login, ekspor, notifikasi, konkurensi, dan aksesibilitas menyeluruh tidak termasuk scope. *(RQ07)*
- Urutan validasi untuk input dengan lebih dari satu kesalahan belum ditentukan, sehingga tidak dibuat case kombinasi. *(RQ06)*

---

## Bagian 2 — Rancang 10 Test Case

### Fixture

| Fixture | Isi (workshop WS-A, kapasitas 8) | Sisa kursi |
|---|---|---|
| FX-A | Tidak ada record aktif | 8 |
| FX-B | B001, kode P001, jumlah 1, aktif | 7 |
| FX-C | B003 (P010, 3) dan B004 (P011, 3), keduanya aktif. P002 belum terdaftar. | 2 |

### Langkah umum (L0)

Langkah ini dipakai oleh semua case:

1. Reset ke fixture yang disebut, lalu buka formulir WS-A.
2. Isi Kode peserta dan Jumlah persis seperti tertulis.
3. Klik **Daftar** satu kali.
4. Catat pesan, indikator sisa kursi, dan daftar record aktif.

Setiap case dimulai dari reset sendiri dan tidak mewarisi state case lain *(RQ08)*.

**Konvensi:**

- Tanda kutip `' '` hanya penanda batas string dan tidak ikut diketik.
- "ID baru valid" berarti ID tidak kosong dan berbeda dari ID yang sudah ada di fixture *(RQ05)*.

### Tabel test case

| ID | Requirement | Jenis / Tujuan | Fixture & Input | Langkah | Hasil yang diharapkan | Status |
|---|---|---|---|---|---|---|
| TC01 | RQ02, RQ05 | Positif; boundary jumlah = 1 | FX-A; kode `P002`, jumlah `1` | L0 | Konfirmasi berhasil menyebut ID baru valid dan 1 kursi. Ada 1 record aktif: P002, jumlah 1. Sisa 7. | Belum dijalankan |
| TC02 | RQ02, RQ05 | Positif; boundary jumlah = 5 (batas atas valid) | FX-A; kode `P002`, jumlah `5` | L0 | Konfirmasi berhasil menyebut ID baru valid dan 5 kursi. Ada 1 record aktif: P002, jumlah 5. Sisa 3. | Belum dijalankan |
| TC03 | RQ02, RQ06 | Negatif; boundary jumlah = 0 | FX-A; kode `P002`, jumlah `0` | L0 | Pesan gagal terkait bidang Jumlah. Tidak ada konfirmasi. Record tetap kosong. Sisa 8. | Belum dijalankan |
| TC04 | RQ02, RQ06 | Negatif; boundary jumlah = 6 (6 ≤ sisa 8, jadi kapasitas tidak ikut terlanggar) | FX-A; kode `P002`, jumlah `6` | L0 | Pesan gagal terkait bidang Jumlah. Tidak ada konfirmasi. Record tetap kosong. Sisa 8. | Belum dijalankan |
| TC05 | RQ03, RQ05, RQ08 | Positif; jumlah tepat sama dengan sisa kursi | FX-C; kode `P002`, jumlah `2` | L0 | Konfirmasi berhasil menyebut ID baru valid dan 2 kursi. Record: B003, B004, dan record baru P002 jumlah 2. Sisa 0. | Belum dijalankan |
| TC06 | RQ03, RQ06 | Negatif; jumlah melebihi sisa kursi (jumlah 3 sendiri valid) | FX-C; kode `P002`, jumlah `3` | L0 | Pesan gagal terkait kursi tidak mencukupi. Tidak ada konfirmasi. Record tetap B003 dan B004. Sisa 2, tidak negatif. | Belum dijalankan |
| TC07 | RQ01, RQ04, RQ06 | Negatif; kode setara setelah normalisasi (spasi awal/akhir + huruf kecil) | FX-B; kode `' p001 '` (1 spasi awal, 1 spasi akhir, huruf p kecil), jumlah `2` | L0 | Pesan gagal terkait duplikasi kode. Tidak ada konfirmasi. Record tetap hanya B001 (P001, 1). Sisa 7. | Belum dijalankan |
| TC08 | RQ01, RQ05 | Positif; kode baru dinormalisasi lalu disimpan dalam bentuk kapital | FX-A; kode `' p002 '` (1 spasi awal, 1 spasi akhir, huruf p kecil), jumlah `1` | L0 | Konfirmasi berhasil menyebut ID baru valid dan 1 kursi. Ada 1 record aktif dengan kode tersimpan `P002` (bukan `p002` atau `' p002 '`), jumlah 1. Sisa 7. | Belum dijalankan |
| TC09 | RQ04, RQ05, RQ08 | Positif; kode berbeda tidak dianggap duplikat saat sudah ada record aktif | FX-B; kode `P002`, jumlah `2` | L0 | Konfirmasi berhasil menyebut ID baru valid dan 2 kursi. Record: B001 dan record baru P002 jumlah 2. Sisa 5. | Belum dijalankan |
| TC10 | RQ01, RQ06 | Negatif; format kode tidak valid karena spasi di tengah tidak dihapus | FX-A; kode `'P 002'` (1 spasi di antara P dan 002), jumlah `1` | L0 | Pesan gagal terkait bidang Kode peserta. Tidak ada konfirmasi. Record tetap kosong. Sisa 8. | Belum dijalankan |

### Peta cakupan wajib

| Kebutuhan | Case |
|---|---|
| Positif (min. 2) | TC01, TC02, TC05, TC08, TC09 |
| Negatif (min. 2) | TC03, TC04, TC06, TC07, TC10 |
| Boundary jumlah 0 / 1 / 5 / 6 | TC03 / TC01 / TC02 / TC04 |
| Jumlah tepat sama dengan sisa | TC05 |
| Jumlah melebihi sisa | TC06 |
| Kode setara setelah normalisasi | TC07 (duplikat), TC08 (disimpan ternormalisasi) |

### Gap penting yang belum tercakup (dirujuk di Bagian 5)

- **Input jumlah lain yang ditolak RQ02:** kosong, bukan angka, pecahan, dan negatif. Variasi pada K2 juga belum diuji.
- **Validasi kode lain dari RQ01:** kode kosong atau hanya spasi, dan format salah seperti `P02`, `PP02`, atau `1234`.
- **Duplikasi kode identik tanpa variasi** (`P001` di FX-B) tidak diuji terpisah.
- **Klik ganda dan konkurensi** pada sisa kursi terakhir (K1, RQ07). Ini relevan karena CH01 menyentuh jalur penyimpanan.
- **Pemakai lain shared validator** di luar formulir WS-A, yang disentuh oleh CH01.
- **Input dengan kesalahan ganda**, karena urutan validasinya belum ditentukan *(RQ06)*.

---

## Bagian 3 — Evaluasi Observasi dan Bug Report

### Verdict observasi

Sumber: berdasarkan rekaman packet (R01, build QA-rc1). Setiap observasi adalah satu percobaan setelah reset fixture (R02).

| Obs | Fixture & input | Expected menurut requirement | Actual dalam rekaman | Verdict | Alasan singkat |
|---|---|---|---|---|---|
| O01 | FX-A; `P002`, jumlah `5` | Diterima: 1 record aktif P002 jumlah 5, sisa 3, konfirmasi menyebut ID dan jumlah (RQ01–RQ05). | Pesan "Jumlah hanya boleh 1 sampai 4.", tanpa konfirmasi, sisa 8, record kosong. | **Penyimpangan** | Semua syarat lolos, tetapi permintaan ditolak. Pesan menyatakan batas 1–4, padahal RQ02 menetapkan 1–5 dengan kedua batas termasuk. Perilaku penolakannya konsisten dengan RQ06, tetapi penolakan itu sendiri tidak seharusnya terjadi. |
| O02 | FX-B; `' p001 '` (1 spasi awal, 1 spasi akhir, p kecil), jumlah `2` | Ditolak karena duplikasi: setelah normalisasi menjadi `P001`, yang sudah aktif di B001 (RQ01, RQ04). Tidak ada record baru, sisa 7, tanpa konfirmasi (RQ06). | Pesan "Reservasi B002 berhasil, 2 kursi.", konfirmasi tampil, sisa 5. Record: B001 (`P001`, 1) dan B002 (`p001`, 2). | **Penyimpangan** | Permintaan diterima padahal kode setara sudah aktif (RQ04). Record B002 dibuat dan sisa berkurang 2 (RQ06). Record B002 tercatat dengan kode `p001`, bukan bentuk normalisasi (RQ01). Pemicu (spasi atau huruf kecil) belum diketahui. |
| O03 | FX-C; `P002`, jumlah `3` | Ditolak karena 3 > sisa 2 (RQ03). Tidak ada record baru, sisa 2, pesan menjelaskan alasan (RQ06). | Pesan "Kursi tidak mencukupi, tersisa 2.", tanpa konfirmasi, sisa 2. Record tetap B003 dan B004. | **Sesuai** | Penolakan sesuai RQ03, record dan sisa tidak berubah, dan pesan menjelaskan alasan (RQ06). Pesan error di sini bukan bug. Verdict ini sebatas satu percobaan. |

### BUG-01 — Permintaan jumlah 5 (batas atas valid) ditolak dengan pesan batas 1–4

| Bidang | Isi |
|---|---|
| **Sumber** | Berdasarkan rekaman packet O01. Bukan hasil pengujian sendiri. |
| **Build / lingkungan** | QA-rc1, desktop, Chromium 128.0, viewport 1366×768 (R01). Data sintetis. |
| **Prasyarat / fixture** | FX-A: workshop WS-A, kapasitas 8, sisa 8, tidak ada record aktif. |
| **Input persis** | Kode peserta: `P002` (tanpa spasi). Jumlah: `5`. |
| **Langkah reproduksi** | 1. Reset ke FX-A, lalu buka formulir WS-A. 2. Isi Kode peserta `P002` dan Jumlah `5`. 3. Klik **Daftar** satu kali. 4. Catat pesan, sisa kursi, dan record aktif. |
| **Expected** | Konfirmasi berhasil menyebut ID baru (tidak kosong, berbeda dari ID fixture) dan 5 kursi. Ada 1 record aktif P002 jumlah 5. Sisa 3. |
| **Actual (rekaman)** | Pesan "Jumlah hanya boleh 1 sampai 4.". Konfirmasi: tidak. Sisa 8. Record aktif kosong. |
| **Requirement / bukti** | RQ02 (jumlah 1–5, kedua batas termasuk), RQ03 (5 ≤ sisa 8), RQ05. Bukti: rekaman O01. |
| **Dampak** | Dalam rekaman O01, permintaan sah dengan jumlah 5 ditolak. Pada O01, penolakan tidak menambah record dan sisa tetap 8. Pesan menyatakan batas 1–4, yang bertentangan dengan RQ02. |
| **Batas reproduksi** | Satu percobaan dalam packet, tanpa retest (R02). Belum ada bukti apakah jumlah 1–4 diterima atau nilai lain ikut terdampak. Akar sebab tidak tersedia. *Dugaan:* batas atas di validator jumlah memakai nilai 4 atau perbandingan eksklusif. |
| **Kandidat retest** | TC02 (input identik dengan O01). |

### BUG-02 — Input kode `' p001 '` diterima sebagai reservasi baru meski P001 sudah aktif; record tercatat dengan kode `p001`

| Bidang | Isi |
|---|---|
| **Sumber** | Berdasarkan rekaman packet O02. Bukan hasil pengujian sendiri. |
| **Build / lingkungan** | QA-rc1, desktop, Chromium 128.0, viewport 1366×768 (R01). Data sintetis. |
| **Prasyarat / fixture** | FX-B: workshop WS-A, kapasitas 8, sisa 7. Record aktif B001, kode P001, jumlah 1. |
| **Input persis** | Kode peserta: `' p001 '` (1 spasi di awal, 1 spasi di akhir, huruf p kecil; tanda kutip tidak diketik). Jumlah: `2`. |
| **Langkah reproduksi** | 1. Reset ke FX-B, lalu buka formulir WS-A. 2. Isi Kode peserta dengan string di atas dan Jumlah `2`. 3. Klik **Daftar** satu kali. 4. Catat pesan, sisa kursi, dan record aktif. |
| **Expected** | Ditolak dengan pesan terkait duplikasi kode. Tidak ada konfirmasi. Record tetap hanya B001 (P001, 1). Sisa 7. |
| **Actual (rekaman)** | Pesan "Reservasi B002 berhasil, 2 kursi.". Konfirmasi: ya. Sisa 5. Record: B001 (`P001`, 1) dan B002 (`p001`, 2). |
| **Requirement / bukti** | RQ01 (normalisasi trim + kapital, simpan bentuk normalisasi), RQ04 (satu reservasi aktif per kode normalisasi per workshop), RQ06 (penolakan tidak menambah record atau mengurangi sisa). Bukti: rekaman O02. Kode `p001` pada record B002 adalah bukti langsung dari rekaman. |
| **Dampak** | Dalam rekaman, terdapat dua record aktif dengan kode yang setara menurut RQ01 (`P001` dan `p001`), yang melanggar RQ04. Sisa kursi berkurang 2 (7 → 5) akibat record yang menurut RQ04/RQ06 seharusnya tidak dibuat. Perhitungan sisa konsisten dengan RQ08 terhadap record yang tampil; masalahnya terletak pada record yang tidak sah. *Dugaan:* jika kursi mendekati habis, hal ini dapat mengurangi kursi bagi peserta lain. Belum ada bukti dalam packet. |
| **Batas reproduksi** | Satu percobaan dalam packet, tanpa retest (R02). Input menggabungkan spasi awal/akhir dan huruf kecil, dan **pemicunya belum diketahui**: packet tidak menunjukkan apakah salah satu variasi saja sudah cukup. Tampilan daftar record tidak memastikan apakah spasi ikut tersimpan. Tidak ada bukti untuk duplikat identik `P001` tanpa variasi. Akar sebab tidak tersedia. *Dugaan:* normalisasi tidak dijalankan, atau hanya sebagian, sebelum pemeriksaan duplikasi dan penyimpanan. CH01 menyebut area yang sama, tetapi itu usulan patch, bukan konfirmasi penyebab. |
| **Alasan tidak dipecah** | Semua gejala O02 (konfirmasi berhasil, record B002, sisa turun ke 5, kode record `p001`) muncul dari satu input dan satu klik. Semuanya merupakan akibat permintaan yang diterima padahal menurut RQ04/RQ06 seharusnya ditolak. Kode `p001` hanya teramati pada record yang seharusnya tidak ada, sehingga tidak ada bukti terpisah untuk melaporkannya sebagai bug sendiri. Ketidakpastian variasi pemicu dicatat sebagai batas reproduksi, bukan dasar pemecahan bug. |
| **Kandidat retest** | TC07 (input identik dengan O02). Bentuk kode tersimpan pada reservasi baru yang sah diperiksa lewat TC08 (Bagian 5). |

---

## Bagian 4 — Severity dan Priority (sementara)

| Bug | Severity (R03) | Priority (R04) | Dampak fungsi/data | Urutan | Informasi yang dapat mengubah priority |
|---|---|---|---|---|---|
| **BUG-02** | **S2.** Aturan bisnis penting (RQ04) salah pada kondisi input tertentu. Tidak ada bukti alur utama gagal secara luas atau kehilangan data serius, jadi belum memenuhi S1. | **P1.** Produk wajib mencegah pendaftaran ganda dan menjaga kapasitas (R05). Berdasarkan R05, rilis belum disetujui dan tidak ada data insiden, sehingga belum ada dasar untuk P0. | Berdasarkan rekaman O02, record tambahan tampil di daftar record aktif dan indikator sisa ikut berkurang 2. | **Pertama.** Berdasarkan rekaman O01 dan O02, BUG-02 mengubah record dan sisa kursi, sedangkan BUG-01 tidak. | Jika QA-rc1 ternyata sudah dipakai untuk pendaftaran di luar lingkungan QA, risiko menjadi aktif dan priority layak ditinjau ke P0. |
| **BUG-01** | **S2.** Aturan rentang jumlah (RQ02) salah pada nilai batas 5. Pada O01, record dan sisa tidak berubah. | **P1.** Melanggar requirement eksplisit dan perlu diselesaikan sebelum rilis. Tidak tersedia workaround yang sudah diverifikasi (R05). | Dalam rekaman O01, permintaan sah dengan jumlah 5 ditolak dengan pesan batas yang salah. Record dan sisa tetap. | **Kedua.** | Jika hasil TC01, atau nilai jumlah 1–4 lain, ternyata juga ditolak, alur utama tidak dapat dipakai secara luas. Severity layak naik ke S1 dan priority ditinjau ulang. |

> **Catatan:** severity dan priority di atas adalah **rekomendasi sementara QA** berdasarkan rekaman packet dan skala latihan R03/R04, bukan keputusan rilis. Penetapan akhir dan keputusan rilis ada di product/engineering (R04). Tidak ada data frekuensi, jumlah pengguna, insiden produksi, atau workaround terverifikasi yang dipakai sebagai dasar (R05).

---

## Bagian 5 — Retest dan Regression berdasarkan CH01

**Area yang disentuh CH01:** validasi batas jumlah, normalisasi kode sebelum pemeriksaan duplikasi, shared validator, dan jalur penyimpanan reservasi. Belum ada build baru, hasil retest, atau regression. Semua rencana di bawah **Belum dijalankan**, dan tidak ada klaim bahwa patch berhasil.

**Pembeda retest vs regression:**

- **Retest** menjalankan ulang skenario bug yang sama untuk memastikan perbaikan menghasilkan expected sesuai requirement.
- **Regression** memeriksa perilaku lain di area yang ikut diubah patch, yang sebelumnya tidak dilaporkan bermasalah, untuk memastikan perubahan tidak merusaknya.

### Empat case, urut berdasarkan risiko

Urutan didasarkan pada akibat bila hasilnya tidak sesuai. Case yang kegagalannya mengubah record atau sisa kursi ditempatkan lebih dulu daripada case yang kegagalannya hanya menolak permintaan.

| Urutan | Case | Jenis | Bug / area CH01 | Alasan | Status |
|---|---|---|---|---|---|
| 1 | **TC07** | Retest | BUG-02; normalisasi sebelum cek duplikasi | Input identik dengan O02. Jika masih gagal, record ganda tidak sah dan pengurangan sisa kursi tetap terjadi. Ini bug dengan priority tertinggi di triage. | Belum dijalankan |
| 2 | **TC08** | Regression | Normalisasi + jalur penyimpanan | Perubahan normalisasi dan penyimpanan dipakai oleh setiap reservasi berhasil. Case ini memastikan kode baru yang sah (`' p002 '`) tetap diterima dan tersimpan sebagai `P002` (RQ01, RQ05). Hasilnya juga menjawab pertanyaan bentuk kode tersimpan yang tidak bisa diperiksa lewat TC07. | Belum dijalankan |
| 3 | **TC04** | Regression | Validasi batas jumlah (shared validator) | Patch batas jumlah berisiko melonggarkan batas terlalu jauh. Jika jumlah 6 ikut diterima, akan muncul record dengan jumlah tidak valid dan sisa kursi berkurang (RQ02, RQ06). | Belum dijalankan |
| 4 | **TC02** | Retest | BUG-01; validasi batas jumlah | Input identik dengan O01. Kegagalan pada O01 tidak mengubah record atau sisa, sehingga risikonya lebih rendah dibanding tiga case di atas. Case ini tetap wajib untuk memverifikasi perbaikan BUG-01. | Belum dijalankan |

### Risiko tersisa

CH01 menyentuh **shared validator**, tetapi keempat case hanya mencakup jumlah 5 dan 6 serta satu variasi kode. Validasi lain di area yang sama belum tercakup:

- RQ02: jumlah kosong, bukan angka, pecahan, dan negatif.
- RQ01: kode kosong, format salah, dan spasi di tengah (TC10).

Pemakai shared validator di luar formulir WS-A juga tidak tercakup. Risiko ini perlu ditinjau owner: apakah diterima, atau perlu tambahan cakupan (misalnya TC10, TC03, dan TC09) sebelum keputusan.

### Kriteria penerimaan sebelum merekomendasikan penutupan bug atau rilis

1. Tersedia build baru yang memuat patch CH01, dengan identitas build tercatat dan berbeda dari QA-rc1.
2. Keempat case dijalankan dari reset fixture masing-masing (RQ08). Pesan, record aktif, dan sisa kursi dicatat sebagai bukti.
3. TC07 dan TC02 menghasilkan expected sesuai RQ. Baru setelah itu QA dapat merekomendasikan penutupan BUG-02 dan BUG-01.
4. TC08 dan TC04 menghasilkan expected sesuai RQ. Jika tidak, dibuat bug report baru dan rekomendasi penutupan atau rilis ditahan.
5. Risiko tersisa terkait shared validator sudah ditinjau dan diputuskan oleh owner.
6. QA hanya menyampaikan rekomendasi beserta bukti. Keputusan penutupan bug dan rilis ditetapkan oleh product/engineering (R04).

---

## Bagian 6 — Evaluasi Saran AI

| Klaim | Keputusan | Alasan | Kode acuan | Koreksi yang lebih tepat |
|---|---|---|---|---|
| **AI-1:** Jika jumlah 1 dan 5 sudah diuji, seluruh validasi jumlah, kapasitas, dan duplikasi sudah tercakup; tes negatif tidak diperlukan. | **Tidak setuju** | Jumlah 1 dan 5 hanya menguji sisi valid dari batas RQ02. Sisi tidak valid (0, 6, kosong, bukan angka, pecahan, negatif), batas kapasitas, dan duplikasi diatur oleh requirement lain dan hanya bisa diverifikasi lewat tes negatif. Rekaman O02 menunjukkan penyimpangan justru pada skenario duplikasi, yang tidak tersentuh oleh uji jumlah 1 dan 5. | RQ02, RQ03, RQ04, RQ06; O02 | Uji kedua sisi boundary (0/1/5/6), jumlah tepat sama dan melebihi sisa, serta duplikasi termasuk kode setara normalisasi. Tes negatif dibuat terisolasi sesuai RQ06 (TC03, TC04, TC06, TC07, TC10). |
| **AI-2:** O01 pasti Severity S1 dan Priority P0 karena ada pesan error. Severity otomatis menentukan priority. | **Tidak setuju** | Pesan error tidak otomatis berarti bug: O03 juga menampilkan pesan error dan dinilai sesuai. O01 dinilai penyimpangan karena bertentangan dengan RQ02, bukan karena ada pesan error. Rekaman O01 tidak menunjukkan alur utama gagal secara luas atau kehilangan data, jadi kriteria S1 tidak terpenuhi. Bukti hanya satu percobaan, sehingga kata "pasti" tidak berdasar. Severity dan priority adalah ukuran berbeda yang tidak harus bernomor sama. | R03, R04, R05, R02; O01, O03; RQ02 | Usulan sementara: BUG-01 S2/P1, dengan alasan dan informasi yang dapat mengubah priority. Keputusan akhir ada di product/engineering. |
| **AI-3:** Pengembang sudah mengusulkan patch CH01, jadi dua bug dapat langsung ditutup tanpa retest dan regression. | **Tidak setuju** | CH01 hanya usulan patch. Belum ada build baru, hasil retest, atau regression, dan CH01 sendiri melarang menyatakan patch berhasil atau rilis aman. Patch juga menyentuh shared validator dan jalur penyimpanan, sehingga regression diperlukan. | CH01, R02, R04 | Jalankan retest (TC07, TC02) dan regression (TC08, TC04) pada build baru, lalu penuhi kriteria penerimaan di Bagian 5 sebelum QA merekomendasikan penutupan kepada owner. |
| **AI-4:** AI memperkirakan semua test case akan lolos, sehingga statusnya boleh ditulis Pass meskipun belum ada eksekusi. | **Tidak setuju** | Status hanya boleh berasal dari eksekusi yang terekam. Perkiraan bukan bukti, dan R02 melarang menambah hasil pass/fail. Perkiraan tersebut juga bertentangan dengan rekaman packet: O01 dan O02 memperlihatkan penyimpangan pada skenario yang setara dengan TC02 dan TC07. | R02; O01, O02 | Semua test case tetap berstatus **Belum dijalankan** sampai dieksekusi pada build yang teridentifikasi, dengan bukti pesan, record, dan sisa kursi tercatat. |

---

## Deklarasi Penggunaan AI

- **AI yang digunakan:** Claude (Anthropic), melalui antarmuka chat.
- **Peran AI:** membantu menyusun draf keenam bagian jawaban berdasarkan requirement (RQ01–RQ08), aturan simulasi (R01–R06), fixture, rekaman O01–O03, dan CH01 yang disediakan dalam packet.
- **Peran peserta:**
  - Menetapkan aturan kerja: setiap poin ditelusuri ke kode requirement, status Belum dijalankan, tanpa klaim reproduksi, frekuensi, akar sebab, atau keberhasilan patch.
  - Meminta audit klaim di Bagian 3 dan 4 terhadap rekaman packet, lalu menerima koreksi untuk kalimat yang melewati bukti (misalnya klaim workaround, dampak lanjutan yang tidak terekam, dan klaim akar sebab pada alasan tidak memecah bug).
  - Meninjau dan menyetujui setiap bagian sebelum digabungkan.
- **Batas:** tidak ada aplikasi yang diuji. Semua observasi bersumber dari rekaman packet, dan semua test case berstatus Belum dijalankan.
- Percakapan lengkap dilampirkan di [`AI-CHAT.md`](AI-CHAT.md).

---

## Catatan Bagian yang Belum Selesai

- Bagian 1–6 sudah lengkap sesuai output yang diminta.
- Tidak ada test case yang dieksekusi. Hal ini disengaja sesuai instruksi (R02 dan CH01), bukan pekerjaan yang tertunda.
- Klarifikasi K1 dan K2 belum dijawab. Asumsi kerjanya tercantum di Bagian 1.
- Gap cakupan tercatat di Bagian 2, dan risiko tersisa di Bagian 5. Keduanya menunggu tinjauan owner.
- `AI-CHAT.md` perlu ditambahkan ke repository oleh peserta.
