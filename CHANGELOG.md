# Changelog — CaveineAI (`Primary`, `Second`, `Third`)











## Seri 4.9
> Pembaruan seri 4.9.

### 4.9.0 · 26 Des 2026
Pembaruan v4.9.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Batas pemakaian harian untuk `/gambar`, `/video`, `/music`, dan `/dokumen` sekarang langsung mengikuti pengaturan kuota per kelompok role dari panel web.
## Seri 4.8
> Pembaruan seri 4.8.

### 4.8.0 · 26 Des 2026
Pembaruan v4.8.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Menyambungkan kuota harian media per fitur dan kelompok role dari situs langsung ke `CaveineAI`.
## Seri 4.7
> Pembaruan seri 4.7.

### 4.7.0 · 26 Des 2026
Kesiapan sinkronisasi status modul dari portal web.

**✨ Fitur Baru (1)**
- Menyiapkan pembacaan status modul terbaru dari portal web secara berkala.
## Seri 4.6
> Pembaruan seri 4.6.



### 4.6.2 · 25 Des 2026
Pembaruan v4.6.2 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (2)**
- Penyelarasan pembatasan akses AI dari putusan moderasi kini terikat ketat hanya pada server utama agar tidak tercampur dengan ruang uji
- Potongan pesan pada catatan pemeriksaan keamanan kini otomatis dibersihkan secara berkala mengikuti masa simpan privasi yang berlaku
### 4.6.1 · 23 Des 2026
Pembaruan v4.6.1 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Memastikan riwayat peringatan publik hanya menampilkan data server utama
### 4.6.0 · 21 Des 2026
Pembaruan v4.6.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Mengecualikan ruang percakapan `CaveineAI` sendiri dari pencarian catatan `Caveine Zephyr` agar konteks percakapan AI tetap memakai riwayat langsungnya tanpa dobel, sementara pencatatan keamanan oleh `Caveine Zephyr` tetap berjalan.
## Seri 4.5
> Pembaruan seri 4.5.




### 4.5.3 · 18 Des 2026
Pembaruan v4.5.3 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Menyertakan cuplikan percakapan terakhir bersama CaveineAI pada laporan pengamanan agar dapat ditinjau lebih utuh
### 4.5.2 · 17 Des 2026
Pembaruan v4.5.2 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Memisahkan riwayat peringatan serta pembatasan akses otomatis antar server uji dan server utama agar pengujian tidak memengaruhi warga di server utama
### 4.5.1 · 17 Des 2026
Pembaruan v4.5.1 untuk peningkatan fitur dan stabilitas.

**🐞 Perbaikan & Peningkatan (1)**
- Memperkenalkan peran Caveine Arbiter beserta alur laporan, persidangan, dan pengecekan riwayat peringatan agar CaveineAI dapat menjawab pertanyaan warga secara akurat
### 4.5.0 · 16 Des 2026
Pembaruan ini memperkuat ketahanan sistem pengaman percakapan agar tetap fokus, netral, dan kebal dari rekayasa perintah atau pencemaran ruang obrolan.

**✨ Fitur Baru (2)**
- Meningkatkan sistem pengaman percakapan agar mengenali jebakan perintah di dalam potongan kode, larangan membalas anggota lain, banjir daftar panjang dan emoji, serta menyaring penyimpangan bahasa atau pengulangan balasan sebelum dikirim
- Meneruskan seluruh pelanggaran pengaman percakapan termasuk banjir pesan dan sabotase ruang obrolan ke `Caveine Arbiter` agar ikut ditinjau oleh GubDa

**🐞 Perbaikan & Peningkatan (1)**
- Menyaring riwayat percakapan yang tercemar secara otomatis agar gangguan dari satu pengguna tidak memengaruhi balasan untuk anggota lain di ruang yang sama
## Seri 4.4
> Pembaruan seri 4.4.

### 4.4.0 · 15 Des 2026
Pembaruan v4.4.0 untuk peningkatan fitur dan stabilitas.

**✨ Fitur Baru (1)**
- Kini dapat merangkum obrolan berdasarkan topik atau judul post tertentu pada saluran forum serta memeriksa riwayat sanksi aktif dan foto profil pengguna bersama `Caveine Arbiter`.
## Seri 4.3
> Pembaruan seri 4.3 berfokus pada peningkatan keandalan, kecepatan pencarian, dan stabilitas layanan klaster CaveineAI.

### 4.3.1 · 14 Des 2026
Perbaikan keandalan pengambilan riwayat obrolan, pemulihan otomatis antar asisten, serta kerapian riwayat percakapan.

**🐞 Perbaikan & Peningkatan (2)**
- Memperbaiki kestabilan pengambilan ringkasan obrolan dan penyaringan pesan agar percakapan lintas saluran tetap lancar dan aman
- Menyempurnakan peralihan otomatis antar asisten saat salah satu kembali aktif serta menjaga riwayat gambar agar tidak berulang
## Seri 4.2
> Pembaruan seri 4.2 menghadirkan pemahaman visual emoji, stiker, dan GIF serta kemampuan membalas menggunakan emoji dan stiker resmi server.

### 4.2.0 · 11 Des 2026
Pembaruan v4.2.0 untuk pemahaman konteks visual dan reaksi server.

**✨ Fitur Baru (4)**
- CaveineAI kini dapat memahami ekspresi visual dari emoji kustom, stiker, dan GIF yang dikirim di obrolan tanpa menghabiskan batas lampiran pengguna
- CaveineAI kini dapat membalas percakapan memakai emoji kustom dan stiker resmi milik server secara alami sesuai suasana obrolan
- Menambahkan grafik tren keramaian mingguan dan ringkasan evaluasi berkala Zephyr pada perintah `/ai insight`
- Menambahkan perintah `/ai retention` untuk mengatur batas penyimpanan ingatan obrolan dan jangkauan pencarian secara dinamis antara 1 hingga 90 hari (bawaan 30 hari) secara serentak

**🐞 Perbaikan & Peningkatan (1)**
- Memastikan CaveineAI hanya memakai emoji server yang benar-benar ada agar tidak muncul simbol yang keliru
## Seri 4.1
> Pembaruan seri 4.1 menghadirkan sistem pengaman mandiri CaveineAI, catatan audit untuk pengurus, dan pembersihan ingatan channel yang aman.


### 4.1.1 · 6 Des 2026
Peningkatan perlindungan privasi percakapan privat, efisiensi pengecekan pembatasan akses, dan penyaringan log obrolan.

**🐞 Perbaikan & Peningkatan (2)**
- Memastikan riwayat percakapan dari ruang atau thread privat tidak pernah terbawa ke obrolan saluran publik
- Mempercepat penolakan akses bagi pengguna yang dibatasi agar bot tetap ringan serta menyaring pola manipulasi pada log obrolan
### 4.1.0 · 5 Des 2026
Penambahan sistem perlindungan diri otomatis CaveineAI, kanal catatan pelanggaran untuk pengurus, serta pemulihan ingatan channel yang lebih bersih.

**✨ Fitur Baru (2)**
- Menambahkan sistem pengaman otomatis yang memberi hingga 2 kali peringatan sebelum membatasi sementara akses CaveineAI jika pelanggaran terus diulang
- Menambahkan catatan laporan pelanggaran otomatis ke saluran khusus pengurus serta perintah `/guard` untuk peninjauan, reset peringatan, dan pemulihan ingatan

**🐞 Perbaikan & Peningkatan (1)**
- Melindungi ingatan obrolan bersama di channel agar tidak ikut tercampur atau tercemar oleh pesan spam panjang yang berulang
## Seri 4.0
> Lompatan besar generasi ke-4: ingatan lintas bot 14 hari, pencarian gambar & aturan PAK/KHK presisi, tabel & rumus LaTeX bergambar, serta ketahanan klaster penuh.


### 4.0.1 · 5 Des 2026
Peningkatan kestabilan fitur gambar tabel dan rumus matematika agar bot berjalan lebih mulus.

**🐞 Perbaikan & Peningkatan (1)**
- Menyempurnakan kesiapan fitur pembuat gambar agar lebih stabil dan hemat beban saat bot dinyalakan
### 4.0.0 · 5 Des 2026
Rilis perdana CaveineAI v4.0.0 dengan kemampuan visual tabel dan rumus matematika, memori pribadi lintas bot, serta kecerdasan aturan server yang jauh lebih akurat.

**✨ Fitur Baru (9)**
- Menambahkan Mesin Gambar Tabel Rapi otomatis setiap kali CaveineAI menyajikan tabel perbandingan, jadwal, atau ringkasan data
- Menambahkan Mesin Render Rumus LaTeX beresolusi tinggi untuk persamaan matematika kompleks (pecahan bertingkat, integral, matriks, sigma), sementara hitungan sederhana tetap tampil ringkas dalam teks Unicode
- Menambahkan Ingatan Pribadi Lintas Bot (`Primary` ↔ `Second` ↔ `Third`) hingga 14 hari sehingga obrolan tetap nyambung meski berpindah channel atau bot
- Menambahkan Pencarian Gambar SFW Multi-Sumber anti-duplikat serta format tautan Discord yang rapi di setiap balasan
- Menambahkan Pencarian Aturan PAK & KHK Presisi hingga tingkat Ayat, Huruf, dan rujukan pasal terkait secara otomatis
- Menambahkan Daftar Pengurus & Purna Tugas Live serta ringkasan topik anonim channel publik yang aman dan menghormati privasi
- Menambahkan Action Bar Interaktif (`Regenerate` dengan variasi baru, `Ringkas`, `Terjemahkan`, `Hapus`) serta pengiriman file otomatis untuk kode program panjang
- Menambahkan sistem Pembuatan Dokumen (`DOCX`, `PPTX`, `XLSX`, `PDF`), perintah `/ai insight` khusus Staff, `/ai health` untuk Admin, dan `/quota` untuk warga
- Menambahkan perintah `/changelog` untuk melihat riwayat pembaruan CaveineAI langsung dari Discord

**🐞 Perbaikan & Peningkatan (7)**
- Memperbaiki masalah respon kosong, respon lambat, serta perpindahan jalur otomatis saat trafik obrolan sedang ramai
- Memperbaiki kebocoran catatan internal sistem agar tidak pernah muncul ke obrolan warga
- Memperbaiki halusinasi tautan GIF/sumber, halusinasi riwayat lama, serta menjaga konsistensi persona CaveineAI
- Memperkuat keamanan pembacaan tautan web eksternal dari situs berbahaya atau tidak pantas
- Memperbaiki duplikasi label saluran saat menyebut saluran server dan menyempurnakan tampilan teks Discord (judul, teks kecil, spoiler, dan kutipan)
- Memperbaiki fitur `Regenerate` agar menghasilkan variasi jawaban baru tanpa menganggap user bertanya dua kali
- Memastikan pembatalan respon dan pengiriman pesan tetap aman jika pesan pemicu terhapus lebih dulu

## Seri 3.0 – 3.1
> Asisten AI multi-channel dengan generasi gambar, musik, video, pencarian jurnal, GIF, dan info cuaca.

### 3.1.0 · Jul – Sep 2026
Asisten AI multi-channel dengan generasi gambar, musik, video, pencarian jurnal, GIF, dan info cuaca.

**✨ Fitur Baru (7)**
- Menambahkan asisten chat AI multi-channel di Primary, Second, dan Third
- Menambahkan pemanggilan alat pintar AI dan dukungan slash command
- Menambahkan fitur pembuatan gambar AI
- Menambahkan fitur pembuatan musik AI
- Menambahkan fitur pembuatan video AI
- Menambahkan pencarian GIF Giphy dan pencarian jurnal akademik
- Menambahkan info cuaca real-time serta memori sesi percakapan bersama

**🐞 Perbaikan & Peningkatan (1)**
- Memperbarui logika routing AI inti dan menambahkan dukungan untuk model AI yang lebih baru
