# Dokumentasi Analisis Data Viskositas Polimer

## 1. Identitas Analisis
- **Eksperimen:** Penentuan Berat Molekul Polistirena (PS) dengan Metode Viskositas
- **Mata Kuliah:** Fisika Eksperimen (Laboratorium Fisika Material)
- **Institusi:** Departemen Fisika, Fakultas Sains dan Teknologi, Universitas Airlangga
- **Berkas Notebook:** `Analisis_Data_Viskositas_Polimer.ipynb`
- **Berkas Data Mentah:** `Template_Input_Data_Viskositas_PS (1).xlsx`
- **Berkas Data Olahan:** `Hasil_Olahan_Data_Viskositas_PS.xlsx` dan `Hasil_Olahan_Data_Viskositas_PS.csv`

---

## 2. Parameter Fisik dan Instrumen
Berdasarkan modul praktikum dan parameter eksperimen aktual:
- **Pelarut:** Toluena murni
- **Viskositas pelarut ($\eta^*$):** $0{,}000558\text{ Pa}\cdot\text{s} = 5{,}58 \times 10^{-4}\text{ kg}\cdot\text{m}^{-1}\cdot\text{s}^{-1}$ pada suhu kerja ($25\text{--}30^\circ\text{C}$, spesifik $27{,}5^\circ\text{C}$)
- **Konstanta Mark--Houwink ($K$):** $0{,}012\text{ mL/g} = 12 \times 10^{-3}\text{ mL/g}$
- **Eksponen Mark--Houwink ($a$):** $0{,}71$
- **Instrumen:** Viskosimeter kapiler Ostwald dan stopwatch digital

---

## 3. Landasan Teori dan Persamaan

### 3.1 Pendekatan Viskositas Ostwald
Pada viskosimeter Ostwald, laju aliran laminar memenuhi hukum Hagen--Poiseuille:
$$\eta = \frac{\pi \Delta P r^4 t}{8 L V} = \frac{\pi \rho g h r^4 t}{8 L V}$$

Untuk larutan polimer encer, massa jenis larutan didekati sama dengan massa jenis pelarut murni ($\rho \approx \rho^*$). Dengan rasio geometri viskosimeter yang identik, viskositas larutan dihitung melalui perbandingan waktu alir:
$$\eta \approx \eta^* \frac{t}{t^*}$$

### 3.2 Viskositas Spesifik
Peningkatan viskositas relatif akibat keberadaan rantai makromolekul polimer dinyatakan sebagai:
$$\eta_{sp} = \frac{\eta - \eta^*}{\eta^*} = \frac{t - t^*}{t^*}$$

### 3.3 Viskositas Reduksi
Viskositas reduksi menormalisasi kenaikan viskositas terhadap konsentrasi polimer $c$:
$$\eta_{red} = \frac{\eta_{sp}}{c}$$

Satuan konsentrasi dinyatakan dalam $\text{g/100 mL}$ ($\text{g/dL}$) dan dikonversi ke $\text{g/mL}$ ($1\text{ g/100 mL} = 0{,}01\text{ g/mL}$) untuk konsistensi dimensi konstanta Mark--Houwink.

### 3.4 Ekstrapolasi Viskositas Intrinsik
Viskositas intrinsik $[\eta]$ diperoleh pada batas pengenceran tak terhingga ($c \to 0$):
$$[\eta] = \lim_{c \to 0} \frac{\eta_{sp}}{c}$$

Menurut persamaan Huggins:
$$\eta_{red} = [\eta] + k_H [\eta]^2 c$$
Pendekatan regresi linear sederhana:
$$\eta_{red} = mc + b$$
dengan intersep $b$ pada sumbu ordinat ($c = 0$) mengestimasi nilai $[\eta]$.

### 3.5 Persamaan Mark--Houwink
Hubungan semi-empiris Mark--Houwink menghubungkan viskositas intrinsik dengan berat molekul viskositas-rata-rata ($M_v$):
$$[\eta] = K M^a \implies M = \left(\frac{[\eta]}{K}\right)^{1/a}$$

---

## 4. Tahapan Analisis dalam Notebook

Notebook `Analisis_Data_Viskositas_Polimer.ipynb` disusun dalam 16 tahapan modular:
1. **Judul dan Tujuan:** Menetapkan ruang lingkup saintifik pengolahan data.
2. **Dasar Persamaan:** Menjabarkan rumus analitis yang digunakan.
3. **Import Library:** Memuat `numpy`, `pandas`, `matplotlib`, dan `pathlib`.
4. **Memuat Data:** Membaca lembar kerja `Data_Pengukuran` dan `Parameter`.
5. **Membaca Data Excel:** Menampilkan struktur data mentah 45 baris pengamatan (5 sampel $\times$ 9 ulangan).
6. **Pemeriksaan Data:** Memvalidasi ketiadaan nilai kosong, nilai non-positif, dan tipe data.
7. **Validasi Data:** Menghitung statistik deskriptif waktu alir ($n$, rerata, standar deviasi).
8. **Perhitungan Viskositas:** Menetapkan baseline waktu alir pelarut $t^*$.
9. **Kalkulasi $\eta$, $\eta_{sp}$, dan $\eta_{red}$:** Mengaplikasikan persamaan rasio waktu alir dan normalisasi konsentrasi.
10. **Regresi Linear:** Melakukan fitting derajat 1 untuk $\eta_{red}$ terhadap $c$.
11. **Evaluasi Regresi:** Menganalisis regresi 4 titik global dan regresi regime encer ($C1\text{--}C2$).
12. **Penentuan Berat Molekul:** Menghubungkan intersep $[\eta]$ dengan parameter Mark--Houwink.
13. **Kalkulasi Mark--Houwink:** Menghitung nilai numerik berat molekul $M$.
14. **Visualisasi:** Menyiapkan konfigurasi grafik publikasi beresolusi tinggi (300 DPI).
15. **Grafik Utama:** Menyimpan `Grafik_Viskositas_Reduksi` dan `Grafik_Waktu_Alir_PS` dalam format PNG dan PDF.
16. **Ringkasan Hasil:** Menyajikan tabel rekapitulasi akhir dan simpulan analitis.

---

## 5. Ringkasan Hasil Numerik

| Sampel | Konsentrasi $c$ (g/100 mL) | Waktu Alir $t$ (s) | Viskositas $\eta$ ($10^{-4}\text{ Pa}\cdot\text{s}$) | Viskositas Spesifik $\eta_{sp}$ | Viskositas Reduksi $\eta_{red}$ (dL/g) |
|---|---|---|---|---|---|
| Pelarut (Toluena) | 0 | $7{,}1867 \pm 0{,}1858$ | $5{,}5800$ | 0 | — |
| C1 | 0,5 | $7{,}7667 \pm 0{,}2249$ | $6{,}0302$ | 0,0807 | 0,1614 |
| C2 | 1,0 | $8{,}8500 \pm 0{,}3480$ | $6{,}8716$ | 0,2314 | 0,2314 |
| C3 | 1,5 | $13{,}3856 \pm 0{,}0841$ | $10{,}3933$ | 0,8626 | 0,5750 |
| C4 | 2,0 | $22{,}2756 \pm 0{,}2371$ | $17{,}2969$ | 2,0996 | 1,0498 |

- **Regresi Linear 4 Titik:** $\eta_{red} = 0{,}6017 c - 0{,}2478$ ($R^2 = 0{,}9152$). Intersep negatif mencerminkan efek kelengkungan ke atas pada konsentrasi semipekat ($c \ge 1{,}5\text{ g/100 mL}$) akibat *chain entanglement*.
- **Regime Encer ($C1\text{--}C2$):** $[\eta] = 0{,}0914\text{ dL/g} = 9{,}1373\text{ mL/g}$.
- **Berat Molekul ($M_v$):** $M_v = (9{,}1373 / 0{,}012)^{1 / 0{,}71} \approx 11.445{,}71\text{ g/mol} \approx 11{,}45\text{ kg/mol}$.
