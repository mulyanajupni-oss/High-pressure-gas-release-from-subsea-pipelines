# Subsea Pipeline Gas Release → Underwater Plume → Atmospheric Dispersion

## 1. Deskripsi

Notebook `Subsea_Gas_Release_Atmospheric_Dispersion_Model.ipynb`
merupakan **reduced-order engineering screening model** untuk
menggambarkan rangkaian konsekuensi kebocoran gas bertekanan tinggi dari
subsea pipeline hingga penyebaran gas di atmosfer setelah mencapai
permukaan laut.

Model disusun dengan mengacu pada pendekatan dan skenario dalam Cassano
et al. (2023), tetapi **bukan replikasi model CFD dalam paper
tersebut**. Notebook ditujukan untuk pembelajaran, eksplorasi skenario,
dan studi sensitivitas awal.

Rangkaian proses yang dimodelkan:

1.  Pelepasan gas melalui lubang kebocoran subsea (*compressible gas
    discharge*).
2.  Penurunan tekanan dan inventori gas dalam pipeline (*lumped
    transient blowdown*).
3.  Kenaikan gelembung gas di kolom air dan pelarutan gas
    (*parameterised underwater plume*).
4.  Perkiraan laju gas yang mencapai permukaan laut.
5.  Dispersi gas di atmosfer menggunakan model Gaussian plume.
6.  Visualisasi konsentrasi gas serta kontur LFL dan UFL.

## 2. Dasar Referensi

Referensi utama:

Cassano, K., Pierro, A., Froio, G., Perini, R., Farinelli, P., De Marco,
G., & Caravella, A. (2023). *High-pressure gas release from subsea
pipelines: Multiphase modelling and CFD simulation for consequences
analysis in risk assessment*. Journal of Loss Prevention in the Process
Industries, 81, 104962. https://doi.org/10.1016/j.jlp.2022.104962

Paper membahas pelepasan gas alam bertekanan tinggi dari subsea pipeline
dengan pemodelan tiga fase (gas, air laut, dan udara), pendekatan
multiphase Euler--Euler yang dikombinasikan dengan Volume of Fluid
(VOF), serta simulasi CFD menggunakan OpenFOAM. Paper juga menggunakan
Peng--Robinson equation of state (EOS) untuk properti gas bertekanan
tinggi.

Notebook ini menggunakan persamaan dan konsep yang disederhanakan untuk
membangun model screening yang transparan dan mudah diubah. Persamaan
multiphase CFD dan Peng--Robinson EOS dari paper tidak diselesaikan
secara langsung di notebook.

## 3. Struktur Model

  -----------------------------------------------------------------------
  Tahap                   Proses                  Pendekatan dalam
                                                  notebook
  ----------------------- ----------------------- -----------------------
  1                       Kondisi awal dan        Tekanan absolut
                          tekanan eksternal       pipeline dan tekanan
                                                  hidrostatik air laut

  2                       Kebocoran subsea        Persamaan aliran gas
                                                  kompresibel melalui
                                                  orifice; pemeriksaan
                                                  choked/subcritical flow

  3                       Blowdown pipeline       Neraca inventori gas
                                                  dengan asumsi tekanan
                                                  dan temperatur seragam

  4                       Plume bawah laut        Faktor gas yang
                                                  bertahan hingga
                                                  permukaan berdasarkan
                                                  fungsi eksponensial

  5                       Sumber gas di permukaan Laju gas hasil
                                                  perkalian laju
                                                  kebocoran dan fraksi
                                                  gas yang mencapai
                                                  permukaan

  6                       Dispersi atmosfer       Gaussian plume dengan
                                                  parameter dispersi
                                                  Pasquill--Gifford
                                                  sederhana

  7                       Konsekuensi             Profil konsentrasi dan
                          flammability            kontur LFL/UFL
  -----------------------------------------------------------------------

### 3.1 Subsea gas discharge

Model menghitung laju massa gas melalui lubang kebocoran menggunakan
formulasi orifice kompresibel. Tekanan yang digunakan adalah tekanan
absolut. Model menentukan apakah aliran berada pada kondisi *choked*
atau *subcritical* berdasarkan rasio tekanan hilir terhadap tekanan
hulu.

Properti gas menggunakan pendekatan sederhana dengan nilai molecular
weight, heat-capacity ratio (`gamma`), dan compressibility factor (`Z`)
yang konstan. Ini berbeda dari penggunaan Peng--Robinson EOS dalam
paper.

### 3.2 Pipeline blowdown

Inventori awal gas dihitung dari volume pipeline, tekanan, temperatur,
molecular weight, dan compressibility factor. Penurunan inventori
dihitung secara bertahap berdasarkan laju kebocoran pada setiap time
step.

Model mengasumsikan tekanan dan temperatur seragam di seluruh segmen
pipeline. Karena itu, panjang pipeline yang dimasukkan sebaiknya
mewakili **segmen yang benar-benar terisolasi**, bukan otomatis seluruh
panjang rute pipeline.

### 3.3 Underwater plume dan gas dissolution

Gas yang mencapai permukaan diperkirakan dengan hubungan:

\[ f\_{`\mathrm{surface}`{=tex}} = `\exp`{=tex}(-H/L_d) \]

dengan:

-   `H` = kedalaman air (m).
-   `Ld` = effective dissolution length scale (m).
-   `f_surface` = fraksi gas yang diasumsikan mencapai permukaan.

Waktu kenaikan karakteristik gelembung diperkirakan dengan:

\[ t_r = H/u_b \]

dengan `ub` adalah bubble rise velocity (m/s).

Persamaan tersebut merupakan pendekatan parameterik. Model ini tidak
menyelesaikan ukuran gelembung, entrainment, perpindahan massa gas-air
secara rinci, pembentukan hydrate, maupun defleksi plume oleh arus laut.

### 3.4 Atmospheric gas dispersion

Gas yang mencapai permukaan diperlakukan sebagai sumber atmosfer
ekuivalen. Penyebaran dihitung dengan Gaussian plume untuk kondisi angin
dan atmosfer yang disederhanakan. Notebook menampilkan konsentrasi pada
garis tengah plume dan medan konsentrasi dua dimensi.

Nilai LFL dan UFL default adalah 5 vol% dan 15 vol%, masing-masing
sebagai nilai representatif methane sebagaimana digunakan dalam konteks
paper. Nilai tersebut harus diverifikasi terhadap komposisi gas aktual
sebelum digunakan dalam studi konsekuensi.

## 4. Persyaratan Perangkat Lunak

Notebook dibuat menggunakan Python dan pustaka berikut:

-   Python 3.9 atau versi yang lebih baru direkomendasikan.
-   Jupyter Notebook atau JupyterLab.
-   NumPy
-   pandas
-   Matplotlib

Instalasi pustaka melalui terminal atau command prompt:

``` bash
python -m pip install numpy pandas matplotlib jupyter
```

## 5. Cara Menjalankan Notebook

1.  Unduh file `Subsea_Gas_Release_Atmospheric_Dispersion_Model.ipynb`.

2.  Pastikan Python dan pustaka pada bagian 4 sudah terpasang.

3.  Buka terminal pada folder tempat notebook disimpan.

4.  Jalankan:

    ``` bash
    jupyter notebook
    ```

    Alternatifnya, buka notebook melalui JupyterLab:

    ``` bash
    jupyter lab
    ```

5.  Buka file notebook.

6.  Periksa dan ubah parameter pada bagian **2. Editable scenario
    inputs**.

7.  Jalankan seluruh cell secara berurutan dari atas ke bawah (*Run
    All*).

8.  Periksa tabel, grafik, dan hasil sensitivitas yang dihasilkan.

Disarankan menjalankan ulang seluruh cell setiap kali parameter input
diubah agar seluruh hasil menggunakan satu set skenario yang konsisten.

## 6. Parameter Input Utama

Parameter dapat diedit pada dataclass `Inputs` di bagian **2. Editable
scenario inputs**.

  ------------------------------------------------------------------------------
  Kelompok                Parameter                      Keterangan
  ----------------------- ------------------------------ -----------------------
  Pipeline/gas            `p_line_barg`                  Tekanan awal pipeline
                                                         (barg)

  Pipeline/gas            `t_gas_C`                      Temperatur gas pada
                                                         lokasi kebocoran (°C)

  Pipeline/gas            `pipeline_ID_m`                Diameter dalam pipeline
                                                         (m)

  Pipeline/gas            `pipeline_length_m`            Panjang segmen pipeline
                                                         yang dimodelkan (m)

  Pipeline/gas            `leak_diameter_m`              Diameter ekuivalen
                                                         lubang kebocoran (m)

  Pipeline/gas            `discharge_coefficient`        Koefisien discharge
                                                         orifice

  Pipeline/gas            `molecular_weight_kg_mol`      Molecular weight gas
                                                         (kg/mol)

  Pipeline/gas            `gamma`                        Rasio specific heat

  Pipeline/gas            `compressibility_Z`            Faktor kompresibilitas
                                                         gas

  Lingkungan              `water_depth_m`                Kedalaman air pada
                                                         titik kebocoran (m)

  Lingkungan              `seawater_density_kg_m3`       Densitas air laut
                                                         (kg/m³)

  Lingkungan              `seawater_temperature_C`       Temperatur air laut
                                                         (°C); dicatat sebagai
                                                         input, belum digunakan
                                                         dalam perhitungan plume

  Lingkungan              `sea_current_m_s`              Kecepatan arus laut
                                                         (m/s); dicatat sebagai
                                                         input skenario, belum
                                                         mengubah geometri plume

  Lingkungan              `wind_speed_m_s`               Kecepatan angin (m/s)

  Lingkungan              `air_temperature_C`            Temperatur udara ambien
                                                         (°C)

  Plume bawah laut        `dissolution_length_scale_m`   Parameter skala
                                                         pelarutan efektif (m)

  Plume bawah laut        `bubble_rise_velocity_m_s`     Kecepatan kenaikan
                                                         gelembung (m/s)

  Plume bawah laut        `surface_capture_fraction`     Fraksi gas ke permukaan
                                                         yang ditentukan
                                                         langsung; nilai 0
                                                         mengaktifkan
                                                         perhitungan
                                                         eksponensial

  Atmosfer                `stability_class`              Kelas stabilitas
                                                         Pasquill A--F

  Atmosfer                `release_height_m`             Ketinggian sumber
                                                         ekuivalen di atas
                                                         permukaan laut (m)

  Simulasi                `duration_s`                   Durasi simulasi
                                                         blowdown (s)

  Simulasi                `time_step_s`                  Interval waktu
                                                         perhitungan (s)

  Flammability            `LFL_vol_fraction`             Lower Flammable Limit
                                                         dalam fraksi volume

  Flammability            `UFL_vol_fraction`             Upper Flammable Limit
                                                         dalam fraksi volume
  ------------------------------------------------------------------------------

**Catatan:** `seawater_temperature_C` dan `sea_current_m_s` tersedia
sebagai parameter skenario, tetapi belum terhubung ke korelasi fisik
plume. Jangan menganggap perubahan nilai kedua parameter tersebut
otomatis mengubah hasil plume bawah laut.

## 7. Output yang Dihasilkan

Notebook menghasilkan beberapa keluaran utama:

1.  **Kondisi awal:** tekanan absolut pipeline, tekanan eksternal pada
    kedalaman kebocoran, luas lubang kebocoran, dan volume internal
    pipeline.
2.  **Laju kebocoran awal:** laju massa gas (kg/s) dan indikasi rezim
    aliran (*choked* atau *subcritical*).
3.  **Profil blowdown:** tabel dan grafik tekanan pipeline, inventori
    gas, serta laju pelepasan terhadap waktu.
4.  **Perilaku plume bawah laut:** fraksi gas yang diasumsikan mencapai
    permukaan, waktu kenaikan gelembung karakteristik, dan laju gas di
    permukaan.
5.  **Dispersi atmosfer:** grafik konsentrasi gas pada garis tengah
    plume terhadap jarak downwind.
6.  **Peta konsentrasi 2D:** kontur konsentrasi gas, termasuk garis LFL
    dan UFL.
7.  **Analisis sensitivitas:** tabel dan grafik pengaruh kedalaman air,
    diameter kebocoran, dan kecepatan angin terhadap hasil screening.
    Kecepatan arus dicantumkan dalam tabel skenario tetapi belum
    memengaruhi perhitungan plume.

Jarak LFL yang dihitung merupakan jarak pada garis tengah plume
berdasarkan model Gaussian yang digunakan. Jarak tersebut bukan radius
aman, jarak evakuasi, atau batas zona bahaya yang telah tervalidasi.

## 8. Benchmark terhadap Paper

Notebook mencantumkan contoh hasil CFD yang dilaporkan Cassano et
al. (2023) sebagai pembanding kualitatif, antara lain:

  -----------------------------------------------------------------------
       Kedalaman air Skenario                    Angin      Panjang plume
                     pelepasan                             flammable yang
                     dalam paper                               dilaporkan
  ------------------ -------------- ------------------ ------------------
                15 m Small break,                2 m/s      sekitar 230 m
                     1.5% design                       
                     flow                              

                15 m Small break,               10 m/s    sekitar 204.5 m
                     1.5% design                       
                     flow                              

                15 m Full bore                   2 m/s      sekitar 461 m

                15 m Full bore                  10 m/s      sekitar 432 m

                55 m Small break,                2 m/s      sekitar 336 m
                     1.5% design                       
                     flow                              

                55 m Small break,               10 m/s      sekitar 384 m
                     1.5% design                       
                     flow                              

                55 m Full bore                   2 m/s      sekitar 457 m

                55 m Full bore                  10 m/s      sekitar 441 m
  -----------------------------------------------------------------------

Angka tersebut adalah hasil CFD untuk konfigurasi dan asumsi spesifik
paper, bukan nilai generik. Hasil notebook tidak diharapkan sama karena
model fisiknya berbeda dan tidak menyelesaikan interaksi gas-air-udara
secara terkopel.

## 9. Asumsi dan Batasan Penting

Notebook ini hanya untuk **screening awal dan eksplorasi sensitivitas**.
Batasan utamanya:

-   Properti gas disederhanakan dengan `Z`, molecular weight, dan
    `gamma` konstan; belum menggunakan compositional Peng--Robinson EOS.
-   Model blowdown menggunakan inventori terpusat dan mengasumsikan
    tekanan serta temperatur seragam.
-   Belum memodelkan propagasi gelombang tekanan, pressure drop
    sepanjang pipa, profil elevasi, atau dinamika penutupan isolation
    valve.
-   Fraksi gas yang mencapai permukaan ditentukan oleh korelasi
    eksponensial sederhana dan belum divalidasi.
-   Bubble size distribution, plume entrainment, gas solubility, hydrate
    formation, stratifikasi, gelombang, seabed geometry, serta pengaruh
    vektor arus belum dimodelkan secara rinci.
-   Gaussian plume mengasumsikan kondisi atmosfer yang disederhanakan,
    angin relatif stabil, dan area terbuka tanpa halangan.
-   Near-field jet momentum, platform congestion, modul proses, struktur
    offshore, dan plume puffing/transien tidak diselesaikan.
-   Konversi konsentrasi ke volume fraction menggunakan pendekatan gas
    ideal pada kondisi ambien.
-   LFL/UFL aktual bergantung pada komposisi gas; nilai methane tidak
    otomatis berlaku untuk semua natural gas.

## 10. Penggunaan yang Tidak Diperbolehkan Tanpa Validasi

**Jangan menggunakan hasil notebook ini sebagai satu-satunya dasar
untuk:**

-   Penetapan safety atau hazardous area exclusion zone.
-   Penentuan jarak evakuasi atau keputusan emergency response.
-   Desain proteksi, layout fasilitas, atau penentuan lokasi peralatan.
-   Penilaian flash fire, explosion, atau konsekuensi kebakaran secara
    final.
-   QRA, FERA, atau penerimaan risiko proyek secara final.

Untuk penggunaan tersebut diperlukan data aktual, model konsekuensi yang
tervalidasi, analisis ketidakpastian, serta pemeriksaan independen oleh
personel kompeten. Pertimbangkan CFD multiphase untuk plume bawah laut
dan model dispersi atmosfer yang tervalidasi untuk kondisi offshore yang
relevan.

## 11. Rekomendasi Pengembangan Lanjutan

Untuk meningkatkan tingkat ketelitian model, pengembangan berikut dapat
dipertimbangkan:

1.  Integrasi compositional Peng--Robinson EOS untuk properti gas
    aktual.
2.  Model transient blowdown yang mempertimbangkan segmentasi pipeline,
    pressure drop, isolation logic, dan valve closure time.
3.  Model underwater bubble plume yang tervalidasi, termasuk
    dissolution, entrainment, bubble-size distribution, hydrate
    formation, dan arus laut.
4.  Penggunaan kondisi permukaan laut sebagai sumber atmosfer yang
    berubah terhadap waktu.
5.  Integrasi dengan model atmospheric dispersion/CFD yang sesuai untuk
    jet release dan geometri fasilitas offshore.
6.  Kalibrasi dan validasi terhadap data eksperimen, hasil CFD, atau
    data lapangan yang relevan.
7.  Analisis sensitivitas dan ketidakpastian untuk parameter yang paling
    berpengaruh.

## 12. Struktur Cell Notebook

  Bagian notebook   Isi
  ----------------- -----------------------------------------------------------
  1                 Referensi paper dan pilihan pemodelan
  2                 Input skenario yang dapat diedit
  3                 Konstanta fisik dan tekanan hidrostatik
  4                 Model aliran gas kompresibel
  5                 Transient pipeline blowdown
  6                 Plume bawah laut dan dissolution
  7                 Sumber gas di permukaan dan dispersi atmosfer
  8                 Medan konsentrasi atmosfer 2D dan kontur flammability
  9                 Sensitivitas kedalaman, ukuran kebocoran, angin, dan arus
  10                Benchmark kualitatif terhadap paper
  11                Checklist engineering review
  12                Referensi

## 13. Referensi

Cassano, K., Pierro, A., Froio, G., Perini, R., Farinelli, P., De Marco,
G., & Caravella, A. (2023). *High-pressure gas release from subsea
pipelines: Multiphase modelling and CFD simulation for consequences
analysis in risk assessment*. Journal of Loss Prevention in the Process
Industries, 81, 104962. https://doi.org/10.1016/j.jlp.2022.104962

------------------------------------------------------------------------

**Disclaimer:** Pengguna bertanggung jawab memastikan kesesuaian data
input, asumsi, metode, dan hasil terhadap tujuan studi. Hasil model ini
bukan pengganti engineering assessment, validated consequence modelling,
atau independent technical review.
