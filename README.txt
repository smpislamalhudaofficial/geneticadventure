GENETIC ADVENTURE - MPI PEWARISAN SIFAT KELAS IX
Paket aplikasi offline - HTML, CSS, dan JavaScript lokal.
Versi: v4 Biru Interaktif

CARA MENJALANKAN
1. Ekstrak ZIP ke sebuah folder.
2. Buka folder hasil ekstraksi.
3. Klik dua kali index.html.
4. Jalankan di Chrome atau Edge versi terbaru.
5. Aplikasi berjalan secara lokal tanpa backend. Video YouTube pada materi 14 memerlukan internet.

FITUR UTAMA
- Landing page dan navigasi menu.
- Apersepsi interaktif.
- Enam tujuan pembelajaran.
- 14 halaman materi dengan aktivitas interaktif.
- Simulasi pasangan basa DNA dan transkripsi mRNA.
- Aktivitas kromosom, genotipe, fenotipe, ekspresi gen, dan golongan darah ABO.
- Simulasi persilangan monohibrid dan tabel Punnett dihibrid 4 x 4.
- Laboratorium IPA menampilkan tiga kartu permainan eksternal: Pesawat Terbang Pewarisan Sifat, Froggy Jumps, dan DNA Creature Lab.
- Thumbnail dan tautan ketiga permainan diatur secara permanen melalui properti `thumbnail` dan `link` pada daftar `externalGameCards` di `js/app.js`.
- Tidak ada panel upload thumbnail maupun pengaturan tautan di website.
- Thumbnail disimpan di `assets/images/games/` dan ikut dipublikasikan melalui GitHub Pages untuk seluruh perangkat.
- Tombol Layar Penuh tersedia secara tetap di pojok kanan bawah dan dapat digunakan untuk masuk/keluar mode fullscreen pada browser yang mendukungnya.
- Kode laboratorium interaktif versi sebelumnya tetap disimpan di JavaScript sebagai cadangan, tetapi tidak lagi ditampilkan melalui menu Laboratorium IPA.
- Quiz 20 soal LOTS, MOTS, HOTS berbasis cerita, data, dan penalaran dengan timer 20 menit.
- Urutan 20 soal diacak setiap kali peserta memulai sesi baru dan tetap tersimpan selama sesi aktif.
- Area ilustrasi untuk setiap soal; jika gambar belum tersedia, placeholder menampilkan petunjuk dan nama file.
- Navigasi nomor soal dan penyimpanan jawaban selama sesi aktif.
- Hasil quiz, kunci jawaban, pembahasan, dan ekspor Excel XLSX.
- Musik instrumental lokal dengan tombol play/pause dan opsi memilih audio dari perangkat.
- Tema antarmuka biru modern, responsif untuk HP, tablet, laptop, dan komputer.
- Logo brand, favicon browser, dan ikon layar utama menggunakan aset SVG/PNG lokal yang dapat diganti.

KARTU PERMAINAN EKSTERNAL
1. Pesawat Terbang Pewarisan Sifat
2. Froggy Jumps
3. DNA Creature Lab

PENGATURAN THUMBNAIL DAN LINK (MELALUI GITHUB)
- Semua pengaturan dilakukan di file `js/app.js`, pada bagian “KONFIGURASI PERMAINAN LABORATORIUM IPA (EDIT DI BAGIAN INI SAJA)”.
- Unggah file gambar ke folder `assets/images/games/` pada repository GitHub.
- Isi properti `thumbnail` pada kartu terkait dengan path relatif gambar, misalnya `assets/images/games/pesawat.jpg`.
- Isi properti `link` dengan alamat permainan, misalnya `https://alamat-permainan-anda.com`.
- Ulangi untuk Froggy Jumps dan DNA Creature Lab.
- Commit/push gambar dan perubahan `js/app.js` ke GitHub. Setelah GitHub Pages diperbarui, semua siswa akan melihat thumbnail dan tautan yang sama.
- Jika properti `thumbnail` atau `link` masih kosong, kartu menampilkan placeholder atau tombol nonaktif “Link belum diatur”.
- Tidak ada pengaturan thumbnail/tautan yang disimpan di localStorage dan tidak ada panel pengaturan pada website.
- Lihat `assets/images/games/README.txt` untuk contoh konfigurasi.

ASET SVG LABORATORIUM VERSI LAMA (CADANGAN)
Kode dan aset laboratorium internal versi sebelumnya tetap disimpan sebagai cadangan, tetapi tidak ditampilkan pada menu Laboratorium IPA yang baru. Lihat assets/images/lab/README.txt. Delapan file SVG di folder tersebut dapat diganti tanpa mengubah JavaScript selama nama file dipertahankan:
- packaging.svg
- chromosome.svg
- gene-allele.svg
- dna-pairing.svg
- transcription.svg
- dna-rna.svg
- monohybrid.svg
- dihybrid.svg

SVG ilustrasi bersifat statis. Kontrol drag-and-drop, hotspot, dropdown, slider, dan tombol langkah tetap dibuat oleh aplikasi. Gunakan SVG mandiri dengan viewBox, tanpa script, iframe, font eksternal, atau URL internet.

PENGGANTIAN LOGO DAN FAVICON
Lihat assets/images/README.txt.
- assets/images/brand.svg: logo di header aplikasi.
- assets/images/favicon.svg: favicon utama untuk tab browser.
- assets/images/favicon-32.png: fallback favicon PNG 32 x 32.
- assets/images/apple-touch-icon.png: ikon layar utama perangkat Apple.
Pertahankan nama file agar aset pengganti langsung terbaca. Untuk logo/favicons, gunakan bentuk sederhana, kontras tinggi, dan latar yang sesuai.

PENYIMPANAN
Aplikasi memakai sessionStorage untuk menyimpan halaman aktif, jawaban quiz, dan progres sesi pada tab browser yang sama. Thumbnail dan tautan permainan merupakan konfigurasi statis di `js/app.js` serta aset repository GitHub, sehingga tersedia konsisten pada semua perangkat setelah situs diperbarui.

EKSPOR EXCEL
Ekspor XLSX dibuat secara lokal oleh aplikasi, tanpa CDN atau koneksi internet. File memiliki dua sheet: Rekap Nilai dan Detail Jawaban.

ILUSTRASI MATERI DAN QUIZ
Lihat assets/images/README.txt untuk nama file, lokasi, dan rekomendasi resolusi ilustrasi. Khusus gambar quiz, ikuti assets/images/quiz/README.txt. Jika gambar belum dimasukkan, aplikasi menampilkan ilustrasi SVG fallback atau placeholder.

CATATAN PENGGUNAAN
- Musik tidak otomatis diputar ketika halaman dibuka karena browser umumnya memerlukan tindakan pengguna. Tekan tombol Musik untuk memulai.
- Gunakan tombol Ganti Musik untuk memilih file audio dari perangkat.
- Gunakan tombol Layar Penuh di pojok kanan bawah untuk memperbesar tampilan aplikasi. Browser yang tidak mendukung Fullscreen API tidak dapat menjalankan fitur ini.
- Untuk mengubah thumbnail atau link permainan, edit konfigurasi `externalGameCards` di `js/app.js`, unggah gambar ke `assets/images/games/`, lalu publikasikan ulang melalui GitHub.
- Timer quiz berjalan selama quiz aktif. Jika waktu habis, jawaban otomatis dikumpulkan.
- Pada mode tantangan, timer game berjalan mundur; mode latihan menggunakan pencatat waktu tanpa batas.
- Progres game dan quiz disimpan selama sesi aktif pada tab browser yang sama.
- Video YouTube di materi 14 membutuhkan koneksi internet.
- Untuk sinkronisasi nilai terpusat antarkomputer, diperlukan pengembangan backend terpisah. Fitur tersebut tidak termasuk versi offline ini.

VIDEO DAN PROFIL PENGEMBANG
- Materi 14: Pewarisan Sifat Manusia dilengkapi pemutar video YouTube di dalam halaman materi.
- Menu Profil Pengembang menampilkan slideshow empat orang, otomatis berganti setiap 7 detik.
- Slideshow memiliki tombol sebelumnya, berikutnya, indikator slide, serta jeda/lanjutkan.
- Petunjuk penggantian foto tersedia di assets/images/profiles/README.txt.
