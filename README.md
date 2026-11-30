# Layar Masjid (versi sendiri) — v1.1

Layar TV/HP masjid: jam, tanggal Masehi + Hijriyah, jadwal sholat offline, hitung mundur sholat/iqamah,
teks berjalan, latar foto, dan slide informasi bergantian.

## Yang baru di v1.1
- **Cadangan & pulihkan pengaturan** (Pengaturan → 11. Perangkat): simpan semua pengaturan ke berkas `.json`
  untuk dipulihkan atau dipindah ke TV lain. PIN Bluetooth dan salinan Sheets tidak ikut dicadangkan.
- **Waktu Ashar mazhab Hanafi** (Pengaturan → 2. Waktu sholat): pilihan Ashar bayangan 2x, bawaan mati (Syafi'i).
- **Versi aplikasi** tampil di kaki halaman Pengaturan, supaya pengurus bisa memastikan TV sudah diperbarui.
- **Unit test** untuk logika murni (15 test) dan **CI Build** otomatis (lihat "Build" di bawah).
- Perbaikan: proyek aslinya tidak bisa dikompilasi dengan Kotlin 1.9.24 (`Agenda.kt`); jam kajian bukan jam
  ("Ba'da Maghrib") tidak lagi tampil aneh; nomor rekening Sheets bertitik/berspasi dibersihkan.
  Selengkapnya: `CHANGELOG-v1.1.md`.

## Build
Buka folder ini di Android Studio, atau unggah zip-nya ke GitHub (lihat workflow `.github/workflows/build.yml`).
Setiap push ke `main` menjalankan unit test lalu build APK debug (APK ada di Artifacts).
Di komputer sendiri: `./gradlew testDebugUnitTest` untuk test, `./gradlew assembleDebug` untuk APK
(pengunduhan Gradle pertama kali butuh internet).

## Pengaturan (tekan tombol Menu di remote, atau tahan tombol OK 2 detik, atau sentuh layar)
Menu Pengaturan dibuat ringkas: 11 bagian bernomor yang bisa dibuka/ditutup dengan mengetuk judulnya (awalnya tertutup). Urutannya dari yang paling sering diubah pengurus sampai yang jarang disentuh:
1. **Masjid & lokasi** (nama, alamat, kota, lokasi/koordinat)
2. **Waktu sholat** (metode, koreksi menit, imsak, jeda iqamah, koreksi Hijriyah, mode Ramadan)
3. **Pengumuman & Google Sheets** (teks berjalan, link Sheets, nama tab pengumuman/rekening/kajian/imam)
4. **Petugas, infaq & QRIS** (khatib, imam, muadzin; rekening bank; gambar QRIS)
5. **Do'a, ayat & hadis**
6. **Pengingat & ucapan sholat** (pengingat, bip hitung mundur, alarm layar penuh, ucapan "Selamat menunaikan ibadah sholat")
7. **Hening, hari besar & hemat energi** (layar hening, lama hening Jumat, banner hari besar, hitung mundur Ramadan/Idul Fitri, redup malam)
8. **Tampilan & tata letak** (tema, ukuran huruf, orientasi, gaya, jenis jam, Design Mode, salin/tempel kode tata letak, ukuran teks)
9. **Latar belakang & foto**
10. **Warna teks**
11. **Perangkat** (autostart, launcher, Bluetooth, cadangan pengaturan)

Remote Bluetooth memakai nomor dan urutan yang sama.

## Cadangan & pulihkan pengaturan
Pengaturan → **11. Perangkat → Cadangan pengaturan**:
- **Cadangkan pengaturan ke berkas**: menyimpan semua pengaturan layar ini ke satu berkas
  `layar-masjid-pengaturan.json` (nama masjid, lokasi, waktu sholat, tema, warna, tata letak, link Sheets, dll.).
  Cocok sebelum ganti TV/box, atau untuk menyamakan pengaturan beberapa TV masjid.
- **Pulihkan pengaturan dari berkas**: buka berkas cadangan; menu Pengaturan menampilkan ulang isinya.
  Pengaturan yang tidak ada di berkas dibiarkan apa adanya; kunci yang tidak dikenal diabaikan.
- Yang **tidak** ikut dicadangkan: PIN Bluetooth (rahasia — di layar baru PIN dibuat ulang dan HP
  dipasangkan lagi seperti pertama kali), salinan terakhir Google Sheets (akan tersinkron lagi sendiri),
  foto latar dan gambar QRIS (itu berkas, bukan pengaturan).

- Lokasi otomatis atau koordinat manual; metode hitung (Kemenag, MWL, Mesir, ISNA, Umm al-Qura);
  koreksi menit per waktu sholat; imsak; jeda iqamah; koreksi Hijriyah.
- Waktu Ashar bisa memakai mazhab Hanafi (bayangan 2x, lebih siang) atau Syafi'i (bayangan 1x, bawaan);
  atur di Pengaturan → 2. Waktu sholat, atau dari Remote Bluetooth.
- Mode Ramadan: baris Imsak + hitung mundur imsak/berbuka (otomatis saat bulan Ramadan).
- Ukuran tiap kelompok teks (nama, jam, tanggal, jadwal, judul dan isi kolom, teks berjalan; 50–200%) dan latar kolom informasi (transparan/gelap/hitam).
- Warna teks (utama, sorotan, teks berjalan; pilihan cepat 40 warna atau kode heksadesimal). **Warna teks utama per bagian**: nama masjid, lokasi/alamat, jam, tanggal Masehi, hitung mundur, dan jadwal sholat masing-masing bisa diberi warna sendiri ("Ikut warna umum" = warna teks utama). **Warna per kolom informasi**: kolom Petugas Jumat, Infaq & Sedekah, Do'a, dan Ayat & Hadis masing-masing punya warna judul dan warna isi sendiri (kolom rekening juga warna nomor rekening, kolom do'a juga warna teks Arab). Pilihan "Ikut warna umum" (bawaan) memakai warna teks utama/sorotan. Bisa juga diatur dari Remote Bluetooth (kosongkan = ikut warna umum) dan latar teks berjalan (transparan/gelap/hitam).
- Gaya tata letak (3 pilihan): standar, jam besar + jadwal satu baris tanpa kolom, dan Foto Klasik (bawaan). Gaya lama lainnya sudah dihapus; pengaturan lama yang memakainya otomatis jatuh ke Standar.
- Tema warna (Hijau, Biru, Ungu, Gelap, Tosca, Emas, Coklat, Merah marun, Biru tua, Abu-abu), ukuran huruf, orientasi (mendatar/tegak/otomatis), foto latar (maks. 10).
- **Latar bawaan bertema Islami** (Pengaturan → 9. Latar belakang & foto → "Latar bawaan"): Ka'bah malam, Ka'bah menjelang fajar,
  siluet masjid senja, pola geometris Islami, dan lentera & bulan sabit. Bisa dipilih satu, atau semuanya bergantian
  tiap 10 detik (bawaan). Tiap latar punya versi mendatar (TV) dan tegak yang dipilih otomatis sesuai orientasi layar.
  Jika Anda memilih foto sendiri, foto itulah yang dipakai; latar Islami muncul lagi bila foto dihapus ("Pakai latar bawaan").
  Gambar latar ada di `app/src/main/res/drawable-nodpi/bg_*.jpg` dan bisa diganti dengan nama berkas yang sama.
  Foto latar bisa disesuaikan manual (cara mengisi layar, bawaan **Otomatis** (lihat bagian Foto latar), zoom 100–250%, geser kiri/kanan/atas/bawah) dengan pratinjau di Pengaturan; berlaku untuk semua foto.
- Kolom informasi di bawah jadwal sholat (tampil sekaligus, tidak bergantian): petugas Jumat, rekening bank untuk infaq & sedekah (nama bank, nomor rekening, atas nama; sampai 3 rekening),
  do'a harian lengkap dengan teks Arab, bacaan latin, dan terjemahan (berganti otomatis tiap 1 menit; 32 do'a bawaan, bisa dimatikan di Pengaturan), dan ayat/hadis (berganti tiap 20 detik). Kolom yang belum diisi tidak ditampilkan.
  Layar mendatar: satu baris 4 kolom; layar tegak: 2 x 2.
  Kolom rekening tampil jika kotak "Tampilkan kolom infaq & sedekah" dicentang (bawaan aktif) dan nomor rekening diisi; nomornya ditebalkan dengan warna sorotan.

## Gaya "Foto Klasik" dan Design Mode
Gaya tata letak ke-3 di menu (bawaan): nama masjid, waktu sholat berjalan + jam besar, hitung mundur, tanggal Masehi/Hijriyah,
foto bergantian di kotak bersudut bulat, enam kartu jadwal, dan teks berjalan di bawah. Pojok kanan atas: kota • zona waktu • Online/Offline dan tombol Menu.
Buka **Pengaturan → 8. Tampilan & tata letak → Design Mode** untuk mengatur posisi dan ukuran tiap area (Jam & Kalender, Galeri, Jadwal, Nama Masjid, Running Text)
dengan slider dan pratinjau langsung. Remote TV: ↑/↓ pilih slider, ←/→ ubah nilai (tahan = lebih cepat), Home/End = minimum/maksimum, OK memilih tab.
Perubahan baru tersimpan setelah menekan **Simpan & Tampilkan**; **Reset Layout** mengembalikan ke bawaan. Berlaku di layar mendatar; layar tegak memakai gaya Standar.
Tab **Jadwal** punya slider **Gaya Kartu**: 0 = standar (putih tipis), 1 = **kaca** (kartu jadwal dan panel jam semi-transparan, sudut sangat membulat, garis tipis), 2 = **pipih gelap** (kotak gelap tanpa garis). Nilainya ikut tersimpan di preset dan kode tata letak. Untuk kesan modern, padukan dengan Sudut Membulat galeri 30–40 px dan Jarak Antar Kartu 12–16 px.
Tab terakhir, **Preset & Salin**, untuk menyimpan dan memindahkan tata letak (lihat bagian "Simpan dan salin tata letak").

## Hening, Jumat, hari besar, dan hemat energi
- **Mode hening**: setelah jeda iqamah selesai, layar digelapkan dengan tulisan "SHOLAT ... BERLANGSUNG" dan pesan (bawaan "Luruskan dan rapatkan shaf. Mohon matikan ponsel.", bisa diubah) selama N menit (bawaan 10). Pilih **Tampilan layar hening**: "Gelap + tulisan" atau "Hanya gelap, tanpa tulisan". Sholat Jumat memakai **lama hening Jumat** sendiri (bawaan 20 menit) karena lebih lama.
- **Jumat**: pada hari Jumat, Dzuhur tampil sebagai JUMAT (label besar, kartu jadwal, hitung mundur, daftar jadwal). Di gaya Foto Klasik muncul baris "Jumat berkah" dan nama khatib bila diisi. Tidak ada hitung mundur khutbah.
- **Banner hari besar Islam**: Tahun Baru Islam, Asyura, Maulid, Isra Mikraj, Nisfu Syakban, Awal Ramadan, Nuzulul Quran, Idul Fitri, Arafah, Idul Adha. Tampil di foto galeri (gaya lain: di awal teks berjalan), mulai N hari sebelumnya (bawaan 7). **Hitung mundur Ramadan dan Idul Fitri** ("Menuju Ramadan: 23 hari lagi", "Menuju Idul Fitri: 10 hari lagi") tampil lebih awal, mulai 30 hari sebelumnya (bawaan; bisa 0–60, 0 = mati), lalu menjadi "Besok: ..." dan "Hari ini: ...".
- **Hemat energi malam**: layar diredupkan dari (Isya + 60 menit) sampai (Subuh - 30 menit), kecerahan bawaan 20%. Semua angka bisa diatur.
Semua ada di Pengaturan → "7. Hening, hari besar & hemat energi".

## Kelola dari HP lewat Google Sheets
1. Buat Google Sheets dengan satu tab bernama **Pengumuman**: kolom A, satu pengumuman per baris (baris judul "Pengumuman" boleh ada). Semua baris berjalan berurutan di teks berjalan.
   Untuk rekening infaq & sedekah, tambahkan tab kedua bernama **Rekening**: kolom A = nama bank, B = nomor rekening, C = atas nama, satu rekening per baris (maksimal 4; baris judul "Bank | Nomor Rekening | Atas Nama" boleh ada).
   Agar angka nol di depan nomor rekening tidak hilang, atur kolom B ke **Format → Angka → Teks biasa**.
2. Bagikan: Bagikan → Akses umum → **Siapa saja yang memiliki link** → Pelihat (aplikasi hanya membaca).
3. Di Pengaturan → "3. Pengumuman & Google Sheets", tempel link, tekan **Tes & sinkron sekarang**, lalu Simpan.
4. Setelah itu pengurus cukup mengedit Sheets dari HP. Layar memeriksa tiap 5 menit dan tiap kali dibuka.

Aturan: isi Sheets (pengumuman maupun rekening) menimpa isian manual; jika tab kosong atau Sheets belum tersambung, isian manual dipakai. Tanpa internet,
layar memakai salinan terakhir yang berhasil diambil. Nama tab harus persis sama (bisa diubah di Pengaturan). Tab Rekening opsional: bila tidak ada, rekening dari Pengaturan yang dipakai.

Tab **Kajian** dan **Imam** juga opsional (lihat "Agenda kajian dan jadwal imam harian" di bawah).

Contoh isi tab ada di folder `contoh-google-sheets/` (Pengumuman.csv, Rekening.csv, Kajian.csv, Imam.csv): di Google Sheets pilih File → Impor → Unggah, lalu "Sisipkan sebagai sheet baru" dan beri nama tab sesuai nama berkas.

## QRIS infaq di galeri
Gambar QRIS masjid ikut berganti di kotak galeri (gaya Foto Klasik): setelah semua foto/latar tampil, slide QRIS muncul di atas latar putih (utuh, tidak dipotong) dengan tulisan di atasnya ("Scan QRIS untuk Infaq & Sedekah", bisa diubah) selama 15 detik (5–60 detik), lalu galeri berlanjut. Jadi jamaah bisa memindainya langsung dari layar.
- Di layar masjid: Pengaturan → **4. Petugas, infaq & QRIS** → "Pilih gambar QRIS dari penyimpanan perangkat" (tersedia pratinjau dan tombol hapus).
- Dari HP (cocok untuk TV box tanpa pemilih foto): **Remote Masjid** → bagian "QRIS infaq" → "Pilih gambar QRIS dari HP dan kirim". Dikirim lewat Bluetooth dengan jalur yang sama dengan foto latar.
- Gunakan tangkapan layar atau foto QRIS yang tajam dan datar; gambar disimpan maksimal 1400 px pada sisi terpanjang sebagai PNG agar kode tetap terbaca.
- Slide QRIS hanya muncul di gaya **Foto Klasik** (yang punya kotak galeri). Kotak "Tampilkan QRIS di galeri foto" bisa dimatikan tanpa menghapus gambarnya.

## Agenda kajian dan jadwal imam harian
Diisi dari Google Sheets seperti pengumuman, jadi pengurus cukup mengubahnya dari HP. Tambahkan dua tab lagi pada Google Sheets yang sama (nama tab bisa diubah di Pengaturan):

**Tab `Kajian`**: kolom A = hari atau tanggal, B = jam, C = tema, D = pemateri.

| Hari/Tanggal | Jam | Tema | Pemateri |
|---|---|---|---|
| Kamis | 19.30 | Tafsir Al-Baqarah | Ust. Ahmad |
| 2026-11-27 | 08.00 | Kajian Akbar Maulid | Ust. Fauzi |

**Tab `Imam`**: kolom A = hari atau tanggal, B = imam Subuh, C = Dzuhur (hari Jumat: imam Jumat), D = Ashar, E = Maghrib, F = Isya.

| Hari/Tanggal | Subuh | Dzuhur | Ashar | Maghrib | Isya |
|---|---|---|---|---|---|
| Setiap hari | Ust. Ali | Pak Budi | Pak Budi | Ust. Ali | Ust. Ali |
| Jumat | Ust. Ali | Ust. Fauzi | Pak Budi | Ust. Ali | Ust. Ali |
| 2026-11-20 | Pak Hasan | | | | |

Kolom A boleh berisi:
- tanggal: `2026-11-20`, `20/11/2026` (hari/bulan/tahun), `20-11-2026`, `20 November 2026`, atau `20 Nov` (tanpa tahun = tahun ini);
- hari: `Kamis`, `Setiap Kamis`, `Senin-Jumat`, `Sabtu, Minggu` (Ahad = Minggu);
- `Setiap hari` atau `Harian`.
Agar tanggal tidak berubah format, atur kolom A ke **Format → Angka → Teks biasa** atau gunakan bentuk `2026-11-20`. Baris judul dan baris yang tidak dikenali dilewati.

Aturan tampil:
- **Agenda kajian**: 4 kajian terdekat (hari ini dan seterusnya), urut tanggal lalu jam, ditulis seperti "Besok • 19.30 — Tafsir Al-Baqarah (Ust. Ahmad)". Kajian hari ini disembunyikan 90 menit setelah jamnya lewat. Tanggal tunggal yang sudah lewat tidak tampil.
- **Imam hari ini**: baris dengan tanggal persis menang atas baris hari, dan baris hari menang atas "Setiap hari". Hanya sholat yang imamnya diisi yang tampil; Dzuhur hari Jumat ditulis "Jumat".
- Di gaya **Foto Klasik** keduanya menjadi slide teks di kotak galeri (12 detik). Di gaya lain keduanya menjadi kolom informasi "Agenda Kajian" dan "Imam Hari Ini" di bawah jadwal, bersama kolom petugas, rekening, do'a, dan ayat.
- Tanpa internet, layar memakai salinan terakhir yang berhasil diambil. Bila Sheets belum tersambung atau tab kosong, kolom/slide ini tidak tampil. Kotak "Tampilkan agenda kajian" dan "Tampilkan jadwal imam hari ini" ada di bagian 3 Pengaturan.
- "Tes & sinkron sekarang" melaporkan jumlah baris kajian dan imam yang sah, jadi salah ketik bisa langsung ketahuan.

## Simpan dan salin tata letak
Hasil Design Mode bisa disimpan sebagai preset atau dipindahkan ke TV masjid lain. Buka **Design Mode → tab "Preset & Salin"**:
- **Preset 1–3**: simpan tata letak yang sedang diatur (termasuk yang belum disimpan) ke salah satu slot, lalu muat kembali kapan saja. Memuat hanya mengubah pratinjau; tekan **Simpan & Tampilkan** untuk memakainya.
- **Kode tata letak**: teks pendek berbentuk `LM1;nama_x=0;nama_y=3;...`. Bisa **disalin**, **ditempel dari clipboard**, atau **dibagikan** (WhatsApp, dll.).
- **Ekspor/Impor berkas**: simpan kode ke berkas `.txt` dan buka dari layar lain (butuh pemilih berkas di perangkat).
- Cara paling mudah antar-TV tanpa mengetik: di **Remote Masjid** (HP) sambungkan ke TV pertama → bagian "8. Tampilan & tata letak" → salin isi kolom **Kode tata letak**; sambungkan ke TV kedua, tempel di kolom yang sama, lalu **Kirim perubahan ke layar**. TV kedua langsung memakai tata letak itu (gaya Foto Klasik).
- Di layar masjid juga ada tombol "Salin kode tata letak" dan "Tempel kode tata letak" di Pengaturan → 8. Tampilan & tata letak.
Kode hanya memuat posisi dan ukuran area Design Mode; tema, warna, foto, dan nama masjid tidak ikut. Nilai yang di luar batas slider otomatis dipotong ke batas, dan kunci yang tidak dikenal diabaikan.

## Atur dari HP lewat Bluetooth
APK yang sama dipasang di layar masjid (TV/tablet) **dan** di HP pengurus. Di HP muncul ikon kedua, **Remote Masjid**.
Tanpa internet dan tanpa Google Sheets, pengurus bisa mengubah hampir semua pengaturan (nama, petugas Jumat, rekening, do'a,
pengumuman, waktu sholat, tema, ukuran teks, warna, dll.) dari HP.
**Foto latar** juga bisa dikirim dari HP: di Remote Masjid, bagian *Foto latar* → "Pilih foto dari HP dan kirim (maks. 10)". Foto dikecilkan di HP (sisi terpanjang 2048 px), dikirim lewat Bluetooth, lalu layar menyimpannya utuh dan menyesuaikannya dengan layar seperti foto yang dipilih langsung. Foto lama diganti; "Pakai latar bawaan" menghapusnya. Kecepatan Bluetooth terbatas: 10 foto bisa memakan beberapa menit.

Jika ikon **Remote Masjid** tidak muncul di HP (sebagian launcher menyembunyikan ikon kedua), buka aplikasi Layar Masjid di HP → ketuk layar → Pengaturan → tombol **Buka Remote Masjid**.

Langkah pertama kali:
1. Layar masjid: Pengaturan → **11. Perangkat → Atur dari HP (Bluetooth)**. Catat **PIN 6 angka**, lalu tekan **Buat terlihat oleh HP (2 menit)**.
2. HP: pasangkan (pair) dengan layar masjid lewat pengaturan Bluetooth (atau tombol "Pasangkan perangkat baru" di Remote Masjid).
3. HP: buka **Remote Masjid** → ketuk layar masjid → masukkan PIN → ubah pengaturan → **Kirim perubahan ke layar**. Layar langsung berubah.
Berikutnya cukup langkah 3 (PIN diingat di HP). Perubahan hanya diterima saat layar di layar utama; bila masih di menu Pengaturan, HP mendapat pesan yang menjelaskannya. Penyambungan dibatasi 15 detik dan bisa dibatalkan.

Keamanan: sambungan memakai Bluetooth RFCOMM yang aman (harus dipasangkan) **dan** PIN. Lima PIN salah berturut-turut mengunci percobaan selama
1 menit. PIN bisa dibuat ulang di Pengaturan, dan fitur ini bisa dimatikan dengan mencentang ulang "Izinkan pengaturan dari HP lewat Bluetooth".
Android 12+ meminta izin "Perangkat di sekitar" (BLUETOOTH_CONNECT) saat pertama dipakai.

Teknis: server di `BtServer.kt` (layar), tampilan HP di `RemoteActivity.kt`, daftar kolom yang bisa diubah di `RemoteFields.kt`
(satu daftar dipakai dua sisi; menambah kolom cukup di sana). Protokol: satu objek JSON per baris, perintah `hello`, `get`, `set`, `sync`, `foto_mulai`, `foto_data`, `foto_selesai`, `foto_hapus`, `qris_hapus`, `bye` (QRIS memakai `foto_mulai` dengan `"t":"qris"`).
Layar tanpa Bluetooth (sebagian TV box murah) tidak bisa memakai fitur ini; Google Sheets tetap bisa dipakai.

## Pengingat sebelum waktu sholat
Pengaturan → **6. Pengingat & ucapan sholat** → Pengingat sebelum waktu sholat (bisa juga diatur dari Remote Bluetooth): centang untuk mengaktifkan (bawaan aktif), isi **berapa menit sebelum waktu sholat** (bawaan 10 menit, 1–60), pilih **suara**, dan atur **volume**.
Pengingat berbunyi sekali untuk Subuh, Dzuhur, Ashar, Maghrib, dan Isya, dalam 30 detik pertama setelah titik "X menit sebelum waktu masuk", lewat speaker perangkat (volume TV/box tetap berlaku).
Mulai saat itu sampai waktu sholat tiba, hitung mundur di layar berubah dari "Menuju Ashar" menjadi "Segera Ashar".
Pilihan suara: **Lonceng lembut**, **Bip ganda**, dan **Dentang masjid**. Suara dibuat oleh aplikasi sendiri (`ReminderPlayer.kt`), jadi tidak ada file audio dan tidak perlu internet.
**Bip hitung mundur** (terpisah, bawaan aktif): satu bip pendek tiap detik mulai 5 detik sebelum waktu sholat (bisa 1–10 detik), dengan bip terakhir (hitungan 1) sedikit lebih panjang, lalu berhenti saat waktu sholat tiba (tidak ada bunyi lonceng). Waktunya sama dengan tulisan hitung mundur di layar. Bisa dimatikan sendiri tanpa mematikan pengingat menit.
Tombol **Coba suara pengingat** dan **Hentikan suara** ada di Pengaturan. Menambah pilihan suara cukup di `ReminderPlayer.kt` (daftar `nama` dan fungsi `buat`).

## Ucapan saat waktu sholat tiba
Saat waktu Subuh, Dzuhur, Ashar, Maghrib, dan Isya tiba, layar menampilkan tulisan besar **SELAMAT MENUNAIKAN IBADAH SHOLAT** beserta nama sholatnya (mis. **MAGRIB**) selama 30 detik, lalu hilang sendiri. Berjalan otomatis di setiap waktu sholat. Pada hari Jumat, waktu Dzuhur menampilkan **JUMAT** ("SELAMAT MENUNAIKAN IBADAH SHOLAT JUMAT").
Pengaturan → **6. Pengingat & ucapan sholat → Ucapan saat waktu sholat tiba** (bisa juga dari Remote Bluetooth): centang aktif/mati (bawaan aktif) dan lama tampil 5–120 detik.
Warna bisa diubah: **warna tulisan atas**, **warna nama sholat**, **warna latar**, dan **ketebalan latar** 30–100% (bawaan putih, kuning emas `#FFD54F`, hitam 90%). Pilih warna siap pakai atau isi kode heksadesimal (contoh `#A5D6A7`); tombol **Kembalikan warna bawaan ucapan** mengembalikan semuanya.

## Foto latar
Foto yang diunggah disimpan utuh (tidak dipotong; hanya diperkecil bila sisi terpanjangnya lebih dari 3840 px, tidak pernah diperbesar).
Bawaan: **Otomatis**, foto menyesuaikan layar perangkat yang memasang aplikasi (TV mendatar, HP tegak, tablet, dst.) tanpa tepi hitam. Bila bentuk foto mirip bentuk layar, foto mengisi penuh dari tengah (tepi sedikit terpotong). Bila bentuknya jauh berbeda (mis. foto mendatar di HP tegak), seluruh foto ditampilkan utuh di tengah dan sisanya diisi versi buram dari foto yang sama, jadi tidak ada bagian foto yang hilang. Satu foto yang sama bisa dipakai di TV dan HP.
Pilihan lain di Pengaturan: **Asli** (di tengah tanpa diperbesar, bisa ada tepi hitam), **Pas** (seluruh foto terlihat, foto kecil diperbesar), **Penuh** (isi layar, tepi terpotong), dan **Tarik** (isi layar, foto bisa melar), serta zoom dan geser manual.
Foto yang sudah terlanjur diunggah dengan versi lama sudah terpotong, jadi unggah ulang foto aslinya.

## Autostart
Pengaturan → **11. Perangkat → Autostart**: kotak "Buka layar masjid otomatis saat perangkat menyala" (bawaan aktif; bisa juga diatur dari Remote Bluetooth).
Aplikasi sengaja **tidak meminta** izin "Tampil di atas aplikasi lain" (SYSTEM_ALERT_WINDOW) agar tidak dicurigai Play Protect. Karena itu di Android 10+ autostart biasa bisa diblokir sistem; **jadikan Layar Masjid sebagai launcher** (bagian di bawah) dan **abaikan penghematan baterai** (tombolnya ada di bagian yang sama, status ✓/✗ ditampilkan).
Pada sebagian TV box, aktifkan juga "Autostart" di pengaturan perangkat. Cara paling andal: pakai juga mode launcher di bawah.

## Launcher (layar utama)
Layar Masjid bisa dijadikan launcher/aplikasi Home: tombol Home di remote TV selalu kembali ke layar masjid, dan aplikasi terbuka otomatis saat perangkat menyala
(lebih andal daripada auto-start biasa di Android 10+). Caranya: Pengaturan → **11. Perangkat → Launcher (layar utama)** → "Pilih Layar Masjid sebagai launcher" → pilih Layar Masjid → "Selalu".
Untuk kembali ke launcher bawaan, buka menu yang sama (Pengaturan Android → Aplikasi → Aplikasi default → Aplikasi layar utama) dan pilih launcher lain.

## Catatan
- Koreksi bawaan mengikuti ihtiyath Kemenag (+2 menit, Terbit 0). Bandingkan dengan jadwal resmi daerah Anda.
- Ayat/hadis (43 ayat dan 38 hadis bawaan, tampil selang-seling) dan do'a bawaan berupa terjemahan ringkas; mohon diperiksa pengurus. Daftar do'a ada di `Konten.kt` (`Konten.doa`).
- Auto-start saat boot memakai `BootReceiver`; Android 10+ dapat membatasinya; pakai mode launcher agar layar masjid tetap terbuka saat perangkat menyala.

## Alarm layar penuh saat waktu sholat tiba (walau aplikasi ditutup)
Pengaturan → **6. Pengingat & ucapan sholat** → **Alarm layar penuh** (bisa juga diatur dari Remote Bluetooth). Bawaan aktif.
Tepat saat waktu Subuh, Dzuhur (Jumat), Ashar, Maghrib, dan Isya tiba, layar perangkat menyala di atas layar kunci dan menampilkan nama sholat besar-besar
dengan foto latar pertama dari layar masjid (atau hijau polos bila belum ada foto). Tombol **Tutup** menutupnya; otomatis tertutup sendiri setelah 2 menit.
Jadwalnya sama persis dengan layar utama (lokasi, metode hitung, dan koreksi menit yang sama), dihitung offline, dan dipasang ulang otomatis setiap kali alarm berbunyi, saat perangkat menyala, dan setelah aplikasi diperbarui.
Saat layar masjid sedang terbuka, alarm ini tidak muncul karena layar utama sudah menampilkan ucapan sholat.
Izin yang perlu diaktifkan (ada tombolnya di Pengaturan): **notifikasi** (Android 13+), **alarm & pengingat** (Android 12+), dan **notifikasi layar penuh** (Android 14+). Aplikasi tetap **tidak** meminta izin "Tampil di atas aplikasi lain".
Teknis: `PrayerAlarm.kt` (jadwal), `PrayerAlarmReceiver.kt` (notifikasi layar penuh), `AlertActivity.kt` (tampilan).
Di sebagian HP (Xiaomi, Oppo, Vivo, Samsung) matikan penghematan baterai untuk aplikasi ini agar alarm tidak ditunda.
