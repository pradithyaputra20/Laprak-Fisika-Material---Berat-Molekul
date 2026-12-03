# PRD — Laporan Praktikum Fisika Material
## Penentuan Berat Molekul (Mn) Polimer dengan Metode Viskositas

**Status:** Spesifikasi pengerjaan  
**Mata kuliah/laboratorium:** Fisika Eksperimen — Laboratorium Fisika Material  
**Institusi:** Departemen Fisika, Fakultas Sains dan Teknologi, Universitas Airlangga  
**Eksperimen:** Penentuan Berat Molekul Polistirena (PS) dengan Metode Viskositas

---

## 1. Tujuan Dokumen

Dokumen ini menjadi spesifikasi kerja untuk melengkapi template laporan LaTeX, mengolah data eksperimen, menghasilkan grafik, memeriksa perhitungan, dan menyiapkan lampiran untuk praktikum penentuan berat molekul polimer dengan metode viskositas.

Seluruh isi laporan harus konsisten dengan eksperimen yang dilakukan. Buku pedoman praktikum menjadi sumber utama untuk prosedur dan metode perhitungan. Data numerik aktual harus berasal dari berkas data eksperimen yang diberikan, bukan dari angka simulasi atau angka yang dibuat untuk melengkapi tabel.

## 2. Sumber Acuan dan Prioritas

Urutan prioritas sumber:

1. **Buku pedoman praktikum yang diunggah**, khususnya bagian *Penentuan Berat Molekul (Mn) Polimer dengan Metode Viskositas*, halaman 1–4.
2. **Data eksperimen aktual** dalam berkas CSV/Excel yang akan disediakan.
3. **Template LaTeX, berkas gambar, dan berkas BibTeX** yang akan disediakan sebagai struktur dokumen dan aset.
4. **Jurnal ilmiah dan textbook** untuk memperkuat dasar teori, sesuai kriteria referensi pada dokumen ini.

Apabila terdapat perbedaan antara template lama dan eksperimen yang sedang dikerjakan, substansi eksperimen pada buku pedoman dan data aktual menjadi acuan. Struktur dan format template LaTeX tetap dipertahankan sejauh tidak bertentangan dengan substansi eksperimen.

### 2.1 Ruang lingkup eksperimen dari pedoman

- Polimer: polistirena (PS).
- Pelarut: toluena.
- Instrumen pengukuran: viskosimeter Ostwald.
- Konsentrasi larutan: 10%, 20%, 30%, dan 40%.
- Besaran yang diukur: waktu alir pelarut murni dan waktu alir masing-masing larutan.
- Besaran yang dihitung: viskositas larutan, viskositas spesifik, viskositas reduksi, viskositas intrinsik, dan berat molekul menurut persamaan Mark–Houwink.
- Grafik utama: viskositas reduksi terhadap konsentrasi; intersep pada konsentrasi menuju nol digunakan untuk memperoleh viskositas intrinsik.

## 3. Ketidaksesuaian Instruksi yang Harus Dikesampingkan

Teks instruksi tambahan memuat beberapa materi yang tidak berhubungan dengan eksperimen ini, antara lain:

- Efek fotolistrik.
- Detektor sintilasi.
- Hamburan Compton dan produksi pasangan.
- Spektroskopi Raman.
- *Noncommutative Dirac oscillator* dan kode plotting yang berkaitan dengannya.

Materi tersebut tidak boleh dimasukkan ke dalam laporan viskositas polimer. Kode plotting yang diberikan dalam instruksi tambahan hanya dapat dijadikan referensi gaya pemrograman umum apabila sesuai, bukan digunakan sebagai algoritma analisis eksperimen ini.

Template kode yang wajib digunakan untuk analisis adalah template plotting yang relevan dengan data viskositas polimer. Kode yang khusus menghitung dinamika Dirac, matriks Pauli, diagram resonansi, atau orbit tidak relevan dan harus dikeluarkan dari notebook eksperimen ini.

## 4. Persyaratan Luaran

Luaran akhir pekerjaan:

1. **Arsip ZIP laporan**, mempertahankan struktur folder template awal, berisi sumber LaTeX, gambar, BibTeX, dan berkas pendukung yang diperlukan.
2. **PDF laporan hasil kompilasi**, telah diperiksa tata letak, sitasi, persamaan, tabel, dan gambar.
3. **Jupyter Notebook (`.ipynb`)**, berisi pengolahan data dan pembuatan grafik secara reproducible.
4. **Berkas Markdown pendamping notebook**, berisi penjelasan setiap tahapan analisis dan persamaan yang digunakan.
5. **Berkas data olahan**, apabila diperlukan, yang memuat hasil perhitungan dari data mentah tanpa mengubah data sumber.
6. **Berkas BibTeX**, memuat empat referensi yang memenuhi ketentuan sitasi.

Berkas sumber asli tidak boleh ditimpa. Simpan salinan kerja dan pertahankan data mentah sebagai *read-only*.

## 5. Struktur Laporan LaTeX

Struktur akhir mengikuti template LaTeX yang diberikan. Urutan bagian yang harus tersedia:

1. Abstrak dan kata kunci.
2. Dasar teori.
3. Alat dan bahan.
4. Prosedur eksperimen.
5. Data hasil pengamatan.
6. Analisis data.
7. Pembahasan.
8. Kesimpulan.
9. Daftar pustaka.
10. Lampiran.

Jangan mengganti kelas dokumen, tata letak halaman, format heading, format caption, atau gaya tabel template tanpa alasan teknis yang jelas. Penyesuaian hanya dilakukan untuk memastikan isi sesuai dengan eksperimen dan seluruh elemen berada di dalam batas halaman.

### 5.1 Abstrak

- Maksimal 200 kata.
- Ditulis setelah seluruh bagian laporan selesai.
- Memuat tujuan, metode, variabel utama, hasil numerik paling penting, dan kesimpulan.
- Angka hasil harus diambil dari analisis data aktual.
- Tidak boleh mengarang hasil atau menyatakan keberhasilan yang tidak didukung data.
- Maksimal empat kata kunci.

### 5.2 Dasar Teori

Dasar teori harus menjelaskan konsep yang benar-benar digunakan dalam eksperimen, dengan cakupan:

1. Pengertian polimer dan berat molekul.
2. Hubungan berat molekul dengan karakteristik polimer.
3. Konsep viskositas fluida dan viskositas larutan polimer.
4. Viskositas relatif, viskositas spesifik, dan viskositas reduksi.
5. Prinsip kerja viskosimeter Ostwald.
6. Hubungan waktu alir dengan viskositas.
7. Ekstrapolasi viskositas reduksi terhadap konsentrasi untuk memperoleh viskositas intrinsik.
8. Persamaan Mark–Houwink dan penggunaannya untuk memperkirakan berat molekul.
9. Pengaruh temperatur, konsentrasi, dan sistem polimer–pelarut terhadap hasil pengukuran.

Setiap variabel, simbol, satuan, dan asumsi harus didefinisikan. Penjelasan harus mengikuti urutan persamaan dan grafik yang telah tersedia di template, tanpa mengubah struktur yang sudah ditetapkan.

**Persamaan utama dari pedoman:**

Hubungan Mark–Houwink:

\[
[\eta] = K M^a
\]

Viskositas spesifik:

\[
\eta_{sp} = \frac{\eta-\eta^*}{\eta^*}
\]

Viskositas reduksi:

\[
\eta_{red} = \frac{\eta_{sp}}{c}
\]

Hubungan viskositas dengan waktu alir, dengan pendekatan massa jenis larutan sama dengan massa jenis pelarut:

\[
\frac{\eta}{\eta^*} \approx \frac{t}{t^*}
\]

Sehingga:

\[
\eta \approx \eta^* \frac{t}{t^*}
\]

Dengan:
- \([\eta]\): viskositas intrinsik.
- \(\eta\): viskositas larutan.
- \(\eta^*\): viskositas pelarut murni.
- \(\eta_{sp}\): viskositas spesifik.
- \(\eta_{red}\): viskositas reduksi.
- \(t\): waktu alir larutan.
- \(t^*\): waktu alir pelarut murni.
- \(c\): konsentrasi larutan dengan satuan yang konsisten terhadap konstanta Mark–Houwink.
- \(K\) dan \(a\): konstanta sistem polimer–pelarut pada temperatur tertentu.
- \(M\): besaran berat molekul yang ditentukan melalui hubungan Mark–Houwink.

**Catatan validasi ilmiah:** pedoman menggunakan notasi \(M_n\), tetapi persamaan Mark–Houwink yang diterapkan pada viskositas intrinsik lazimnya menghasilkan berat molekul viskositas-rata-rata (\(M_v\)). Laporan harus memeriksa definisi yang dimaksud oleh pedoman dan konstanta \(K,a\) yang diberikan. Jangan menyamakan \(M_n\) dan \(M_v\) tanpa penjelasan. Jika praktikum mewajibkan pelaporan sebagai \(M_n\), istilah tersebut dapat dipertahankan sebagai nomenklatur pedoman, tetapi keterbatasan interpretasi harus dinyatakan secara ilmiah.

### 5.3 Referensi dan sitasi

Jumlah referensi yang disitasi dalam dasar teori adalah tepat empat:

- Tiga artikel jurnal yang terindeks Scopus Q1.
- Satu textbook ilmiah yang jelas identitas bibliografinya dan bukan modul praktikum.

Ketentuan:

1. Rentang tahun publikasi artikel jurnal: 2021–2026.
2. Status Q1 harus diverifikasi untuk jurnal dan tahun yang relevan, bukan diasumsikan dari nama penerbit.
3. Artikel harus dapat diakses melalui DOI atau laman penerbit yang jelas.
4. Setiap referensi hanya disitasi satu kali dalam naskah.
5. Gunakan `\parencite{key}` sesuai sistem sitasi template.
6. Setiap sitasi harus benar-benar mendukung klaim pada kalimat yang dirujuk.
7. Jangan membuat DOI, judul, penulis, volume, atau halaman yang tidak terverifikasi.
8. Modul praktikum tidak dihitung sebagai salah satu dari empat referensi ilmiah.

Textbook yang diusulkan harus relevan dengan ilmu polimer atau karakterisasi polimer. Identitas edisi, penulis, penerbit, dan tahun harus diverifikasi sebelum dimasukkan ke BibTeX.

### 5.4 Alat dan bahan

Bagian ini mengikuti struktur yang tersedia di template dan informasi pada pedoman:

- Polistirena (PS).
- Toluena.
- Stopwatch.
- Gelas ukur.
- Tabung reaksi.
- Viskosimeter Ostwald.

Jika terdapat alat tambahan yang benar-benar digunakan, alat tersebut boleh dicantumkan setelah dikonfirmasi dari catatan eksperimen. Jangan menambahkan alat yang tidak digunakan.

### 5.5 Prosedur eksperimen

Prosedur ditulis dalam bentuk kalimat pasif, formal, dan berurutan. Isi mengikuti pedoman:

1. Bahan dan peralatan disiapkan.
2. Larutan PS dibuat pada konsentrasi 10%, 20%, 30%, dan 40% dalam toluena.
3. Toluena murni dialirkan melalui viskosimeter dan waktu alirnya dicatat sebagai \(t^*\).
4. Toluena diganti dengan larutan PS untuk setiap konsentrasi.
5. Waktu alir larutan dicatat sebagai \(t_1,t_2,t_3,t_4\).
6. Viskositas masing-masing larutan dihitung.
7. Viskositas spesifik dan viskositas reduksi dihitung.
8. Grafik viskositas reduksi terhadap konsentrasi dibuat dan diekstrapolasi menuju konsentrasi nol.
9. Viskositas intrinsik diperoleh dari intersep.
10. Berat molekul dihitung menggunakan persamaan Mark–Houwink.

Gunakan satuan dan notasi secara konsisten. Jangan menambahkan tahapan eksperimen yang tidak dilakukan.

### 5.6 Data hasil pengamatan

Tabel hasil pengamatan harus memisahkan data mentah dan hasil perhitungan.

**Tabel data mentah minimal:**

| Larutan | Konsentrasi | Waktu alir |
|---|---:|---:|
| Toluena murni | — | \(t^*\) |
| C1 | 10% | \(t_1\) |
| C2 | 20% | \(t_2\) |
| C3 | 30% | \(t_3\) |
| C4 | 40% | \(t_4\) |

Nilai aktual harus diambil dari file CSV/Excel. Jangan mengisi tabel dengan nilai contoh.

**Tabel hasil perhitungan minimal:**

| Larutan | \(c\) | \(t\) | \(\eta\) | \(\eta_{sp}\) | \(\eta_{red}\) |
|---|---:|---:|---:|---:|---:|
| C1 | — | — | — | — | — |
| C2 | — | — | — | — | — |
| C3 | — | — | — | — | — |
| C4 | — | — | — | — | — |

Satuan konsentrasi wajib dinyatakan secara eksplisit. Pedoman menuliskan konsentrasi sebagai gram per 100 mL; konversi ke g/mL atau satuan lain harus dilakukan secara konsisten dan dijelaskan.

### 5.7 Analisis data

Analisis data dikerjakan menggunakan Python dalam Jupyter Notebook. Perhitungan harus mengikuti metode pada pedoman.

Urutan analisis:

1. Memuat library.
2. Membaca file data.
3. Memeriksa struktur, nama kolom, satuan, nilai kosong, dan tipe data.
4. Mengidentifikasi waktu alir pelarut murni dan larutan.
5. Mengonversi konsentrasi ke satuan yang konsisten.
6. Menghitung viskositas larutan.
7. Menghitung viskositas spesifik.
8. Menghitung viskositas reduksi.
9. Melakukan regresi viskositas reduksi terhadap konsentrasi.
10. Mengambil intersep pada \(c=0\) sebagai estimasi viskositas intrinsik.
11. Menghitung berat molekul dari persamaan Mark–Houwink.
12. Menyimpan tabel hasil dan grafik untuk digunakan dalam LaTeX.

**Regresi linear:**

\[
\eta_{red}=mc+b
\]

Dengan:
- \(m\): gradien regresi.
- \(b\): intersep.
- \(b\) digunakan sebagai estimasi \([\eta]\) pada \(c\to0\), sesuai pendekatan ekstrapolasi linear.

**Perhitungan berat molekul:**

\[
M=\left(\frac{[\eta]}{K}\right)^{1/a}
\]

Satuan \([\eta]\) dan \(K\) harus sama sebelum perhitungan dilakukan. Nilai \(K\) dan \(a\) harus diambil dari pedoman setelah notasi dan hasil pemindaian angka diverifikasi.

Jangan menggunakan regresi polinomial atau model lain tanpa alasan fisik dan justifikasi. Dengan empat konsentrasi, regresi linear menjadi metode utama yang sesuai dengan instruksi ekstrapolasi sederhana pada pedoman.

### 5.8 Grafik yang harus dihasilkan

Grafik utama yang diwajibkan:

**Grafik viskositas reduksi terhadap konsentrasi**
- Sumbu-x: konsentrasi \(c\).
- Sumbu-y: viskositas reduksi \(\eta_{red}\).
- Data eksperimen ditampilkan sebagai marker.
- Garis regresi linear ditampilkan.
- Persamaan regresi dan nilai \(R^2\) dicantumkan secara ringkas.
- Intersep ditunjukkan sebagai estimasi viskositas intrinsik.
- Satuan pada kedua sumbu harus jelas.
- Grafik harus terbaca saat dimasukkan ke halaman laporan.

Grafik tambahan hanya dibuat apabila benar-benar membantu memeriksa hasil, misalnya grafik waktu alir atau viskositas spesifik. Grafik tambahan tidak boleh menggantikan grafik utama yang diminta pedoman.

Semua grafik disimpan sekurang-kurangnya dalam format PDF dan PNG beresolusi memadai. Nama file dibuat konsisten dan tidak menggunakan nama generik seperti `plot1`.

### 5.9 Pembahasan

Pembahasan disusun secara naratif dan tidak mengulang penurunan persamaan. Urutan pembahasan:

1. Menjelaskan pelaksanaan eksperimen dan cara memperoleh waktu alir.
2. Menyajikan gambaran umum hasil pengukuran, rentang nilai, dan kecenderungan perubahan terhadap konsentrasi.
3. Menjelaskan perubahan viskositas larutan dan viskositas spesifik.
4. Membahas hubungan viskositas reduksi dengan konsentrasi.
5. Menjelaskan arti gradien dan intersep regresi serta alasan intersep digunakan untuk memperoleh viskositas intrinsik.
6. Membahas hasil estimasi berat molekul dan kesesuaiannya dengan metode yang digunakan.
7. Menjelaskan sumber ketidakpastian dan keterbatasan eksperimen.

Pembahasan harus merujuk pada angka dan grafik aktual. Hindari pernyataan yang tidak didukung data, klaim signifikansi statistik, atau generalisasi di luar jumlah pengukuran yang tersedia.

Potensi sumber ketidakpastian yang dapat dibahas jika relevan dengan pelaksanaan:
- Ketelitian dan resolusi stopwatch.
- Konsistensi penentuan titik awal dan akhir waktu alir.
- Temperatur selama pengukuran.
- Kebersihan dan kondisi viskosimeter.
- Gelembung udara pada tabung.
- Ketelitian pembuatan konsentrasi.
- Asumsi kesamaan massa jenis larutan dan pelarut.
- Kesesuaian rentang konsentrasi dengan pendekatan ekstrapolasi linear.

### 5.10 Kesimpulan

Kesimpulan harus mengikuti jumlah dan substansi tujuan praktikum. Kesimpulan kedua yang berkaitan dengan pembuktian atau penggunaan persamaan disampaikan secara naratif, tanpa menurunkan kembali rumus.

Setiap kesimpulan harus:
- Menjawab tujuan secara langsung.
- Memuat hasil numerik utama jika tersedia.
- Menyebutkan batasan interpretasi hasil.
- Tidak memperkenalkan data atau teori baru.

### 5.11 Lampiran

Urutan lampiran:

1. Dokumentasi gambar eksperimen atau instrumen yang benar-benar digunakan.
2. Perhitungan analitis secara lengkap dan terperinci.

Perhitungan lampiran harus memperlihatkan setidaknya satu contoh substitusi angka lengkap untuk setiap jenis besaran:
- Viskositas larutan.
- Viskositas spesifik.
- Viskositas reduksi.
- Regresi dan penentuan viskositas intrinsik.
- Perhitungan berat molekul.

Semua angka harus dapat ditelusuri ke data mentah dan hasil notebook.

## 6. Spesifikasi Jupyter Notebook

Notebook harus ringkas, modular, dan dapat dijalankan ulang dari awal hingga akhir.

### 6.1 Susunan notebook

1. **Markdown — Judul dan tujuan analisis**
2. **Markdown — Dasar persamaan dan notasi**
3. **Code — Import library dan konfigurasi**
4. **Markdown — Memuat data eksperimen**
5. **Code — Membaca data CSV/Excel**
6. **Markdown — Pemeriksaan dan validasi data**
7. **Code — Validasi data**
8. **Markdown — Perhitungan viskositas**
9. **Code — Menghitung \(\eta\), \(\eta_{sp}\), dan \(\eta_{red}\)**
10. **Markdown — Regresi dan viskositas intrinsik**
11. **Code — Regresi linear dan evaluasi**
12. **Markdown — Penentuan berat molekul**
13. **Code — Perhitungan Mark–Houwink**
14. **Markdown — Visualisasi**
15. **Code — Grafik utama dan penyimpanan**
16. **Markdown — Ringkasan hasil dan pemeriksaan akhir**

### 6.2 Library

Gunakan library seperlunya, misalnya:

- `pathlib` untuk pengelolaan path.
- `numpy` untuk perhitungan numerik.
- `pandas` untuk membaca dan mengolah data.
- `matplotlib` untuk grafik.
- `scipy` hanya jika metode numerik yang digunakan memang memerlukannya.

Jangan mengimpor library yang tidak digunakan. Hindari ketergantungan yang tidak perlu.

### 6.3 Reproducibility

- Notebook dapat dijalankan dari kernel baru menggunakan urutan *Run All*.
- Path data tidak boleh bergantung pada direktori pribadi yang tidak tersedia bagi pengguna lain.
- Parameter eksperimen diletakkan pada satu bagian konfigurasi.
- Data mentah tidak dimodifikasi.
- Hasil olahan disimpan sebagai file baru.
- Tidak ada angka hasil yang di-hardcode jika seharusnya dihitung dari data.

### 6.4 Validasi kode dan hasil

Pemeriksaan minimum:

- File data berhasil dibaca.
- Kolom yang diperlukan tersedia.
- Jumlah data sesuai dengan jumlah pengukuran.
- Waktu alir bernilai positif.
- Konsentrasi bernilai positif dan tidak tertukar.
- Satuan konsentrasi konsisten.
- Tidak ada pembagian dengan nol.
- Hasil viskositas dan viskositas spesifik dapat dihitung.
- Regresi menghasilkan gradien, intersep, dan \(R^2\).
- Intersep memiliki satuan yang sama dengan viskositas intrinsik.
- Perhitungan berat molekul menggunakan satuan \(K\) dan \([\eta]\) yang konsisten.
- Grafik dan tabel tersimpan pada lokasi yang benar.

Jika data tidak memenuhi pemeriksaan, notebook harus memberikan pesan kesalahan yang informatif, bukan diam-diam menghapus atau mengubah nilai.

## 7. Spesifikasi Penulisan LaTeX

### 7.1 Persamaan

Gunakan lingkungan persamaan sesuai permintaan:

- Persamaan utama: `\begin{equation}...\end{equation}`.
- Persamaan utama dengan beberapa baris: `\begin{equation}\begin{aligned}...\end{aligned}\end{equation}`.
- Persamaan pendukung yang tidak bernomor: `\begin{equation*}...\end{equation*}`.
- Persamaan pendukung beberapa baris: `\begin{equation*}\begin{aligned}...\end{aligned}\end{equation*}`.

Setiap simbol didefinisikan dalam narasi setelah atau sebelum persamaan. Hindari persamaan tanpa penjelasan fisis.

### 7.2 Gaya bahasa

- Bahasa Indonesia formal sesuai EYD.
- Gaya akademis dan objektif.
- Kalimat efektif, padat, dan tidak berlebihan.
- Ide pokok diletakkan pada awal paragraf.
- Istilah teknis berbahasa Inggris dipertahankan dan ditulis miring jika diperlukan.
- Hindari ungkapan promosi, klaim berlebihan, dan pengulangan.
- Jangan merujuk pada proses penulisan seperti “berdasarkan notebook” atau “berdasarkan laporan sebelumnya”.

### 7.3 Gambar dan tabel

- Gunakan gambar yang relevan dengan eksperimen viskositas polimer.
- Jangan menggunakan gambar Raman, detektor sintilasi, efek fotolistrik, atau diagram Dirac.
- Gambar TikZ hanya digunakan jika membantu menjelaskan prinsip kerja viskosimeter atau alur pengukuran.
- Gambar eksternal harus memiliki sumber dan izin penggunaan yang sesuai.
- Semua gambar diberi caption, label, dan dirujuk dalam teks.
- Tabel tidak boleh melewati batas margin.
- Ukuran gambar disesuaikan dengan lebar kolom atau halaman.
- Hindari gambar dan tabel yang terpotong atau terlalu kecil.

## 8. Pemeriksaan Akhir dan Kriteria Penerimaan

Pekerjaan dinyatakan selesai apabila seluruh kriteria berikut terpenuhi.

### 8.1 Substansi ilmiah

- [ ] Eksperimen yang dibahas adalah penentuan berat molekul polistirena dengan metode viskositas.
- [ ] Teori sesuai dengan metode viskosimeter Ostwald.
- [ ] Semua variabel dan satuan didefinisikan.
- [ ] Perhitungan mengikuti urutan pedoman.
- [ ] Nilai konstanta Mark–Houwink diverifikasi.
- [ ] Interpretasi \(M_n\) dan \(M_v\) ditangani secara hati-hati.
- [ ] Pembahasan dan kesimpulan didukung data aktual.

### 8.2 Data dan komputasi

- [ ] Data berasal dari file eksperimen yang diberikan.
- [ ] Data mentah dipertahankan.
- [ ] Perhitungan notebook dapat direproduksi.
- [ ] Tidak ada error saat *Run All*.
- [ ] Hasil notebook konsisten dengan angka dalam LaTeX.
- [ ] Grafik memiliki label, satuan, legenda, dan resolusi memadai.

### 8.3 Referensi

- [ ] Tiga artikel jurnal 2021–2026 telah diverifikasi terindeks Scopus Q1.
- [ ] Satu textbook relevan telah diverifikasi.
- [ ] Total sitasi tepat empat sesuai ketentuan.
- [ ] Setiap referensi disitasi satu kali saja.
- [ ] Semua sitasi menggunakan `\parencite{}`.
- [ ] BibTeX berhasil diproses.

### 8.4 Kompilasi dan tata letak

- [ ] LaTeX berhasil dikompilasi.
- [ ] Tidak ada sitasi atau referensi silang yang belum terselesaikan.
- [ ] Tidak ada gambar atau tabel yang keluar dari halaman.
- [ ] Tidak ada persamaan yang terpotong.
- [ ] Tidak ada *overfull box* yang mengganggu tampilan.
- [ ] PDF akhir telah diperiksa secara visual halaman demi halaman.
- [ ] ZIP akhir mempertahankan struktur template awal dan memuat seluruh aset.

## 9. Informasi dan Berkas yang Masih Diperlukan

Pada unggahan yang tersedia saat PRD ini disusun, buku pedoman praktikum dan teks instruksi telah tersedia. Namun, berkas berikut belum tersedia dalam unggahan yang dapat diperiksa:

1. ZIP template LaTeX yang berisi `.tex`, gambar, dan BibTeX.
2. File CSV/Excel berisi data pengamatan waktu alir.
3. Notebook `.ipynb` analisis terdahulu, jika sudah ada dan ingin diaudit.
4. Gambar dokumentasi eksperimen, jika akan digunakan sebagai lampiran.

Pekerjaan yang memerlukan berkas tersebut tidak boleh diselesaikan menggunakan asumsi atau data buatan. Setelah berkas tersedia, nama kolom, struktur direktori, format template, data aktual, dan seluruh hasil perhitungan harus diperiksa sebelum laporan final disusun.

## 10. Catatan Verifikasi Angka pada Pedoman

Angka konstanta pada hasil ekstraksi teks PDF perlu diperiksa kembali terhadap tampilan asli halaman prosedur (halaman 3), terutama:

- Viskositas toluena \(\eta^*\), yang pada ekstraksi teks terbaca sebagai `5,58. 104 kg m-1 s-1`.
- Konstanta \(K\), yang pada ekstraksi teks terbaca sebagai `12.103 ml/g`.
- Eksponen \(a=0,71\).

Notasi desimal, pangkat sepuluh, dan satuan tidak boleh ditafsirkan hanya dari hasil OCR. Nilai final harus diverifikasi secara visual dari PDF asli sebelum dimasukkan ke kode, perhitungan, dan laporan.

---

## Prinsip Utama Pengerjaan

**Tidak ada data, angka, grafik, sitasi, atau dokumentasi yang boleh dibuat seolah-olah merupakan hasil eksperimen aktual.** Seluruh hasil harus dapat ditelusuri ke data mentah, persamaan yang digunakan, sumber referensi yang terverifikasi, dan kode analisis yang dapat dijalankan ulang.
