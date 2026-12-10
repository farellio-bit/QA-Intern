Kapasitas: 8 kursi Sisa kursi: 2 Record aktif: ID B003 | kode P010 | jumlah 3 | status aktif ID B004 | kode P011 | jumlah 3 | status aktif SINTETIS. Dua record memakai total 6 kursi, kode P002 belum terdaftar. O01: Mulai dari FX-A R01, QA-rc1, seluruh nilai sintetis Langkah yang direkam: 1. Reset k

PASTED

Test case baru berstatus Belum dijalankan. Gunakan istilah 'berdasarkan rekaman packet' untuk observasi yang sudah disediakan. Jangan mengaku mereproduksi sendiri, menebak frekuensi, memastikan akar sebab, atau menganggap patch sudah berhasil.

ini lagi ngerjain assessment QA ini. Bantubagian 1 (Pahami Requirement) dan bagian 2 (10 test case) dulu.

Aturan main:
- Setiap poin dan test case harus ditelusuri ke kode requirement (RQ01-RQ08) dan jangan menambah aturan yang tidak ada di requirement.
- Semua test case berstatus "Belum dijalankan". Jangan tulis Pass/Fail atau klaim sudah dieksekusi.
- Untuk 2 pertanyaan klarifikasi, sebutkan dampaknya ke testing dan asumsi kerjanya.
- Tabel 10 case harus mencakup: 2 positif, 2 negatif, boundary jumlah 0/1/5/6, jumlah tepat sama dengan sisa kursi, melebihi sisa kursi, dan kode setara setelah normalisasi. Sebutkan juga gap penting yang tidak tercakup pada T5.
- Tiap case independen (reset fixture masing-masing).
Tulis dalam bahasa Indonesia, format Markdown.

Bagian 1 & 2: Pahami Requirement dan 10 Test Case

⚠️ Catatan sebelum dipakai: Dokumen yang kamu unggah tidak memuat daftar RQ01–RQ08. Definisi FX-A/FX-B dan formulir WS-A juga tidak ada. Yang tersedia hanya FX-C, observasi O01–O03, CH01, dan instruksi tugas. Supaya aku tidak mengarang isi requirement, draf ini memakai label aturan sementara (A1–A7). Aturan-aturan ini disimpulkan dari petunjuk di packet, seperti boundary 0/1/5/6, kapasitas 8, dan normalisasi sebelum cek duplikasi di CH01. Sebelum dikumpulkan, cocokkan tiap label dengan kode RQ aslinya di tabel pemetaan. Kalau ada aturan yang ternyata tidak ada di RQ, hapus case terkait. Kalau kamu tempel teks RQ01–RQ08, aku bisa rapikan pemetaannya.

Pemetaan Aturan → Kode Requirement
Label	Aturan yang terindikasi dari packet	Kode RQ (isi sesuai dokumen)
A1	Jumlah kursi valid 1–5. Di luar itu ditolak. Ini disimpulkan dari boundary 0/1/5/6 yang diminta tugas.	RQ__
A2	Kapasitas 8 kursi. Sisa kursi = kapasitas − total jumlah record aktif.	RQ__
A3	Jumlah ≤ sisa kursi diterima, termasuk tepat sama. Jumlah > sisa ditolak.	RQ__
A4	Kode peserta dinormalisasi (trim spasi, huruf besar) sebelum cek duplikasi.	RQ__
A5	Satu kode peserta hanya boleh punya satu reservasi aktif.	RQ__
A6	Jika berhasil: record aktif baru dibuat, pesan konfirmasi berisi ID dan jumlah tampil, sisa kursi berkurang.	RQ__
A7	Jika ditolak: tidak ada record baru, sisa kursi tetap, pesan alasan tampil.	RQ__

Fixture. FX-C tertulis eksplisit di packet. FX-A dan FX-B disimpulkan dari data awal di rekaman, jadi perlu dikonfirmasi ke dokumen aslinya.

Fixture	Isi	Sisa kursi
FX-A	Tidak ada record aktif	8
FX-B	B001, kode P001, jumlah 1, aktif	7
FX-C	B003 (P010, 3) dan B004 (P011, 3), keduanya aktif. P002 belum terdaftar.	2
Bagian 1 — Pahami Requirement
Ringkasan alur (maks. 5 poin)
Peserta mengisi Kode peserta dan Jumlah di formulir WS-A, lalu klik Daftar. (A1, A4)
Berhasil jika jumlah 1–5, jumlah ≤ sisa kursi, dan kode yang sudah dinormalisasi belum punya reservasi aktif. Sistem lalu membuat record aktif baru, menampilkan konfirmasi berisi ID dan jumlah, dan mengurangi sisa kursi. (A1, A3, A5, A6)
Ditolak (jumlah) jika jumlah di luar 1–5. Tidak ada record baru dan sisa kursi tetap. (A1, A7)
Ditolak (kapasitas) jika jumlah melebihi sisa kursi. Jumlah yang tepat sama dengan sisa tetap diterima. (A2, A3, A7)
Ditolak (duplikasi) jika kode, setelah trim dan huruf besar, sama dengan kode yang sudah punya reservasi aktif. Contohnya ' p001 ' dianggap sama dengan P001. (A4, A5, A7)
Pertanyaan klarifikasi, dampak, dan asumsi kerja
#	Pertanyaan	Dampak ke testing	Asumsi kerja
K1	Jika satu input melanggar beberapa aturan sekaligus (misalnya jumlah 6 saat sisa 2), pesan mana yang harus tampil? Bagaimana urutan validasinya? (A1, A3, A5)	Expected message untuk case kombinasi seperti TC10 tidak bisa dipastikan. Penilaian "sesuai/tidak" jadi rawan salah tafsir.	Untuk case kombinasi, yang diverifikasi adalah hasil penolakannya: tidak ada record baru dan sisa tetap. Teks pesan dicatat apa adanya dan tidak dijadikan kriteria utama sampai urutan validasi dikonfirmasi.
K2	Seberapa luas cakupan normalisasi kode? Apakah hanya spasi awal/akhir dan huruf besar/kecil, atau juga spasi di tengah dan karakter lain? Dalam bentuk apa kode disimpan di record? (A4)	Menentukan input mana yang dianggap setara, dan apakah kolom kode di record boleh berbeda bentuk dari input.	Normalisasi = trim spasi awal/akhir + huruf besar, sesuai pola di CH01. Kasus spasi di tengah tidak diuji dan dicatat sebagai gap. Bentuk kode yang tersimpan tidak dijadikan expected kecuali RQ menyebutkannya.

Di luar scope (ditandai, tidak ditunda):

Teks pesan di O01 ("1 sampai 4") perlu dibandingkan dengan rentang jumlah di RQ asli.
Perilaku reservasi berstatus non-aktif atau dibatalkan terhadap sisa kursi dan cek duplikasi tidak terlihat di packet.
Bagian 2 — 10 Test Case

Langkah umum (L0), dipakai semua case: reset ke fixture yang disebut, buka formulir WS-A, isi input persis seperti tertulis (tanda kutip hanya penanda batas string), klik Daftar satu kali, lalu catat pesan, indikator sisa kursi, dan daftar record aktif. Setiap case dimulai dari reset sendiri sehingga saling independen.

ID	Aturan / RQ	Jenis / Tujuan	Fixture & Input	Langkah	Hasil yang diharapkan	Status
TC01	A1, A6	Positif; boundary jumlah = 1 (batas bawah valid)	FX-A; kode P002, jumlah 1	L0	Konfirmasi berhasil (ID baru, 1 kursi). Record aktif baru P002 jumlah 1. Sisa 7.	Belum dijalankan
TC02	A1, A6	Positif; boundary jumlah = 5 (batas atas valid)	FX-A; kode P002, jumlah 5	L0	Konfirmasi berhasil (ID baru, 5 kursi). Record aktif baru P002 jumlah 5. Sisa 3.	Belum dijalankan
TC03	A1, A7	Negatif; boundary jumlah = 0	FX-A; kode P002, jumlah 0	L0	Ditolak dengan pesan rentang jumlah. Tidak ada record aktif. Sisa 8.	Belum dijalankan
TC04	A1, A7	Negatif; boundary jumlah = 6	FX-A; kode P002, jumlah 6	L0	Ditolak dengan pesan rentang jumlah. Tidak ada record aktif. Sisa 8.	Belum dijalankan
TC05	A2, A3, A6	Positif; jumlah tepat sama dengan sisa kursi	FX-C; kode P002, jumlah 2	L0	Konfirmasi berhasil (ID baru, 2 kursi). Record B003, B004, dan record baru P002 jumlah 2. Sisa 0.	Belum dijalankan
TC06	A3, A7	Negatif; jumlah melebihi sisa kursi (jumlah sendiri masih valid)	FX-C; kode P002, jumlah 3	L0	Ditolak karena kursi tidak mencukupi. Record tetap hanya B003 dan B004. Sisa 2.	Belum dijalankan
TC07	A4, A5, A7	Negatif; kode setara setelah normalisasi (spasi + huruf kecil)	FX-B; kode ' p001 ' (1 spasi awal, 1 spasi akhir, huruf p kecil), jumlah 2	L0	Ditolak karena duplikasi. Record tetap hanya B001 (P001, 1). Sisa 7.	Belum dijalankan
TC08	A5, A7	Negatif; duplikasi kode identik (baseline tanpa normalisasi)	FX-B; kode P001, jumlah 1	L0	Ditolak karena duplikasi. Record tetap hanya B001. Sisa 7.	Belum dijalankan
TC09	A2, A5, A6	Positif; kode berbeda tidak dianggap duplikat saat sudah ada record	FX-B; kode P002, jumlah 2	L0	Konfirmasi berhasil (ID baru, 2 kursi). Record B001 dan record baru P002 jumlah 2. Sisa 5.	Belum dijalankan
TC10	A1, A3, A7 (K1)	Negatif; kombinasi jumlah di luar rentang dan melebihi sisa	FX-C; kode P002, jumlah 6	L0	Ditolak. Record tetap hanya B003 dan B004. Sisa 2. Teks pesan dicatat dan menunggu jawaban K1.	Belum dijalankan

Cakupan wajib:

Kebutuhan	Case
Positif (min. 2)	TC01, TC02, TC05, TC09
Negatif (min. 2)	TC03, TC04, TC06, TC07, TC08, TC10
Boundary jumlah 0 / 1 / 5 / 6	TC03 / TC01 / TC02 / TC04
Jumlah tepat sama dengan sisa	TC05
Jumlah melebihi sisa	TC06
Kode setara setelah normalisasi	TC07
Gap penting yang belum tercakup (untuk dirujuk di Bagian 5)
Variasi normalisasi lain: spasi di tengah kode, tab, hanya huruf kecil tanpa spasi, atau hanya spasi tanpa huruf kecil. Ini terkait K2.
Input jumlah tidak valid secara format: kosong, negatif, desimal, atau non-angka. Kode peserta kosong atau hanya spasi juga belum diuji.
Klik ganda / submit bersamaan yang memperebutkan kursi terakhir. Ini relevan karena CH01 menyentuh jalur penyimpanan reservasi.
Reservasi non-aktif atau dibatalkan: pengaruhnya pada perhitungan sisa kursi dan cek duplikasi belum terlihat di packet.
Pemakai lain shared validator: CH01 menyebut shared validator disentuh, tetapi 10 case ini hanya mencakup formulir WS-A.

Kalau RQ01–RQ08 sudah kamu tempel, aku bisa ganti label A1–A7 dengan kode aslinya dan menyesuaikan case yang ternyata tidak didukung requirement.

Requirement dan Aturan Simulasi Requirement adalah acuan hasil yang seharusnya. Observasi hanya perilaku yang tercatat, bukan pengganti requirement. RQ01: Kode peserta Kode wajib diisi. Hapus spasi di awal/akhir, ubah huruf menjadi kapital, lalu validasi: tepat satu huruf A–Z diikuti tiga digit 0–9,

PASTED

sepertinya saya ada beberapa bagian yg blm ke copy untuk soal/instruksinya

Dengan requirement lengkap ini, beberapa bagian draf sebelumnya perlu dikoreksi:

Dua klarifikasi lama sudah terjawab. RQ06 menyatakan urutan validasi untuk kesalahan ganda memang belum ditentukan, dan RQ01 menjelaskan cakupan normalisasi kode. Keduanya kuganti dengan pertanyaan yang benar-benar belum diatur.
TC10 lama (jumlah 6 saat sisa 2) dihapus. Case itu melanggar dua aturan sekaligus, padahal RQ06 meminta tes negatif terisolasi. Penggantinya adalah validasi format kode.
Bentuk kode tersimpan kini masuk expected. RQ01 mewajibkan kode disimpan dalam bentuk normalisasi.
FX-A dan FX-B sudah sesuai dengan yang tertulis di packet.

Berikut versi final Bagian 1 dan 2.

Bagian 1 — Pahami Requirement
Ringkasan alur (maks. 5 poin)
Input kode. Kode wajib diisi. Sistem menghapus spasi awal/akhir dan mengubahnya ke kapital, lalu memvalidasi format: tepat 1 huruf A–Z diikuti 3 digit. Spasi di tengah tidak valid. Kode disimpan dalam bentuk normalisasi. (RQ01)
Input jumlah. Jumlah harus bilangan bulat 1–5, kedua batas termasuk. Kosong, bukan angka, pecahan, 0, negatif, dan nilai di atas 5 ditolak. (RQ02)
Ketersediaan dan duplikasi. Jumlah harus ≤ sisa kursi, dan tepat sama dengan sisa diperbolehkan. Kode normalisasi belum boleh punya reservasi aktif di workshop yang sama, jadi ' p001 ' setara dengan P001. (RQ03, RQ04, RQ08)
Berhasil. Sistem membuat tepat satu record aktif berisi ID unik, workshop, kode normalisasi, dan jumlah. Sisa kursi berkurang sebesar jumlah, dan konfirmasi menyebut ID serta jumlah. (RQ05, RQ08)
Ditolak. Sistem menampilkan pesan yang menjelaskan bidang/alasan. Tidak ada record baru, sisa kursi tetap, dan tidak ada konfirmasi berhasil. Kalimat pesan tidak harus identik. (RQ06)
Pertanyaan klarifikasi, dampak, dan asumsi kerja
#	Pertanyaan	Dampak ke testing	Asumsi kerja
K1	Jika tombol Daftar diklik dua kali dengan cepat dengan input valid, apakah hasil yang diharapkan tetap satu record? (RQ03, RQ05, RQ07)	RQ05 mensyaratkan tepat satu record per permintaan, tetapi perilaku klik ganda tidak diatur. Uji konkurensi juga tidak diwajibkan (RQ07). Tanpa jawaban ini, expected untuk skenario tersebut tidak bisa ditetapkan.	Setiap case memakai satu klik. Klik ganda dicatat sebagai risiko, tidak diuji, dan tidak diklaim hasilnya.
K2	Apakah input Jumlah dengan spasi atau nol di depan (misalnya ' 3 ' atau 05) dianggap bilangan bulat valid? (RQ02)	RQ02 hanya mengatur normalisasi untuk kode, bukan untuk jumlah. Tanpa kepastian ini, expected untuk variasi tersebut ambigu.	Semua case memakai angka sederhana tanpa spasi dan tanpa nol di depan, sesuai arahan RQ02. Variasi tersebut dicatat sebagai gap.

Di luar scope (ditandai, tidak ditunda):

Perubahan/pembatalan reservasi, pembayaran, login, ekspor, notifikasi, konkurensi, dan aksesibilitas menyeluruh tidak termasuk scope. (RQ07)
Urutan validasi untuk input dengan lebih dari satu kesalahan belum ditentukan, sehingga tidak dibuat case kombinasi. (RQ06)
Bagian 2 — 10 Test Case

Langkah umum (L0), dipakai semua case: reset ke fixture yang disebut, buka formulir WS-A, isi Kode peserta dan Jumlah persis seperti tertulis, klik Daftar satu kali, lalu catat pesan, indikator sisa kursi, dan daftar record aktif. Setiap case dimulai dari reset sendiri dan tidak mewarisi state case lain (RQ08).

Konvensi:

Tanda kutip ' ' hanya penanda batas string dan tidak ikut diketik.
"ID baru valid" berarti ID tidak kosong dan berbeda dari ID yang sudah ada di fixture (RQ05).
ID	Requirement	Jenis / Tujuan	Fixture & Input	Langkah	Hasil yang diharapkan	Status
TC01	RQ02, RQ05	Positif; boundary jumlah = 1	FX-A; kode P002, jumlah 1	L0	Konfirmasi berhasil menyebut ID baru valid dan 1 kursi. Ada 1 record aktif: P002, jumlah 1. Sisa 7.	Belum dijalankan
TC02	RQ02, RQ05	Positif; boundary jumlah = 5 (batas atas valid)	FX-A; kode P002, jumlah 5	L0	Konfirmasi berhasil menyebut ID baru valid dan 5 kursi. Ada 1 record aktif: P002, jumlah 5. Sisa 3.	Belum dijalankan
TC03	RQ02, RQ06	Negatif; boundary jumlah = 0	FX-A; kode P002, jumlah 0	L0	Pesan gagal terkait bidang Jumlah. Tidak ada konfirmasi. Record tetap kosong. Sisa 8.	Belum dijalankan
TC04	RQ02, RQ06	Negatif; boundary jumlah = 6 (6 ≤ sisa 8, jadi kapasitas tidak ikut terlanggar)	FX-A; kode P002, jumlah 6	L0	Pesan gagal terkait bidang Jumlah. Tidak ada konfirmasi. Record tetap kosong. Sisa 8.	Belum dijalankan
TC05	RQ03, RQ05, RQ08	Positif; jumlah tepat sama dengan sisa kursi	FX-C; kode P002, jumlah 2	L0	Konfirmasi berhasil menyebut ID baru valid dan 2 kursi. Record: B003, B004, dan record baru P002 jumlah 2. Sisa 0.	Belum dijalankan
TC06	RQ03, RQ06	Negatif; jumlah melebihi sisa kursi (jumlah 3 sendiri valid)	FX-C; kode P002, jumlah 3	L0	Pesan gagal terkait kursi tidak mencukupi. Tidak ada konfirmasi. Record tetap B003 dan B004. Sisa 2, tidak negatif.	Belum dijalankan
TC07	RQ01, RQ04, RQ06	Negatif; kode setara setelah normalisasi (spasi awal/akhir + huruf kecil)	FX-B; kode ' p001 ' (1 spasi awal, 1 spasi akhir, huruf p kecil), jumlah 2	L0	Pesan gagal terkait duplikasi kode. Tidak ada konfirmasi. Record tetap hanya B001 (P001, 1). Sisa 7.	Belum dijalankan
TC08	RQ01, RQ05	Positif; kode baru dinormalisasi lalu disimpan dalam bentuk kapital	FX-A; kode ' p002 ' (1 spasi awal, 1 spasi akhir, huruf p kecil), jumlah 1	L0	Konfirmasi berhasil menyebut ID baru valid dan 1 kursi. Ada 1 record aktif dengan kode tersimpan P002 (bukan p002 atau ' p002 '), jumlah 1. Sisa 7.	Belum dijalankan
TC09	RQ04, RQ05, RQ08	Positif; kode berbeda tidak dianggap duplikat saat sudah ada record aktif	FX-B; kode P002, jumlah 2	L0	Konfirmasi berhasil menyebut ID baru valid dan 2 kursi. Record: B001 dan record baru P002 jumlah 2. Sisa 5.	Belum dijalankan
TC10	RQ01, RQ06	Negatif; format kode tidak valid karena spasi di tengah tidak dihapus	FX-A; kode 'P 002' (1 spasi di antara P dan 002), jumlah 1	L0	Pesan gagal terkait bidang Kode peserta. Tidak ada konfirmasi. Record tetap kosong. Sisa 8.	Belum dijalankan
Peta cakupan wajib
Kebutuhan	Case
Positif (min. 2)	TC01, TC02, TC05, TC08, TC09
Negatif (min. 2)	TC03, TC04, TC06, TC07, TC10
Boundary jumlah 0 / 1 / 5 / 6	TC03 / TC01 / TC02 / TC04
Jumlah tepat sama dengan sisa	TC05
Jumlah melebihi sisa	TC06
Kode setara setelah normalisasi	TC07 (duplikat), TC08 (disimpan ternormalisasi)
Gap penting yang belum tercakup (untuk dirujuk di Bagian 5)
Input jumlah lain yang ditolak RQ02 belum diuji: kosong, bukan angka, pecahan, dan negatif. Variasi pada K2 juga belum diuji.
Validasi kode lain dari RQ01 belum diuji: kode kosong atau hanya spasi, dan format salah seperti P02, PP02, atau 1234.
Duplikasi kode identik tanpa variasi (P001 di FX-B) tidak diuji terpisah. Saat ini duplikasi hanya diuji lewat varian normalisasi di TC07.
Klik ganda dan konkurensi saat memperebutkan sisa kursi terakhir belum diuji. Ini terkait K1 dan RQ07, dan relevan karena CH01 menyentuh jalur penyimpanan reservasi.
Pemakai lain shared validator yang disentuh CH01 berada di luar formulir WS-A, sehingga tidak tercakup oleh 10 case ini.
Input dengan kesalahan ganda tidak diuji karena urutan validasinya belum ditentukan (RQ06).

Kalau sudah oke, kita bisa lanjut ke Bagian 3. Sebagai bekal, TC02 dan TC07/TC08 sudah disiapkan sebagai kandidat retest untuk penyimpangan di O01 dan O02.

Oke, Bagian 1 dan 2 gue terima, lanjut Bagian 3 dan 4.

Bagian 3:
a) Bandingkan O01, O02, O03 dengan requirement satu per satu. Untuk tiap observasi beri verdict (sesuai / penyimpangan / belum cukup bukti), dengan alasan singkat yang mengutip kode requirement (RQ) dan data rekaman (pesan, sisa kursi, record) yang jadi dasar. Ingat pesan error tidak otomatis berarti bug, bandingkan dengan requirement.
b) Tulis dua bug report terpisah dari penyimpangan yang ada. Jangan memecah satu rangkaian gejala menjadi banyak bug. Tiap bug report memuat: kode bug, judul, build/lingkungan (QA-rc1, desktop, Chromium 128.0, 1366x768), prasyarat/fixture, input persis termasuk spasi, langkah reproduksi, expected vs actual, requirement/bukti, dampak, dan batas reproduksi.
c) Sumber harus ditulis "berdasarkan rekaman packet", bukan pengujian gue sendiri. Jangan klaim mereproduksi, jangan klaim frekuensi, jangan pastikan akar sebab (hipotesis boleh, ditandai sebagai dugaan).
d) Hubungkan bug dengan test case yang relevan (TC01-TC10) sebagai kandidat retest.

Bagian 4:
Untuk tiap bug, usulkan severity dan priority sementara secara terpisah memakai skala R03 dan R04. Jelaskan dampak ke fungsi/data, urutan penanganan, dan satu informasi tambahan yang bisa mengubah priority (sesuai R05). Jangan mengarang jumlah pengguna, insiden produksi, atau workaround. Format: dua baris triage, bukan incident report atau keputusan rilis final. Beri catatan bahwa QA hanya memberi rekomendasi dan product/engineering yang memutuskan.

Bagian 3 — Evaluasi Observasi dan Bug Report
a) Verdict observasi

Semua observasi dinilai berdasarkan rekaman packet (R01, build QA-rc1). Setiap observasi adalah satu percobaan setelah reset fixture (R02).

Obs	Fixture & input	Expected menurut requirement	Actual dalam rekaman	Verdict	Alasan singkat
O01	FX-A; P002, jumlah 5	Diterima. Jumlah 5 adalah batas atas valid (RQ02), dan 5 ≤ sisa 8 (RQ03). Kode valid dan belum terdaftar (RQ01, RQ04). Hasilnya: 1 record aktif P002 jumlah 5, sisa 3, konfirmasi menyebut ID dan jumlah (RQ05).	Pesan "Jumlah hanya boleh 1 sampai 4.", tanpa konfirmasi, sisa 8, record kosong.	Penyimpangan	Semua syarat lolos, tetapi permintaan ditolak. Pesannya menyatakan batas 1–4, padahal RQ02 menetapkan 1–5 dengan kedua batas termasuk. Perilaku penolakannya sendiri konsisten dengan RQ06 (tidak ada record, sisa tetap), tetapi penolakan itu tidak seharusnya terjadi.
O02	FX-B; ' p001 ' (1 spasi awal, 1 spasi akhir, p kecil), jumlah 2	Ditolak. Setelah normalisasi (RQ01), input menjadi P001, yang sudah punya reservasi aktif B001 (RQ04). Tidak ada record baru, sisa tetap 7, tanpa konfirmasi (RQ06).	Pesan "Reservasi B002 berhasil, 2 kursi.", konfirmasi tampil, sisa 5. Record: B001 (P001, 1) dan B002 (p001, 2).	Penyimpangan	Kode setara lolos cek duplikasi (RQ04). Record kedua dibuat dan sisa berkurang 2, padahal seharusnya tidak berubah (RQ06). Kode juga tersimpan dalam huruf kecil, bukan bentuk normalisasi (RQ01). Gejala-gejala ini berasal dari satu permintaan yang sama.
O03	FX-C; P002, jumlah 3	Ditolak. Jumlah 3 valid (RQ02), tetapi melebihi sisa 2 (RQ03). Tidak ada record baru, sisa tetap 2, pesan menjelaskan alasan (RQ06).	Pesan "Kursi tidak mencukupi, tersisa 2.", tanpa konfirmasi, sisa 2. Record tetap B003 dan B004.	Sesuai	Penolakan sesuai RQ03. Record dan sisa tidak berubah, dan pesan menjelaskan alasan (RQ06). Adanya pesan error di sini bukan bug. Catatan: ini hanya satu percobaan, jadi verdict ini tidak menjamin perilaku pada sisa kursi lain.
b) Bug report
BUG-01 — Jumlah 5 (batas atas valid) ditolak dengan pesan batas 1–4
Bidang	Isi
Sumber	Berdasarkan rekaman packet O01. Bukan hasil pengujian sendiri.
Build / lingkungan	QA-rc1, desktop, Chromium 128.0, viewport 1366×768 (R01). Data sintetis.
Prasyarat / fixture	FX-A: workshop WS-A, kapasitas 8, sisa 8, tidak ada record aktif.
Input persis	Kode peserta: P002 (tanpa spasi). Jumlah: 5.
Langkah reproduksi	1. Reset ke FX-A, lalu buka formulir WS-A. 2. Isi Kode peserta P002 dan Jumlah 5. 3. Klik Daftar satu kali. 4. Catat pesan, sisa kursi, dan record aktif.
Expected	Konfirmasi berhasil menyebut ID baru (tidak kosong) dan 5 kursi. Ada 1 record aktif P002 jumlah 5. Sisa 3.
Actual (rekaman)	Pesan "Jumlah hanya boleh 1 sampai 4.". Konfirmasi: tidak. Sisa 8. Record aktif kosong.
Requirement / bukti	RQ02 (rentang 1–5, kedua batas termasuk), RQ03, RQ05. Bukti: rekaman O01.
Dampak	Reservasi sah dengan jumlah 5 tidak dapat dibuat. Kegagalannya aman: tidak ada record salah dan sisa kursi tidak berubah. Pesan kepada pengguna menyatakan batas yang bertentangan dengan requirement.
Batas reproduksi	Hanya satu percobaan dalam packet, tanpa retest. Belum ada bukti apakah jumlah 1–4 diterima, atau apakah nilai lain ikut terdampak. Akar sebab tidak tersedia. Dugaan: batas atas di validator jumlah memakai nilai 4 atau perbandingan eksklusif (< 5).
Kandidat retest	TC02 (utama, input identik dengan O01). TC01 dan TC04 untuk memastikan batas bawah valid dan batas atas tidak valid tetap benar.
BUG-02 — Kode setara normalisasi lolos cek duplikasi; record ganda dibuat dan kode tersimpan tidak ternormalisasi
Bidang	Isi
Sumber	Berdasarkan rekaman packet O02. Bukan hasil pengujian sendiri.
Build / lingkungan	QA-rc1, desktop, Chromium 128.0, viewport 1366×768 (R01). Data sintetis.
Prasyarat / fixture	FX-B: workshop WS-A, kapasitas 8, sisa 7. Record aktif B001, kode P001, jumlah 1.
Input persis	Kode peserta: ' p001 ' (1 spasi di awal, 1 spasi di akhir, huruf p kecil; tanda kutip tidak diketik). Jumlah: 2.
Langkah reproduksi	1. Reset ke FX-B, lalu buka formulir WS-A. 2. Isi Kode peserta dengan string di atas dan Jumlah 2. 3. Klik Daftar satu kali. 4. Catat pesan, sisa kursi, dan record aktif.
Expected	Ditolak dengan pesan terkait duplikasi kode. Tidak ada konfirmasi berhasil. Record tetap hanya B001 (P001, 1). Sisa 7.
Actual (rekaman)	Pesan "Reservasi B002 berhasil, 2 kursi.". Konfirmasi: ya. Sisa 5. Record: B001 (P001, 1) dan B002 (p001, 2).
Requirement / bukti	RQ01 (normalisasi trim + kapital, simpan bentuk normalisasi), RQ04 (satu reservasi aktif per kode normalisasi per workshop), RQ06 (penolakan tidak boleh menambah record atau mengurangi sisa), RQ08 (sisa dihitung dari record aktif). Bukti: rekaman O02.
Dampak	Satu peserta tercatat punya dua reservasi aktif. Hal ini melanggar aturan pencegahan pendaftaran ganda (R05). Kapasitas ikut terpakai 2 kursi oleh reservasi yang seharusnya tidak ada, sehingga sisa kursi menjadi lebih kecil dari seharusnya. Selain itu, data kode tersimpan tidak konsisten (p001 vs P001), yang dapat memengaruhi cek duplikasi berikutnya.
Batas reproduksi	Hanya satu percobaan dalam packet, tanpa retest. Input menggabungkan dua variasi (spasi dan huruf kecil), jadi belum diketahui variasi mana yang memicu masalah. Belum ada bukti tentang duplikat identik P001 tanpa variasi. Tampilan record p001 tidak memastikan apakah spasi ikut tersimpan. Akar sebab tidak tersedia. Dugaan: normalisasi tidak dijalankan, atau hanya sebagian, sebelum cek duplikasi dan penyimpanan. CH01 menyebut area yang sama, tetapi itu usulan patch, bukan konfirmasi penyebab.
Kandidat retest	TC07 (utama, input identik dengan O02: penolakan duplikat, record dan sisa tetap). TC08 untuk gejala penyimpanan, karena di TC07 seharusnya tidak ada record baru sehingga bentuk kode tersimpan tidak bisa diperiksa di sana.

Alasan tidak dipecah: semua gejala di O02 (lolos duplikasi, record bertambah, sisa berkurang, kode tidak kapital) muncul dari satu permintaan yang sama dan mengarah ke satu rangkaian penanganan normalisasi kode. Karena itu semuanya dilaporkan sebagai satu bug. O03 tidak dilaporkan karena sesuai requirement.

Bagian 4 — Severity dan Priority (sementara)
Bug	Severity (R03)	Priority (R04)	Dampak fungsi/data	Urutan penanganan	Informasi yang dapat mengubah priority
BUG-02	S2 (mayor). Aturan bisnis penting (RQ04) salah pada kondisi input tertentu. Belum memenuhi S1 karena tidak ada bukti alur utama gagal secara luas atau data hilang.	P1. Harus selesai sebelum rilis. Produk wajib mencegah pendaftaran ganda dan menjaga kapasitas (R05). Rilis belum disetujui, jadi belum ada risiko kritis aktif yang memenuhi P0.	Membuat record ganda yang tidak sah, mengurangi sisa kursi secara keliru, dan menyimpan kode tidak ternormalisasi. Kesalahan menetap di data dan dapat menghalangi peserta lain.	Pertama. Kegagalannya merusak state (record dan kapasitas), sedangkan BUG-01 gagal dengan aman.	Jika QA-rc1 ternyata sudah dipakai untuk pendaftaran di luar lingkungan QA, sehingga data ganda sudah terbentuk, risiko menjadi aktif dan priority layak naik ke P0.
BUG-01	S2 (mayor). Aturan rentang jumlah (RQ02) salah pada nilai batas 5. Data tidak rusak karena penolakan tidak mengubah record atau sisa.	P1. Harus selesai sebelum rilis karena melanggar requirement eksplisit. Menurut requirement, memecah 5 kursi menjadi dua reservasi juga bukan jalan keluar karena dilarang RQ04. Workaround terverifikasi juga tidak tersedia (R05).	Reservasi sah dengan jumlah 5 tidak dapat dibuat. Pesan menampilkan batas yang salah. Data tetap konsisten.	Kedua. Dampaknya terbatas pada penolakan permintaan valid, tanpa kerusakan data.	Jika hasil TC01, atau nilai jumlah 1–4 lain, ternyata juga ditolak, alur utama tidak dapat dipakai secara luas. Severity layak naik ke S1 dan priority ditinjau ulang.

Catatan: severity dan priority di atas adalah rekomendasi sementara QA berdasarkan rekaman packet dan skala latihan R03/R04. Ini bukan keputusan rilis. Penetapan akhir dan keputusan rilis berada di tangan product/engineering (R04). Tidak ada data frekuensi, jumlah pengguna, insiden produksi, atau workaround terverifikasi yang dipakai sebagai dasar (R05).

Kalau sudah oke, lanjut ke Bagian 5 (retest dan regression berdasarkan CH01) dan Bagian 6 (evaluasi saran AI).

Sebelum lanjut, saya mau cek ulang beberapa klaim di Bagian 3 dan 4 terhadap rekaman packet.

Pisahkan mana yang terbukti langsung dari rekaman O01/O02 dan mana yang hanya inferensi atau dugaan. Khusus cek tiga kalimat ini: (a) "memecah 5 kursi menjadi dua reservasi bukan jalan keluar" di BUG-01, (b) "dapat menghalangi peserta lain" dan "dapat memengaruhi cek duplikasi berikutnya" di BUG-02, (c) "mengarah ke satu rangkaian penanganan normalisasi kode" di alasan tidak dipecah.
Untuk O02, apakah memang pantas dijadikan satu bug mengingat input menggabungkan dua variasi (spasi dan huruf kecil) dan packet tidak menunjukkan variasi mana yang memicu? Jelaskan dengan bukti rekaman, lalu tulis ulang alasan tidak dipecah supaya tidak mengklaim akar sebab.
Tulis ulang kalimat yang melewati bukti jadi versi yang hanya berdasarkan rekaman, atau tandai jelas sebagai dugaan. Kalau ada koreksi lain yang menurut lo perlu, sebutkan juga.

Format: tabel klaim, status (terbukti/dugaan/di luar bukti), dan perbaikan kalimat.

Audit Klaim Bagian 3 & 4 terhadap Rekaman Packet
1. Tiga klaim yang diminta dicek
#	Lokasi	Klaim asli	Status	Dasar	Perbaikan kalimat
a	BUG-01, Bagian 4 (priority)	"Memecah 5 kursi menjadi dua reservasi juga bukan jalan keluar karena dilarang RQ04"	Di luar bukti	O01 tidak merekam percobaan memecah reservasi. Kalimat ini adalah penalaran dari RQ04, bukan observasi. Isinya juga bertentangan dengan BUG-02: rekaman O02 justru memperlihatkan kode setara bisa mendapat reservasi kedua, jadi perilaku aplikasi tidak bisa disimpulkan dari RQ04 saja. Analisis workaround juga tidak diminta.	"Tidak tersedia workaround yang sudah diverifikasi (R05)."
b1	BUG-02, Dampak	"Dapat menghalangi peserta lain"	Dugaan	Yang terbukti hanya sisa kursi turun dari 7 ke 5 akibat record B002. Rekaman O02 tidak memperlihatkan permintaan peserta lain yang ditolak. Dengan sisa 5, belum ada yang terhalang dalam rekaman.	"Sisa kursi berkurang 2 (7 → 5) akibat record yang menurut RQ04/RQ06 seharusnya tidak dibuat. Dugaan: jika kursi mendekati habis, hal ini dapat mengurangi kursi bagi peserta lain; belum ada bukti dalam packet."
b2	BUG-02, Dampak	"Dapat memengaruhi cek duplikasi berikutnya"	Di luar bukti	Tidak ada permintaan lanjutan setelah O02 dalam packet, dan setiap observasi dimulai dari reset fixture (RQ08).	Hapus, atau tulis sebagai pertanyaan terbuka: "Pengaruh record berkode p001 terhadap permintaan berikutnya tidak terekam dalam packet."
c	Alasan tidak dipecah	"Mengarah ke satu rangkaian penanganan normalisasi kode"	Dugaan (klaim akar sebab)	Packet menyatakan mekanisme implementasi dan urutan validasi tidak tersedia (batas bukti O02, R02). CH01 hanya usulan patch, bukan konfirmasi penyebab.	Diganti dengan alasan berbasis gejala. Lihat bagian 2 di bawah.
2. Apakah O02 pantas jadi satu bug?

Ya, tetap satu bug. Alasannya bukan dugaan penyebab yang sama, melainkan karena semua gejala yang terekam bergantung pada satu kejadian: permintaan diterima, padahal seharusnya ditolak.

Gejala di rekaman O02	Hubungannya dengan kejadian "permintaan diterima"
Pesan "Reservasi B002 berhasil, 2 kursi." dan konfirmasi: ya	Keluaran langsung saat permintaan diterima (RQ05).
Record B002 bertambah	Keluaran langsung saat permintaan diterima (RQ05).
Sisa 7 → 5	Konsisten dengan RQ08 terhadap record yang ada (8 − 1 − 2 = 5). Perhitungan sisa kursi sendiri tidak terlihat salah; yang salah adalah record yang tidak seharusnya ada.
Kode record ditampilkan p001	Atribut dari record B002. Record ini hanya ada karena permintaan diterima.

Mengapa gejala kode p001 tidak dipisah menjadi bug kedua: satu-satunya bukti bentuk kode tersimpan adalah record B002, yang menurut requirement seharusnya tidak pernah dibuat. Packet tidak punya rekaman reservasi baru yang sah dengan input huruf kecil atau berspasi, misalnya ' p002 ' di FX-A. Tanpa bukti itu, bug "kode tidak dinormalisasi saat disimpan" tidak bisa didukung oleh observasi tersendiri. Hal ini dicatat sebagai pertanyaan retest (TC08), bukan bug baru.

Soal dua variasi (spasi dan huruf kecil): ini menyangkut kondisi pemicu, bukan jumlah cacat. Packet tidak menunjukkan apakah spasi saja atau huruf kecil saja sudah cukup memicu. Ketidakpastian ini dimasukkan ke batas reproduksi. Satu-satunya yang terlihat adalah huruf p tetap kecil di record. Apakah spasi awal/akhir ikut tersimpan tidak bisa dipastikan dari tampilan daftar record.

Alasan tidak dipecah (versi revisi)

Semua gejala O02 (konfirmasi berhasil, record B002, sisa turun ke 5, kode record p001) muncul dari satu input dan satu klik, dan semuanya merupakan akibat dari permintaan yang diterima padahal menurut RQ04/RQ06 seharusnya ditolak. Kode p001 hanya teramati pada record yang seharusnya tidak ada, sehingga tidak ada bukti terpisah untuk melaporkannya sebagai bug sendiri. Packet tidak menunjukkan variasi input mana (spasi atau huruf kecil) yang memicu, dan hal ini dicatat sebagai batas reproduksi, bukan dasar pemecahan bug. Akar sebab tidak tersedia.

3. Koreksi lain yang perlu
Lokasi	Klaim asli	Status	Masalah	Perbaikan kalimat
Judul BUG-02	"Kode setara normalisasi lolos cek duplikasi"	Melewati bukti	Kata "lolos cek duplikasi" mengasumsikan pemeriksaan duplikasi dijalankan. Rekaman hanya menunjukkan hasilnya.	"Input kode ' p001 ' diterima sebagai reservasi baru meski P001 sudah aktif; record tercatat dengan kode p001"
BUG-02, Dampak	"Satu peserta tercatat punya dua reservasi aktif"	Inferensi dari requirement	Rekaman menunjukkan dua record dengan kode berbeda bentuk. Kesimpulan bahwa keduanya peserta yang sama berasal dari aturan RQ01/RQ04.	"Terdapat dua record aktif dengan kode yang setara menurut RQ01 (P001 dan p001), yang melanggar RQ04."
Bagian 4, BUG-02	"Kesalahan menetap di data"	Di luar bukti	Persistensi setelah reload atau di sesi lain tidak terekam. Yang terekam hanya daftar record setelah klik.	"Record tambahan tampil di daftar record aktif dan indikator sisa ikut berkurang dalam rekaman."
BUG-01, Dampak	"Reservasi sah dengan jumlah 5 tidak dapat dibuat"	Generalisasi	Kalimat ini terdengar berlaku umum, padahal buktinya satu percobaan (R02).	"Dalam rekaman O01, permintaan sah dengan jumlah 5 ditolak."
BUG-01, Dampak	"Kegagalannya aman"	Terbukti, perlu dibatasi	Benar untuk percobaan O01 saja.	"Pada O01, penolakan tidak menambah record dan sisa tetap 8."
Bagian 4, BUG-02	"Rilis belum disetujui, jadi belum ada risiko kritis aktif yang memenuhi P0"	Inferensi dari R05	Penalaran ini sah, tetapi sumbernya perlu disebut agar tidak terbaca sebagai fakta rekaman.	"Berdasarkan R05 (rilis belum disetujui, tidak ada data insiden), belum ada dasar untuk P0."
Bagian 4, urutan	"BUG-01 gagal dengan aman, BUG-02 merusak state"	Terbukti per rekaman, perlu dibatasi	Perbandingan ini sah sebatas O01 vs O02.	Tambahkan "berdasarkan rekaman O01 dan O02".

Klaim yang sudah aman dan tidak perlu diubah:

Ketiga verdict (O01 penyimpangan, O02 penyimpangan, O03 sesuai).
Expected vs actual di kedua bug report.
Dugaan batas < 5 di BUG-01 dan dugaan normalisasi di BUG-02, karena sudah ditandai sebagai dugaan.
Severity S2 dan priority P1 untuk kedua bug. Dasarnya tetap berlaku setelah dampak ditulis ulang: BUG-02 terbukti menambah record tidak sah dan mengurangi sisa, sedangkan BUG-01 terbukti menolak permintaan valid.

Kalau koreksi ini diterima, aku bisa tuliskan ulang BUG-01, BUG-02, dan baris triage dalam versi final yang sudah bersih, lalu lanjut ke Bagian 5 dan 6.

Oke koreksinya gue terima semua. Tolong tulis ulang versi final BUG-01, BUG-02, dan triage di Bagian 4 dengan koreksi itu. Kode 'p001' di record B002 tetap ditulis sebagai bukti langsung dari O02, sedangkan pemicunya (spasi atau huruf kecil) belum diketahui.

Lalu lanjut Bagian 5: pilih 4 case dari 10, yaitu 2 retest dan 2 regression berdasarkan CH01, urut risiko, plus 1 risiko tersisa dan kriteria penerimaan.

Terakhir Bagian 6: evaluasi AI-1 sampai AI-4 dalam tabel (keputusan, alasan, kode requirement/observasi/aturan, koreksi).

Semua status tetap Belum dijalankan, dan jangan klaim patch berhasil.

Bagian 3 — Bug Report (versi final)
BUG-01 — Permintaan jumlah 5 (batas atas valid) ditolak dengan pesan batas 1–4
Bidang	Isi
Sumber	Berdasarkan rekaman packet O01. Bukan hasil pengujian sendiri.
Build / lingkungan	QA-rc1, desktop, Chromium 128.0, viewport 1366×768 (R01). Data sintetis.
Prasyarat / fixture	FX-A: workshop WS-A, kapasitas 8, sisa 8, tidak ada record aktif.
Input persis	Kode peserta: P002 (tanpa spasi). Jumlah: 5.
Langkah reproduksi	1. Reset ke FX-A, lalu buka formulir WS-A. 2. Isi Kode peserta P002 dan Jumlah 5. 3. Klik Daftar satu kali. 4. Catat pesan, sisa kursi, dan record aktif.
Expected	Konfirmasi berhasil menyebut ID baru (tidak kosong, berbeda dari ID fixture) dan 5 kursi. Ada 1 record aktif P002 jumlah 5. Sisa 3.
Actual (rekaman)	Pesan "Jumlah hanya boleh 1 sampai 4.". Konfirmasi: tidak. Sisa 8. Record aktif kosong.
Requirement / bukti	RQ02 (jumlah 1–5, kedua batas termasuk), RQ03 (5 ≤ sisa 8), RQ05. Bukti: rekaman O01.
Dampak	Dalam rekaman O01, permintaan sah dengan jumlah 5 ditolak. Pada O01, penolakan tidak menambah record dan sisa tetap 8. Pesan menyatakan batas 1–4, yang bertentangan dengan RQ02.
Batas reproduksi	Satu percobaan dalam packet, tanpa retest (R02). Belum ada bukti apakah jumlah 1–4 diterima atau nilai lain ikut terdampak. Akar sebab tidak tersedia. Dugaan: batas atas di validator jumlah memakai nilai 4 atau perbandingan eksklusif.
Kandidat retest	TC02 (input identik dengan O01).
BUG-02 — Input kode ' p001 ' diterima sebagai reservasi baru meski P001 sudah aktif; record tercatat dengan kode p001
Bidang	Isi
Sumber	Berdasarkan rekaman packet O02. Bukan hasil pengujian sendiri.
Build / lingkungan	QA-rc1, desktop, Chromium 128.0, viewport 1366×768 (R01). Data sintetis.
Prasyarat / fixture	FX-B: workshop WS-A, kapasitas 8, sisa 7. Record aktif B001, kode P001, jumlah 1.
Input persis	Kode peserta: ' p001 ' (1 spasi di awal, 1 spasi di akhir, huruf p kecil; tanda kutip tidak diketik). Jumlah: 2.
Langkah reproduksi	1. Reset ke FX-B, lalu buka formulir WS-A. 2. Isi Kode peserta dengan string di atas dan Jumlah 2. 3. Klik Daftar satu kali. 4. Catat pesan, sisa kursi, dan record aktif.
Expected	Ditolak dengan pesan terkait duplikasi kode. Tidak ada konfirmasi. Record tetap hanya B001 (P001, 1). Sisa 7.
Actual (rekaman)	Pesan "Reservasi B002 berhasil, 2 kursi.". Konfirmasi: ya. Sisa 5. Record: B001 (P001, 1) dan B002 (p001, 2).
Requirement / bukti	RQ01 (normalisasi trim + kapital, simpan bentuk normalisasi), RQ04 (satu reservasi aktif per kode normalisasi per workshop), RQ06 (penolakan tidak menambah record atau mengurangi sisa). Bukti: rekaman O02. Kode p001 pada record B002 adalah bukti langsung dari rekaman.
Dampak	Dalam rekaman, terdapat dua record aktif dengan kode yang setara menurut RQ01 (P001 dan p001), yang melanggar RQ04. Sisa kursi berkurang 2 (7 → 5) akibat record yang menurut RQ04/RQ06 seharusnya tidak dibuat. Perhitungan sisa konsisten dengan RQ08 terhadap record yang tampil; masalahnya terletak pada record yang tidak sah. Dugaan: jika kursi mendekati habis, hal ini dapat mengurangi kursi bagi peserta lain. Belum ada bukti dalam packet.
Batas reproduksi	Satu percobaan dalam packet, tanpa retest (R02). Input menggabungkan spasi awal/akhir dan huruf kecil, dan pemicunya belum diketahui: packet tidak menunjukkan apakah salah satu variasi saja sudah cukup. Tampilan daftar record tidak memastikan apakah spasi ikut tersimpan. Tidak ada bukti untuk duplikat identik P001 tanpa variasi. Akar sebab tidak tersedia. Dugaan: normalisasi tidak dijalankan, atau hanya sebagian, sebelum pemeriksaan duplikasi dan penyimpanan. CH01 menyebut area yang sama, tetapi itu usulan patch, bukan konfirmasi penyebab.
Alasan tidak dipecah	Semua gejala O02 (konfirmasi berhasil, record B002, sisa turun ke 5, kode record p001) muncul dari satu input dan satu klik. Semuanya merupakan akibat permintaan yang diterima padahal menurut RQ04/RQ06 seharusnya ditolak. Kode p001 hanya teramati pada record yang seharusnya tidak ada, sehingga tidak ada bukti terpisah untuk melaporkannya sebagai bug sendiri. Ketidakpastian variasi pemicu dicatat sebagai batas reproduksi, bukan dasar pemecahan bug.
Kandidat retest	TC07 (input identik dengan O02). Bentuk kode tersimpan pada reservasi baru yang sah diperiksa lewat TC08 (lihat Bagian 5).
Bagian 4 — Triage Severity dan Priority (sementara)
Bug	Severity (R03)	Priority (R04)	Dampak fungsi/data	Urutan	Informasi yang dapat mengubah priority
BUG-02	S2. Aturan bisnis penting (RQ04) salah pada kondisi input tertentu. Tidak ada bukti alur utama gagal secara luas atau kehilangan data serius, jadi belum memenuhi S1.	P1. Produk wajib mencegah pendaftaran ganda dan menjaga kapasitas (R05). Berdasarkan R05, rilis belum disetujui dan tidak ada data insiden, sehingga belum ada dasar untuk P0.	Berdasarkan rekaman O02, record tambahan tampil di daftar record aktif dan indikator sisa ikut berkurang 2.	Pertama. Berdasarkan rekaman O01 dan O02, BUG-02 mengubah record dan sisa kursi, sedangkan BUG-01 tidak.	Jika QA-rc1 ternyata sudah dipakai untuk pendaftaran di luar lingkungan QA, risiko menjadi aktif dan priority layak ditinjau ke P0.
BUG-01	S2. Aturan rentang jumlah (RQ02) salah pada nilai batas 5. Pada O01, record dan sisa tidak berubah.	P1. Melanggar requirement eksplisit dan perlu diselesaikan sebelum rilis. Tidak tersedia workaround yang sudah diverifikasi (R05).	Dalam rekaman O01, permintaan sah dengan jumlah 5 ditolak dengan pesan batas yang salah. Record dan sisa tetap.	Kedua.	Jika hasil TC01, atau nilai jumlah 1–4 lain, ternyata juga ditolak, alur utama tidak dapat dipakai secara luas. Severity layak naik ke S1 dan priority ditinjau ulang.

Catatan: severity dan priority di atas adalah rekomendasi sementara QA berdasarkan rekaman packet dan skala latihan R03/R04, bukan keputusan rilis. Penetapan akhir dan keputusan rilis ada di product/engineering (R04). Tidak ada data frekuensi, jumlah pengguna, insiden produksi, atau workaround terverifikasi yang dipakai sebagai dasar (R05).

Bagian 5 — Retest dan Regression berdasarkan CH01

Area yang disentuh CH01: validasi batas jumlah, normalisasi kode sebelum pemeriksaan duplikasi, shared validator, dan jalur penyimpanan reservasi. Belum ada build baru, hasil retest, atau regression. Semua rencana di bawah Belum dijalankan, dan tidak ada klaim bahwa patch berhasil.

Pembeda retest vs regression:

Retest menjalankan ulang skenario bug yang sama untuk memastikan perbaikan menghasilkan expected sesuai requirement.
Regression memeriksa perilaku lain di area yang ikut diubah patch, yang sebelumnya tidak dilaporkan bermasalah, untuk memastikan perubahan tidak merusaknya.
Empat case, urut berdasarkan risiko

Urutan didasarkan pada akibat bila hasilnya tidak sesuai. Case yang kegagalannya mengubah record atau sisa kursi ditempatkan lebih dulu daripada case yang kegagalannya hanya menolak permintaan.

Urutan	Case	Jenis	Bug / area CH01	Alasan
1	TC07	Retest	BUG-02; normalisasi sebelum cek duplikasi	Input identik dengan O02. Jika masih gagal, record ganda tidak sah dan pengurangan sisa kursi tetap terjadi. Ini bug dengan priority tertinggi di triage.
2	TC08	Regression	Normalisasi + jalur penyimpanan	Perubahan normalisasi dan penyimpanan dipakai oleh setiap reservasi berhasil. Case ini memastikan kode baru yang sah (' p002 ') tetap diterima dan tersimpan sebagai P002 (RQ01, RQ05). Hasilnya juga menjawab pertanyaan bentuk kode tersimpan yang tidak bisa diperiksa lewat TC07.
3	TC04	Regression	Validasi batas jumlah (shared validator)	Patch batas jumlah berisiko melonggarkan batas terlalu jauh. Jika jumlah 6 ikut diterima, akan muncul record dengan jumlah tidak valid dan sisa kursi berkurang (RQ02, RQ06).
4	TC02	Retest	BUG-01; validasi batas jumlah	Input identik dengan O01. Kegagalan pada O01 tidak mengubah record atau sisa, sehingga risikonya lebih rendah dibanding tiga case di atas. Case ini tetap wajib untuk memverifikasi perbaikan BUG-01.
Risiko tersisa yang perlu ditinjau

CH01 menyentuh shared validator, tetapi keempat case hanya mencakup jumlah 5 dan 6 serta satu variasi kode. Validasi lain di area yang sama belum tercakup:

RQ02: jumlah kosong, bukan angka, pecahan, dan negatif.
RQ01: kode kosong, format salah, dan spasi di tengah (TC10).

Pemakai shared validator di luar formulir WS-A juga tidak tercakup. Risiko ini perlu ditinjau owner: apakah diterima, atau perlu tambahan cakupan (misalnya menjalankan TC10, TC03, dan TC09) sebelum keputusan.

Kriteria penerimaan sebelum merekomendasikan penutupan bug atau rilis
Tersedia build baru yang memuat patch CH01, dengan identitas build tercatat dan berbeda dari QA-rc1.
Keempat case dijalankan dari reset fixture masing-masing (RQ08). Pesan, record aktif, dan sisa kursi dicatat sebagai bukti.
TC07 dan TC02 menghasilkan expected sesuai RQ. Baru setelah itu QA dapat merekomendasikan penutupan BUG-02 dan BUG-01.
TC08 dan TC04 menghasilkan expected sesuai RQ. Jika tidak, dibuat bug report baru dan rekomendasi penutupan atau rilis ditahan.
Risiko tersisa terkait shared validator sudah ditinjau dan diputuskan oleh owner.
QA hanya menyampaikan rekomendasi beserta bukti. Keputusan penutupan bug dan rilis ditetapkan oleh product/engineering (R04).
Bagian 6 — Evaluasi Saran AI
Klaim	Keputusan	Alasan	Kode acuan	Koreksi yang lebih tepat
AI-1: Jika jumlah 1 dan 5 sudah diuji, seluruh validasi jumlah, kapasitas, dan duplikasi sudah tercakup; tes negatif tidak diperlukan.	Tidak setuju	Jumlah 1 dan 5 hanya menguji sisi valid dari batas RQ02. Sisi tidak valid (0, 6, kosong, bukan angka, pecahan, negatif), batas kapasitas, dan duplikasi diatur oleh requirement lain dan hanya bisa diverifikasi lewat tes negatif. Rekaman O02 menunjukkan penyimpangan justru pada skenario duplikasi, yang tidak tersentuh oleh uji jumlah 1 dan 5.	RQ02, RQ03, RQ04, RQ06; O02	Uji kedua sisi boundary (0/1/5/6), jumlah tepat sama dan melebihi sisa, serta duplikasi termasuk kode setara normalisasi. Tes negatif dibuat terisolasi sesuai RQ06 (TC03, TC04, TC06, TC07, TC10).
AI-2: O01 pasti Severity S1 dan Priority P0 karena ada pesan error. Severity otomatis menentukan priority.	Tidak setuju	Pesan error tidak otomatis berarti bug: O03 juga menampilkan pesan error dan dinilai sesuai. O01 dinilai penyimpangan karena bertentangan dengan RQ02, bukan karena ada pesan error. Rekaman O01 tidak menunjukkan alur utama gagal secara luas atau kehilangan data, jadi kriteria S1 tidak terpenuhi. Bukti juga hanya satu percobaan, sehingga kata "pasti" tidak berdasar. Severity dan priority adalah ukuran berbeda yang tidak harus bernomor sama.	R03, R04, R05, R02; O01, O03; RQ02	Usulan sementara: BUG-01 S2/P1, dengan alasan dan informasi yang dapat mengubah priority. Keputusan akhir ada di product/engineering.
AI-3: Pengembang sudah mengusulkan patch CH01, jadi dua bug dapat langsung ditutup tanpa retest dan regression.	Tidak setuju	CH01 hanya usulan patch. Belum ada build baru, hasil retest, atau regression, dan CH01 sendiri melarang menyatakan patch berhasil atau rilis aman. Patch juga menyentuh shared validator dan jalur penyimpanan, sehingga regression diperlukan.	CH01, R02, R04	Jalankan retest (TC07, TC02) dan regression (TC08, TC04) pada build baru, lalu penuhi kriteria penerimaan di Bagian 5 sebelum QA merekomendasikan penutupan kepada owner.
AI-4: AI memperkirakan semua test case akan lolos, sehingga statusnya boleh ditulis Pass meskipun belum ada eksekusi.	Tidak setuju	Status hanya boleh berasal dari eksekusi yang terekam. Perkiraan bukan bukti, dan R02 melarang menambah hasil pass/fail. Perkiraan tersebut juga bertentangan dengan rekaman packet: O01 dan O02 memperlihatkan penyimpangan pada skenario yang setara dengan TC02 dan TC07.	R02; O01, O02	Semua test case tetap berstatus Belum dijalankan sampai dieksekusi pada build yang teridentifikasi, dengan bukti pesan, record, dan sisa kursi tercatat.

Oke, sekarang gabungkan semua jadi satu README.md final dengan 6 bagian sesuai instruksi (Bagian 1 sampai 6), plus deklarasi penggunaan AI di bagian akhir dan catatan bagian yang belum selesai (kalau ada). Tabel 10 test case boleh langsung di README. Pakai versi final terbaru untuk Bagian 3 sampai 6.

README.md final sudah jadi, berisi enam bagian, deklarasi penggunaan AI, dan catatan bagian yang belum selesai. Bagian 3–6 memakai versi terbaru yang sudah dikoreksi.

Sebelum di-push, ada dua hal yang perlu kamu lengkapi:

AI-CHAT.md: README sudah menautkan ke file ini, jadi tambahkan percakapan ini sebagai AI-CHAT.md di root repository.
Deklarasi AI: periksa lagi apakah deskripsi peran kamu sudah sesuai dengan yang sebenarnya kamu lakukan. Tambahkan nama atau identitas peserta kalau panitia memintanya.
