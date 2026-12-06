# ANALISIS FISIKA A3
## All-Sky Point Source Search pada Data Neutrino IceCube 10 Tahun

## 1. Pendahuluan

IceCube Neutrino Observatory merupakan detektor neutrino yang terletak di bawah permukaan es di Kutub Selatan. Detektor ini dirancang untuk mengamati neutrino berenergi tinggi yang berasal dari berbagai proses astrofisika. Neutrino memiliki interaksi yang sangat lemah dengan materi sehingga dapat menempuh jarak kosmik yang sangat jauh tanpa banyak mengalami gangguan. Karakteristik tersebut menjadikan neutrino sebagai salah satu pembawa informasi penting untuk mempelajari fenomena astrofisika berenergi tinggi.

Salah satu metode yang digunakan dalam analisis data IceCube adalah *point source search*, yaitu pencarian kemungkinan sumber neutrino berdasarkan distribusi arah kedatangan peristiwa (*event*) pada langit. Analisis dilakukan dengan membandingkan distribusi data pengamatan terhadap model latar belakang (*background*) dan model yang mengandung kontribusi sinyal dari suatu sumber.

Pada proyek ini, kelompok A3 melakukan analisis *all-sky point source search* menggunakan data publik IceCube selama 10 tahun. Analisis difokuskan pada pemetaan nilai *Test Statistic* (TS) di seluruh langit, identifikasi lima kandidat hotspot dengan nilai TS tertinggi, serta perbandingan posisi hotspot dengan koordinat sumber astrofisika NGC 1068.

Tujuan analisis fisika ini adalah memahami distribusi spasial kandidat sinyal neutrino, mengevaluasi hubungan antara hotspot hasil pemindaian dengan sumber astrofisika yang telah diketahui, serta mengidentifikasi keterbatasan metode analisis yang digunakan.

## 2. Metodologi Analisis

### 2.1. All-Sky Scan

Analisis dilakukan dengan membagi langit menjadi sejumlah titik pengamatan berdasarkan koordinat ekuatorial, yaitu *Right Ascension* (RA) dan *Declination* (Dec). Pemindaian dilakukan pada rentang RA 0°–355° dan Dec −85° hingga +85° dengan interval 5°.

Dengan konfigurasi tersebut, jumlah titik pemindaian adalah:

- Jumlah titik RA = 72
- Jumlah titik Dec = 35
- Total titik pemindaian = 72 × 35 = 2.520 titik

Batas deklinasi ±85° digunakan untuk menghindari daerah yang terlalu dekat dengan kutub langit, tempat koordinat RA menjadi kurang representatif secara geometris.

Pada setiap titik pemindaian, dilakukan penghitungan nilai *Test Statistic* untuk mengevaluasi apakah distribusi event lebih sesuai dengan model yang hanya mengandung background atau model yang mengandung background dan sinyal.

Nilai TS didefinisikan sebagai:

$$
TS = 2\ln\left(\frac{\mathcal{L}_{s+b}}{\mathcal{L}_{b}}\right)
$$

dengan:

- $\mathcal{L}_{s+b}$ adalah likelihood maksimum untuk model signal + background.
- $\mathcal{L}_{b}$ adalah likelihood untuk model background saja.

Nilai TS yang lebih besar menunjukkan bahwa model signal + background memberikan kecocokan yang lebih baik terhadap data dibandingkan model background saja. Namun, nilai TS yang tinggi belum secara langsung membuktikan keberadaan sumber neutrino astrofisika karena signifikansi statistik dan kemungkinan fluktuasi background tetap perlu diperhitungkan.

### 2.2. Identifikasi Lima Hotspot Tertinggi

Setelah seluruh titik langit dipindai, hasil TS diurutkan dari nilai tertinggi hingga terendah. Lima titik dengan nilai TS tertinggi kemudian dipilih sebagai kandidat hotspot.

Parameter yang digunakan untuk membandingkan setiap hotspot meliputi:

- RA: posisi hotspot dalam koordinat ekuatorial.
- Dec: posisi hotspot dalam koordinat ekuatorial.
- TS: nilai *Test Statistic*.
- $n_s$: estimasi jumlah event yang berkontribusi terhadap sinyal berdasarkan model likelihood.

Pemilihan lima hotspot tertinggi bertujuan untuk mengidentifikasi daerah langit yang menunjukkan kecocokan relatif lebih baik terhadap model signal + background.

### 2.3. Perbandingan Posisi Hotspot dengan NGC 1068

NGC 1068 merupakan galaksi aktif yang menjadi salah satu kandidat sumber neutrino astrofisika. Oleh karena itu, posisi NGC 1068 digunakan sebagai acuan untuk mengevaluasi kedekatan spasial hotspot hasil pemindaian.

Koordinat NGC 1068 yang digunakan adalah:

$$
RA_{\mathrm{NGC1068}} = 40.6696^\circ
$$

$$
Dec_{\mathrm{NGC1068}} = -0.0133^\circ
$$

Jarak sudut antara hotspot dan NGC 1068 dihitung menggunakan hubungan kosinus bola:

$$
\cos\theta =
\sin\delta_1\sin\delta_2+
\cos\delta_1\cos\delta_2\cos(\alpha_1-\alpha_2)
$$

Sehingga:

$$
\theta =
\cos^{-1}\left[
\sin\delta_1\sin\delta_2+
\cos\delta_1\cos\delta_2\cos(\alpha_1-\alpha_2)
\right]
$$

dengan $\theta$ merupakan jarak sudut antara dua posisi, $\alpha$ menyatakan RA, dan $\delta$ menyatakan Dec.

Sebagai contoh, jarak sudut antara hotspot pertama (RA = 335°, Dec = 0°) dan NGC 1068 dihitung dengan memasukkan kedua koordinat tersebut ke persamaan jarak sudut. Hasilnya diperoleh sebesar sekitar 65.670°.

Perhitungan yang sama dilakukan terhadap seluruh lima hotspot untuk mengetahui kandidat yang memiliki jarak sudut paling dekat dengan NGC 1068.



### 2.4. Analisis Likelihood dan Test Statistic

Nilai TS digunakan untuk mengukur perbandingan kecocokan antara model signal + background dan model background saja. Berdasarkan definisi TS, persamaan yang digunakan adalah $TS = 2\ln\left(\frac{\mathcal{L}_{s+b}}{\mathcal{L}_{b}}\right)$.

Persamaan tersebut dapat dituliskan kembali menjadi $\Delta\ln\mathcal{L} = \frac{TS}{2}$, dengan $\Delta\ln\mathcal{L} = \ln\mathcal{L}_{s+b} - \ln\mathcal{L}_{b}$.

Untuk hotspot dengan nilai TS tertinggi sebesar 12.689, diperoleh:

$\Delta\ln\mathcal{L} = \frac{12.689}{2} = 6.3445$

Rasio likelihood dapat diturunkan dari hubungan tersebut:

$\frac{\mathcal{L}_{s+b}}{\mathcal{L}_{b}} = e^{6.3445}$

Sehingga diperoleh:

$\frac{\mathcal{L}_{s+b}}{\mathcal{L}_{b}} \approx 569.35$

Hasil tersebut menunjukkan bahwa berdasarkan nilai TS yang diperoleh, likelihood maksimum model signal + background secara matematis memiliki rasio sekitar 569.35 terhadap likelihood model background saja pada posisi hotspot pertama.

Perhitungan ini merupakan transformasi matematis dari nilai TS yang telah diperoleh melalui program, bukan penghitungan ulang nilai likelihood secara independen. Nilai likelihood absolut masing-masing model tidak dapat ditentukan hanya dari nilai TS tanpa informasi tambahan mengenai hasil fungsi likelihood.

### 2.5. Evaluasi Signifikansi Statistik

Nilai TS yang diperoleh dari pemindaian seluruh langit merupakan ukuran kecocokan model pada setiap posisi pengamatan. Akan tetapi, karena pemindaian dilakukan pada 2.520 titik, terdapat kemungkinan bahwa salah satu titik menghasilkan nilai TS tinggi akibat fluktuasi statistik background.

Oleh karena itu, signifikansi lokal perlu dibedakan dari signifikansi global atau *post-trial significance*. Signifikansi global mempertimbangkan peluang memperoleh nilai TS maksimum yang sama atau lebih tinggi ketika seluruh proses pemindaian dilakukan pada data yang tidak mengandung sinyal sumber.

Evaluasi tersebut dapat dilakukan melalui metode *pseudo-experiment*, yaitu dengan melakukan pengacakan RA pada data sambil mempertahankan informasi deklinasi dan ketidakpastian sudut setiap event. Selanjutnya, pemindaian ulang dilakukan untuk memperoleh distribusi nilai TS maksimum dari data hasil pengacakan.

Dalam analisis ini, jumlah pseudo-experiment yang digunakan masih sangat terbatas, yaitu satu kali percobaan (M = 1). Oleh karena itu, hasilnya belum dapat digunakan untuk memperoleh estimasi signifikansi global yang andal.

## 3. Hasil dan Pembahasan

### 3.1. Hasil Identifikasi Lima Hotspot Tertinggi

Hasil pemindaian seluruh langit menghasilkan lima kandidat hotspot dengan nilai TS tertinggi sebagai berikut.

| Peringkat | RA (°) | Dec (°) | TS | $n_s$ |
|---|---:|---:|---:|---:|
| 1 | 335 | 0 | 12.689 | 40.907 |
| 2 | 75 | -75 | 12.364 | 19.612 |
| 3 | 40 | 25 | 10.840 | 36.686 |
| 4 | 130 | -75 | 9.073 | 15.704 |
| 5 | 345 | -75 | 8.322 | 16.296 |

Berdasarkan tabel tersebut, hotspot dengan nilai TS tertinggi berada pada koordinat RA = 335° dan Dec = 0°, dengan TS sebesar 12.689 dan estimasi jumlah event sinyal sebesar 40.907.

Hotspot kedua berada pada RA = 75° dan Dec = −75° dengan TS sebesar 12.364. Sementara itu, hotspot ketiga berada pada RA = 40° dan Dec = 25° dengan TS sebesar 10.840.

Perbedaan nilai TS menunjukkan bahwa tingkat kecocokan model signal + background terhadap data tidak sama pada setiap posisi langit. Hotspot pertama memiliki nilai TS tertinggi, tetapi hal tersebut tidak secara langsung menunjukkan bahwa posisi tersebut merupakan sumber neutrino astrofisika yang sebenarnya.

Nilai $n_s$ juga perlu dipahami sebagai estimasi parameter sinyal dalam model likelihood, bukan jumlah event yang telah dipastikan berasal dari sumber astrofisika tertentu.

### 3.2. Distribusi Spasial Hotspot pada Peta TS

Peta TS digunakan untuk memperlihatkan distribusi nilai *Test Statistic* pada seluruh titik pemindaian langit. Representasi peta menggunakan proyeksi Mollweide sehingga distribusi spasial dapat diamati secara menyeluruh.

**Gambar 1.** Peta distribusi TS seluruh langit dengan lima hotspot tertinggi dan posisi NGC 1068.

![Peta TS seluruh langit A3](../results/figures/peta_ts_top5_ngc1068.png)

Berdasarkan peta tersebut, nilai TS tidak terdistribusi secara seragam pada seluruh wilayah langit. Terdapat beberapa daerah yang menunjukkan nilai TS relatif lebih tinggi dibandingkan daerah lainnya.

Lima hotspot tertinggi tersebar pada beberapa posisi yang berbeda. Tiga hotspot berada pada deklinasi −75°, satu hotspot berada pada deklinasi 0°, dan satu hotspot berada pada deklinasi +25°.

Sebaran tersebut menunjukkan bahwa kandidat hotspot hasil pemindaian tidak terkonsentrasi pada satu wilayah langit saja. Namun, pola dari lima titik tertinggi belum cukup untuk menyimpulkan adanya dominasi sinyal pada belahan langit tertentu. Interpretasi distribusi utara dan selatan perlu mempertimbangkan keseluruhan peta TS serta karakteristik background detektor.

### 3.3. Perbandingan Hotspot dengan NGC 1068

Perbandingan jarak sudut antara lima hotspot tertinggi dan posisi NGC 1068 menghasilkan nilai sebagai berikut.

| Peringkat | RA (°) | Dec (°) | TS | Jarak dari NGC 1068 (°) |
|---|---:|---:|---:|---:|
| 1 | 335 | 0 | 12.689 | 65.670 |
| 2 | 75 | -75 | 12.364 | 77.646 |
| 3 | 40 | 25 | 10.840 | 25.022 |
| 4 | 130 | -75 | 9.073 | 89.814 |
| 5 | 345 | -75 | 8.322 | 81.594 |

Berdasarkan hasil tersebut, hotspot ketiga merupakan kandidat yang memiliki jarak sudut paling dekat dengan NGC 1068, yaitu sekitar 25.022°. Meskipun demikian, jarak tersebut masih cukup jauh sehingga hotspot tersebut belum dapat dianggap berimpit dengan posisi NGC 1068.

Hotspot dengan TS tertinggi justru berada pada jarak sekitar 65.670° dari NGC 1068. Dengan demikian, hotspot yang memiliki nilai TS paling tinggi tidak selalu merupakan hotspot yang paling dekat dengan sumber astrofisika yang sedang diuji.

Untuk mengevaluasi posisi NGC 1068 secara lebih langsung, dilakukan pemeriksaan terhadap titik grid terdekat, yaitu RA = 40° dan Dec = 0°. Hasil yang diperoleh adalah:

- TS = 0.988
- $n_s$ = 11.158
- $p_{\mathrm{local,approx}}$ = 0.160

Nilai TS pada titik grid terdekat tersebut jauh lebih rendah dibandingkan nilai TS hotspot tertinggi. Hal ini menunjukkan bahwa pada hasil pemindaian A3, posisi yang berdekatan dengan NGC 1068 tidak menunjukkan kecocokan model signal + background yang setinggi hotspot pertama.

Namun, hasil tersebut tidak dapat digunakan untuk menyimpulkan bahwa NGC 1068 bukan sumber neutrino. Hasil ini hanya menunjukkan bahwa analisis A3 dengan konfigurasi dan metode yang digunakan belum menghasilkan hotspot kuat pada posisi NGC 1068.

Selain itu, jarak grid sebesar 5° menyebabkan resolusi spasial pemindaian masih cukup kasar. Posisi grid terdekat tidak selalu berimpit dengan koordinat sumber sebenarnya sehingga nilai TS pada satu titik grid belum sepenuhnya menggambarkan respons model pada posisi sumber yang tepat.

### 3.4. Interpretasi Distribusi Langit Utara dan Selatan

Distribusi event neutrino yang teramati oleh IceCube dipengaruhi oleh karakteristik detektor dan latar belakang atmosfer. Salah satu faktor penting adalah perbedaan kontribusi muon atmosfer antara wilayah langit utara dan selatan.

Pada wilayah langit utara, Bumi dapat berfungsi sebagai penyaring alami bagi sebagian besar muon atmosfer yang berasal dari atmosfer di atas detektor. Neutrino dapat melewati Bumi dan mencapai detektor karena interaksinya dengan materi relatif lemah. Oleh karena itu, pengamatan dari wilayah utara dapat memiliki kondisi background muon atmosfer yang berbeda dibandingkan wilayah selatan.

Sebaliknya, pada wilayah langit selatan, detektor dapat menerima kontribusi muon atmosfer secara langsung. Jumlah muon atmosfer yang besar dapat meningkatkan background dan membuat identifikasi neutrino astrofisika menjadi lebih sulit.

Namun, Bumi juga dapat menyerap sebagian neutrino dengan energi sangat tinggi. Akibatnya, sensitivitas detektor terhadap neutrino tidak hanya ditentukan oleh background, tetapi juga oleh energi neutrino dan arah kedatangannya.

Dalam hasil A3, tiga dari lima hotspot tertinggi berada pada deklinasi −75°, satu berada pada deklinasi 0°, dan satu berada pada deklinasi +25°. Distribusi ini memperlihatkan bahwa hotspot tertinggi muncul pada beberapa wilayah deklinasi.

Meskipun demikian, jumlah lima hotspot belum cukup untuk membuktikan adanya dominasi sinyal pada belahan langit selatan. Untuk menyimpulkan perbedaan distribusi utara dan selatan secara lebih kuat, diperlukan evaluasi terhadap keseluruhan distribusi TS, distribusi event, dan karakteristik background pada masing-masing wilayah.

### 3.5. Interpretasi Nilai Likelihood dan Test Statistic

Nilai TS tertinggi yang diperoleh dari pemindaian A3 adalah 12.689. Berdasarkan definisi TS, nilai tersebut dapat diubah menjadi selisih log-likelihood sebesar:

$$
\Delta\ln\mathcal{L}=6.3445
$$

Nilai tersebut menghasilkan rasio likelihood sekitar 569.35. Secara matematis, hasil ini menunjukkan bahwa model signal + background memberikan nilai likelihood maksimum yang lebih besar dibandingkan model background saja pada posisi hotspot pertama.

Meskipun demikian, rasio likelihood yang besar tidak dapat langsung diartikan sebagai probabilitas bahwa hotspot tersebut merupakan sumber neutrino astrofisika. Likelihood merupakan ukuran kecocokan model terhadap data, sedangkan probabilitas dan signifikansi statistik memerlukan evaluasi distribusi statistik yang sesuai.

Selain itu, karena nilai TS maksimum diperoleh setelah pemindaian pada banyak titik langit, kemungkinan terjadinya fluktuasi statistik akibat banyaknya titik yang diuji perlu diperhitungkan melalui analisis *post-trial*.

### 3.6. Perbedaan Signifikansi Lokal dan Post-Trial

Signifikansi lokal menggambarkan tingkat ketidakcocokan data terhadap hipotesis background saja pada satu posisi langit tertentu. Nilai ini belum memperhitungkan bahwa pemindaian dilakukan pada banyak posisi.

Sebaliknya, signifikansi global atau *post-trial significance* mempertimbangkan peluang memperoleh nilai TS maksimum yang sama atau lebih tinggi akibat fluktuasi background setelah seluruh proses pemindaian dilakukan.

Semakin banyak posisi yang diuji, semakin besar kemungkinan salah satu posisi menghasilkan nilai TS tinggi secara kebetulan. Oleh karena itu, signifikansi global umumnya lebih rendah daripada signifikansi lokal.

Pada analisis A3, evaluasi pseudo-experiment baru dilakukan sebanyak satu kali (M = 1). Jumlah tersebut belum memadai untuk membentuk distribusi statistik TS maksimum yang representatif. Dengan jumlah percobaan yang sangat sedikit, peluang memperoleh estimasi probabilitas global yang stabil menjadi terbatas.

Oleh sebab itu, nilai TS tertinggi sebesar 12.689 belum dapat diterjemahkan menjadi klaim signifikansi global yang kuat. Hasil pseudo-experiment pada tahap ini hanya dapat dipandang sebagai pemeriksaan awal, bukan sebagai pengukuran *post-trial significance* yang final.

## 4. Validasi Hasil terhadap Publikasi IceCube

Hasil analisis A3 perlu dibandingkan dengan penelitian IceCube yang telah dipublikasikan untuk mengevaluasi kesesuaian hasil pemindaian dengan temuan ilmiah sebelumnya.

IceCube Collaboration (2020) melakukan pencarian sumber neutrino titik menggunakan data selama 10 tahun. Analisis tersebut melibatkan katalog yang terdiri atas 110 kandidat sumber dan melaporkan adanya kelebihan sinyal kumulatif dengan signifikansi sekitar 3.3σ dalam analisis katalog tersebut. NGC 1068 termasuk salah satu sumber yang menunjukkan kelebihan sinyal.

Sementara itu, analisis A3 menghasilkan hotspot tertinggi pada koordinat RA = 335° dan Dec = 0°, dengan nilai TS sebesar 12.689. Posisi tersebut tidak berimpit dengan NGC 1068 yang berada pada RA sekitar 40.67° dan Dec sekitar −0.01°.

Titik grid terdekat dengan NGC 1068, yaitu RA = 40° dan Dec = 0°, hanya menghasilkan TS sebesar 0.988. Hasil ini memperlihatkan bahwa pemindaian A3 belum mereproduksi hotspot kuat pada posisi NGC 1068 sebagaimana dilaporkan dalam penelitian IceCube.

Perbedaan tersebut dapat dipengaruhi oleh beberapa aspek metodologi, antara lain:

1. **Resolusi grid pemindaian**

   Pemindaian A3 menggunakan interval 5° pada RA dan Dec. Resolusi tersebut relatif kasar untuk mengidentifikasi posisi sumber secara presisi. Akibatnya, posisi sumber yang sebenarnya dapat berada di antara titik-titik grid yang diuji.

2. **Implementasi fungsi likelihood**

   Hasil pemindaian sangat dipengaruhi oleh formulasi likelihood, model distribusi sinyal, model background, dan optimasi parameter $n_s$. Perbedaan implementasi pada komponen tersebut dapat memengaruhi nilai TS yang diperoleh.

3. **Karakteristik detector response**

   Data respons detektor yang digunakan dalam analisis neutrino dapat disajikan dalam bentuk binning. Proses binning menyederhanakan representasi respons detektor ke dalam interval tertentu sehingga sebagian informasi kontinu dapat terwakili secara terbatas.

   Penyederhanaan tersebut berpotensi memengaruhi ketelitian model dalam merepresentasikan karakteristik detektor. Namun, besarnya perubahan nilai TS akibat binning pada analisis A3 belum dihitung secara kuantitatif sehingga pengaruhnya belum dapat dipastikan.

4. **Perbedaan konfigurasi analisis**

   Perbedaan pemilihan parameter, asumsi model, serta konfigurasi pemindaian dapat menghasilkan distribusi TS yang berbeda dibandingkan analisis kolaborasi IceCube.

Dengan demikian, hasil A3 menunjukkan adanya perbedaan terhadap hasil publikasi IceCube. Perbedaan ini tidak dapat langsung dianggap sebagai kesalahan pada data maupun sebagai bukti bahwa hasil publikasi tidak sesuai. Diperlukan pemeriksaan lebih lanjut terhadap implementasi metode dan karakteristik data untuk mengetahui penyebab perbedaan tersebut.

## 5. Keterbatasan Analisis

Beberapa keterbatasan yang perlu diperhatikan dalam interpretasi hasil analisis A3 adalah sebagai berikut.

### 5.1. Resolusi Spasial Pemindaian

Interval grid sebesar 5° menghasilkan 2.520 titik pemindaian. Resolusi ini memungkinkan analisis seluruh langit dilakukan dengan jumlah komputasi yang lebih terkendali, tetapi kurang optimal untuk menentukan posisi sumber secara presisi.

Penggunaan grid yang lebih rapat dapat membantu mengidentifikasi posisi hotspot secara lebih detail, terutama pada wilayah yang memiliki nilai TS relatif tinggi.

### 5.2. Evaluasi Signifikansi Global

Jumlah pseudo-experiment yang digunakan hanya satu kali (M = 1). Jumlah tersebut belum cukup untuk membentuk distribusi TS maksimum yang representatif.

Oleh karena itu, signifikansi global belum dapat ditentukan secara andal. Diperlukan jumlah pseudo-experiment yang lebih besar agar peluang terjadinya hotspot akibat fluktuasi background dapat dievaluasi dengan lebih baik.

### 5.3. Implementasi Model Likelihood

Nilai TS bergantung pada model sinyal dan background yang digunakan. Perbedaan formulasi likelihood, pemilihan parameter, maupun proses optimasi dapat memengaruhi hasil pemindaian.

Pada analisis ini, nilai likelihood absolut untuk model signal + background dan background saja tidak disimpan sebagai keluaran terpisah. Oleh karena itu, evaluasi yang dapat dilakukan dari hasil yang tersedia adalah menggunakan nilai TS dan transformasi matematisnya, bukan pemeriksaan ulang nilai likelihood absolut.

### 5.4. Pengaruh Binning pada Detector Response

Penggunaan detector response dalam bentuk binning dapat menyebabkan penyederhanaan informasi respons detektor. Informasi yang semula kontinu direpresentasikan melalui interval-interval tertentu sehingga detail perubahan respons di dalam setiap interval dapat berkurang.

Meskipun aspek ini relevan untuk mengevaluasi ketelitian analisis, pengaruh binning terhadap nilai TS pada hasil A3 belum diukur secara kuantitatif. Dengan demikian, pengaruhnya hanya dapat dicatat sebagai salah satu keterbatasan metodologis yang perlu diperhatikan, bukan sebagai penyebab pasti perbedaan hasil.

### 5.5. Perbandingan dengan Posisi Sumber

Posisi NGC 1068 dibandingkan dengan titik grid terdekat pada pemindaian A3. Karena interval grid yang digunakan cukup besar, posisi grid tersebut tidak sepenuhnya sama dengan koordinat sumber sebenarnya.

Dengan demikian, nilai TS pada titik grid terdekat perlu dipahami sebagai pendekatan terhadap respons model di sekitar posisi NGC 1068, bukan sebagai nilai TS yang dihitung tepat pada koordinat sumber.

## 6. Kesimpulan

Berdasarkan analisis *all-sky point source search* terhadap data publik IceCube selama 10 tahun, diperoleh beberapa kesimpulan sebagai berikut.

1. Pemindaian seluruh langit dilakukan pada 2.520 titik dengan interval 5° pada koordinat RA dan Dec. Hasil pemindaian menunjukkan adanya variasi nilai TS pada berbagai posisi langit.

2. Hotspot dengan nilai TS tertinggi berada pada koordinat RA = 335° dan Dec = 0°, dengan TS sebesar 12.689 dan estimasi jumlah event sinyal sebesar 40.907. Nilai ini menunjukkan bahwa model signal + background memberikan kecocokan yang lebih baik dibandingkan model background saja pada posisi tersebut.

3. Berdasarkan perhitungan jarak sudut, hotspot ketiga merupakan kandidat yang paling dekat dengan NGC 1068, yaitu sekitar 25.022°. Sementara itu, hotspot pertama yang memiliki TS tertinggi berjarak sekitar 65.670° dari NGC 1068.

4. Pemeriksaan pada titik grid terdekat dengan NGC 1068, yaitu RA = 40° dan Dec = 0°, menghasilkan TS sebesar 0.988. Hasil tersebut menunjukkan bahwa analisis A3 belum menghasilkan hotspot kuat pada posisi NGC 1068.

5. Nilai TS tertinggi sebesar 12.689 menghasilkan selisih log-likelihood sebesar 6.3445 dan rasio likelihood sekitar 569.35. Hasil tersebut merupakan transformasi matematis dari nilai TS, bukan penghitungan ulang likelihood secara independen. Rasio likelihood yang besar juga tidak dapat langsung diartikan sebagai probabilitas keberadaan sumber neutrino.

6. Evaluasi signifikansi global belum dapat dilakukan secara andal karena jumlah pseudo-experiment yang digunakan masih satu kali (M = 1). Oleh karena itu, nilai TS maksimum belum dapat digunakan sebagai dasar untuk menyatakan signifikansi *post-trial*.

7. Hasil analisis A3 belum mereproduksi posisi hotspot NGC 1068 sebagaimana dilaporkan dalam publikasi IceCube. Perbedaan tersebut dapat berkaitan dengan resolusi grid, implementasi likelihood, karakteristik detector response, dan konfigurasi analisis. Namun, penyebab pastinya belum dapat ditentukan dari hasil yang tersedia.

Secara keseluruhan, analisis A3 telah memberikan gambaran mengenai distribusi spasial nilai TS, identifikasi kandidat hotspot, serta perbandingan hasil pemindaian dengan salah satu sumber neutrino yang telah diketahui. Hasil ini juga menunjukkan pentingnya evaluasi model background, resolusi spasial, dan signifikansi global dalam pencarian sumber neutrino astrofisika. Interpretasi hasil perlu tetap mempertimbangkan keterbatasan metode agar kesimpulan yang diperoleh tidak melampaui informasi yang tersedia dari data.

## 7. Daftar Pustaka

1. IceCube Collaboration. (2020). *Time-Integrated Neutrino Source Searches with 10 Years of IceCube Data*. Physical Review Letters, 124, 051103. https://doi.org/10.1103/PhysRevLett.124.051103

2. IceCube Collaboration. (2022). *Evidence for neutrino emission from the nearby active galaxy NGC 1068*. Science, 378(6619), 538–543. https://doi.org/10.1126/science.abg3395

3. Bellenghi, C., Karl, M., & Wolf, M. (2023). *Extending SkyLLH software for neutrino point source analyses with 10 years of IceCube public data*. arXiv:2308.12733. https://arxiv.org/abs/2308.12733

4. IceCube Collaboration. (2021). *10-year Point Source Data Release*. IceCube Public Data. https://icecube.wisc.edu/data-releases/2021/01/all-sky-point-source-icecube-data-years-2008-2018/
