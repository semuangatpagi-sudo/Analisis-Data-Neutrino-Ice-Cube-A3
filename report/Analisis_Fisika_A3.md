# ANALISIS FISIKA A3
## All-Sky Point Source Search pada Data Neutrino IceCube 10 Tahun

### 1. Pendahuluan

Analisis fisika pada proyek A3 bertujuan untuk menginterpretasikan hasil pencarian sumber neutrino titik (*point-source search*) menggunakan data publik IceCube selama 10 tahun pengamatan. Analisis dilakukan melalui pemindaian seluruh koordinat langit (*all-sky scan*) untuk mengidentifikasi lokasi yang menunjukkan nilai *Test Statistic* (TS) relatif tinggi.

Pencarian sumber titik dilakukan dengan membandingkan kecocokan data terhadap dua hipotesis, yaitu hipotesis latar belakang saja dan hipotesis yang mencakup komponen sinyal serta latar belakang. Hasil pemindaian kemudian digunakan untuk mengidentifikasi lima hotspot dengan nilai TS tertinggi.

Selain mengidentifikasi hotspot, analisis ini juga membandingkan posisi kandidat dengan koordinat galaksi NGC 1068. Galaksi tersebut dipilih karena merupakan salah satu kandidat sumber neutrino astrofisika yang dibahas dalam publikasi IceCube. Selanjutnya, hasil kelompok dibandingkan secara kualitatif dengan penelitian sebelumnya untuk mengevaluasi kesesuaian dan keterbatasan analisis.

### 2. Metode Analisis

#### 2.1 Pemindaian Seluruh Langit

Pemindaian seluruh langit dilakukan menggunakan koordinat ekuatorial, yaitu *Right Ascension* (RA) dan *Declination* (Dec). Berdasarkan hasil analisis, grid pencarian menggunakan interval sebesar 5° dengan rentang:

- RA: 0° sampai 355°.
- Dec: −85° sampai +85°.

Dengan konfigurasi tersebut, diperoleh 72 titik pada arah RA dan 35 titik pada arah Dec, sehingga total terdapat 2.520 titik pemindaian.

Pada setiap titik koordinat, dilakukan perhitungan TS untuk mengevaluasi kecocokan model yang memasukkan komponen sinyal terhadap model latar belakang. Nilai TS yang lebih besar menunjukkan peningkatan kecocokan model dengan komponen sinyal dibandingkan model latar belakang saja.

Secara umum, TS didefinisikan sebagai:

$$
TS = 2\ln\left(\frac{\mathcal{L}_{s+b}}{\mathcal{L}_{b}}\right)
$$

dengan:

- $\mathcal{L}_{s+b}$ adalah likelihood untuk model sinyal dan latar belakang.
- $\mathcal{L}_{b}$ adalah likelihood untuk model latar belakang saja.

Hasil perhitungan pada seluruh titik disimpan dalam tabel `all_sky_scan.csv`, kemudian digunakan untuk membuat peta distribusi TS seluruh langit.

#### 2.2 Identifikasi Hotspot

Hotspot ditentukan berdasarkan urutan nilai TS dari yang tertinggi hingga terendah. Lima titik dengan nilai TS tertinggi dipilih untuk dianalisis lebih lanjut.

Parameter yang digunakan meliputi:

- RA dan Dec sebagai posisi hotspot.
- TS sebagai ukuran perbandingan kecocokan model.
- $n_s$ sebagai estimasi jumlah sinyal terbaik (*best-fit signal events*).

Nilai $n_s$ merupakan parameter hasil pencocokan model dan tidak secara langsung menunjukkan jumlah neutrino astrofisika yang telah terkonfirmasi.

#### 2.3 Perhitungan Jarak Sudut terhadap NGC 1068

Koordinat NGC 1068 yang digunakan sebagai acuan adalah:

$$
RA = 40.6696^\circ
$$

$$
Dec = -0.0133^\circ
$$

Perbandingan posisi hotspot dilakukan menggunakan jarak sudut (*angular separation*) pada bola langit. Perhitungan ini mempertimbangkan kelengkungan permukaan bola langit sehingga lebih tepat dibandingkan selisih RA dan Dec secara langsung.

Persamaan jarak sudut yang digunakan adalah:

$$
\cos\theta =
\sin\delta_1\sin\delta_2+
\cos\delta_1\cos\delta_2
\cos(\alpha_1-\alpha_2)
$$

dengan:

- $\theta$ adalah jarak sudut antara dua posisi.
- $\alpha_1$ dan $\alpha_2$ adalah koordinat RA.
- $\delta_1$ dan $\delta_2$ adalah koordinat Dec.

Hasil perhitungan dinyatakan dalam derajat.

### 3. Hasil dan Analisis

#### 3.1 Hasil Identifikasi Lima Hotspot Tertinggi

Berdasarkan hasil *all-sky scan*, diperoleh lima hotspot dengan nilai TS tertinggi sebagai berikut.

| Peringkat | RA (°) | Dec (°) | TS | $n_s$ |
|---|---:|---:|---:|---:|
| 1 | 335 | 0 | 12,689 | 40,907 |
| 2 | 75 | −75 | 12,364 | 19,612 |
| 3 | 40 | +25 | 10,840 | 36,686 |
| 4 | 130 | −75 | 9,073 | 15,704 |
| 5 | 345 | −75 | 8,322 | 16,296 |

Hotspot dengan nilai TS tertinggi ditemukan pada RA = 335° dan Dec = 0°, dengan TS sebesar 12,689. Posisi tersebut merupakan titik dengan kecocokan model sinyal dan latar belakang paling tinggi di antara seluruh titik grid yang diuji.

Hotspot kedua berada pada RA = 75° dan Dec = −75°, dengan TS sebesar 12,364. Nilai tersebut relatif berdekatan dengan TS hotspot pertama. Sementara itu, hotspot ketiga berada pada RA = 40° dan Dec = +25°, dengan TS sebesar 10,840.

Ketiga hotspot lainnya menunjukkan bahwa posisi dengan nilai TS relatif tinggi juga ditemukan pada wilayah deklinasi negatif, khususnya pada Dec = −75°.

Hasil tersebut memperlihatkan bahwa hotspot dengan TS tinggi muncul pada beberapa posisi langit yang berbeda. Namun, kemunculan hotspot tidak secara langsung membuktikan adanya sumber neutrino astrofisika. Fluktuasi statistik latar belakang juga dapat menghasilkan nilai TS yang relatif tinggi pada salah satu titik pemindaian.

#### 3.2 Distribusi Hotspot pada Peta TS Seluruh Langit

Peta TS seluruh langit dibuat menggunakan proyeksi Mollweide untuk menampilkan distribusi nilai TS terhadap koordinat RA dan Dec. Setiap titik pada peta merepresentasikan hasil pemindaian pada satu posisi koordinat, sedangkan gradasi warna menunjukkan besar nilai TS.

Visualisasi ini digunakan untuk melihat distribusi nilai TS secara keseluruhan dan mengetahui lokasi hotspot dengan nilai tertinggi.

Berdasarkan tabel lima hotspot, posisi dengan nilai TS tertinggi tersebar pada beberapa wilayah deklinasi. Hotspot pertama berada di sekitar ekuator langit, sedangkan hotspot kedua, keempat, dan kelima berada pada deklinasi negatif yang cukup besar. Hotspot ketiga berada pada deklinasi positif.

Dengan demikian, hasil pemindaian menunjukkan adanya kandidat hotspot pada belahan langit utara dan selatan. Meskipun demikian, distribusi lima hotspot teratas saja belum cukup untuk menyimpulkan bahwa nilai TS terkonsentrasi pada salah satu belahan langit. Interpretasi distribusi secara menyeluruh tetap harus mempertimbangkan seluruh titik pemindaian dan karakteristik respons detektor.

**Gambar 1.** Peta distribusi TS seluruh langit hasil pemindaian A3.

![Peta TS seluruh langit A3](../results/figures/peta_ts_top5_ngc1068.png)

#### 3.3 Perbandingan Hotspot dengan Posisi NGC 1068

NGC 1068 merupakan salah satu kandidat sumber neutrino astrofisika yang telah dilaporkan dalam penelitian IceCube. Oleh karena itu, posisi galaksi ini digunakan sebagai acuan untuk membandingkan hasil pemindaian kelompok A3.

Hasil perhitungan jarak sudut lima hotspot terhadap NGC 1068 ditunjukkan pada tabel berikut.

| Peringkat | RA (°) | Dec (°) | TS | Jarak dari NGC 1068 (°) |
|---|---:|---:|---:|---:|
| 1 | 335 | 0 | 12,689 | 65,670 |
| 2 | 75 | −75 | 12,364 | 77,646 |
| 3 | 40 | +25 | 10,840 | 25,022 |
| 4 | 130 | −75 | 9,073 | 89,814 |
| 5 | 345 | −75 | 8,322 | 81,594 |

Hasil perhitungan menunjukkan bahwa hotspot dengan TS tertinggi tidak merupakan hotspot yang paling dekat dengan NGC 1068. Hotspot peringkat pertama memiliki jarak sudut sebesar 65,670° dari galaksi tersebut.

Sementara itu, hotspot peringkat ketiga merupakan posisi yang paling dekat dengan NGC 1068, dengan jarak sudut sekitar 25,022°. Meskipun demikian, jarak tersebut masih cukup besar sehingga kedua posisi belum dapat dianggap berimpit secara spasial.

Pemeriksaan juga dilakukan pada titik grid yang paling dekat dengan koordinat NGC 1068, yaitu RA = 40° dan Dec = 0°. Berdasarkan hasil pemindaian, titik tersebut memiliki nilai TS sebesar 0,988, estimasi jumlah sinyal $n_s = 11,158$, dan nilai pendekatan probabilitas lokal sebesar 0,160.

Nilai TS pada titik tersebut lebih rendah dibandingkan lima hotspot tertinggi. Hasil ini menunjukkan bahwa posisi grid terdekat dengan NGC 1068 tidak menghasilkan nilai TS yang dominan dalam pemindaian kelompok A3.

Temuan ini tidak dapat digunakan untuk menyimpulkan bahwa NGC 1068 bukan merupakan sumber neutrino. Hasil tersebut hanya menunjukkan bahwa pemindaian kelompok A3 belum menemukan hotspot dengan nilai TS tinggi yang berdekatan secara spasial dengan posisi NGC 1068.

#### 3.4 Interpretasi Perbedaan Langit Utara dan Selatan

Distribusi hasil pengamatan IceCube pada belahan langit utara dan selatan memiliki karakteristik yang berbeda. Perbedaan tersebut berkaitan dengan posisi detektor IceCube di Kutub Selatan serta latar belakang partikel atmosfer yang terdeteksi.

Pada belahan langit utara, neutrino yang datang menuju detektor dapat melewati Bumi terlebih dahulu. Bumi berperan sebagai penyaring alami bagi sebagian besar muon atmosfer yang berasal dari arah atas detektor. Hal ini membantu mengurangi kontaminasi muon atmosfer dalam pencarian neutrino dari arah utara.

Namun, pada energi yang sangat tinggi, neutrino juga dapat berinteraksi dengan materi Bumi sehingga sebagian neutrino mengalami absorpsi sebelum mencapai detektor. Oleh karena itu, pengaruh Bumi terhadap pengamatan neutrino bergantung pada energi dan arah datang partikel.

Sebaliknya, pada belahan langit selatan, arah pengamatan lebih dipengaruhi oleh muon atmosfer yang dihasilkan dari interaksi sinar kosmik dengan atmosfer. Muon atmosfer tersebut dapat mencapai detektor dan menjadi latar belakang yang perlu dibedakan dari sinyal neutrino astrofisika.

Dalam hasil kelompok A3, tiga dari lima hotspot tertinggi berada pada deklinasi negatif, sedangkan dua lainnya berada pada deklinasi nol dan positif. Keberadaan hotspot pada kedua wilayah tersebut tidak secara langsung menunjukkan perbedaan intensitas neutrino astrofisika antara belahan langit utara dan selatan.

Nilai TS pada masing-masing wilayah juga dipengaruhi oleh distribusi latar belakang, sensitivitas detektor, seleksi event, serta respons instrumen terhadap arah datang partikel.

#### 3.5 Signifikansi Lokal dan Signifikansi Post-Trial

Nilai TS tertinggi dari pemindaian seluruh langit tidak dapat langsung dianggap sebagai bukti penemuan sumber neutrino. Hal ini disebabkan oleh banyaknya posisi yang diuji dalam proses *all-sky scan*.

Signifikansi lokal menggambarkan probabilitas memperoleh nilai TS setidaknya sebesar nilai pengamatan pada satu posisi tertentu dengan asumsi hipotesis latar belakang.

Sementara itu, signifikansi post-trial memperhitungkan kemungkinan munculnya hotspot dengan nilai TS tinggi akibat pengujian pada banyak posisi langit. Semakin banyak posisi yang diuji, semakin besar kemungkinan ditemukan setidaknya satu hotspot akibat fluktuasi statistik.

Pada analisis kelompok A3, terdapat 2.520 titik pemindaian. Oleh karena itu, nilai TS maksimum sebesar 12,689 perlu dievaluasi dengan memperhitungkan keseluruhan proses pemindaian.

Perhitungan signifikansi post-trial dilakukan melalui metode *pseudo-experiment*. Dalam metode ini, data diacak dengan mempertahankan karakteristik tertentu, kemudian seluruh proses pemindaian diulangi untuk memperoleh nilai TS maksimum dari setiap realisasi.

Namun, implementasi awal kelompok A3 baru menggunakan satu pseudo-experiment ($M = 1$). Jumlah tersebut belum memadai untuk menghasilkan estimasi probabilitas post-trial yang stabil dan dapat diandalkan.

Dengan demikian, signifikansi global dari hotspot tertinggi belum dapat ditentukan secara meyakinkan berdasarkan hasil simulasi awal. Nilai TS maksimum yang diperoleh juga tidak boleh langsung dikonversi menjadi signifikansi dalam satuan sigma tanpa mempertimbangkan distribusi statistik dan koreksi trial.

### 4. Validasi terhadap Publikasi IceCube

Hasil analisis kelompok A3 dibandingkan dengan publikasi *Time-Integrated Neutrino Source Searches with 10 Years of IceCube Data* oleh IceCube Collaboration (2020).

Publikasi tersebut melaporkan adanya kelebihan kumulatif sebesar 3,3σ dari katalog 110 sumber potensial. Beberapa sumber yang berkontribusi terhadap hasil tersebut antara lain NGC 1068, TXS 0506+056, PKS 1424+240, dan GB6 J1542+6129.

Dalam pemindaian langit utara pada publikasi tersebut, hotspot paling signifikan dilaporkan berdekatan dengan NGC 1068. Hasil tersebut menjadi salah satu acuan untuk mengevaluasi analisis kelompok A3.

Hasil kelompok A3 menunjukkan bahwa hotspot tertinggi berada pada RA = 335° dan Dec = 0°, dengan TS sebesar 12,689. Sementara itu, titik grid terdekat dengan NGC 1068 memiliki TS sebesar 0,988.

Dengan demikian, hasil sementara kelompok A3 belum menunjukkan kesesuaian posisi hotspot dengan hasil publikasi IceCube.

Perbedaan tersebut dapat berkaitan dengan beberapa penyederhanaan dalam analisis kelompok, antara lain penggunaan grid dengan interval 5°, metode likelihood yang digunakan, pemodelan latar belakang, dan penggunaan respons instrumen yang telah mengalami binning.

Analisis ulang menggunakan SkyLLH pada data publik 10 tahun juga menunjukkan bahwa keterbatasan binning respons detektor dapat memengaruhi sensitivitas hasil analisis. Respons detektor yang disediakan dalam bentuk binning tidak mempertahankan seluruh variasi informasi secara kontinu terhadap deklinasi.

Oleh karena itu, hasil kelompok A3 belum dapat dinyatakan berhasil mereproduksi hasil publikasi IceCube. Perbandingan ini lebih tepat diperlakukan sebagai validasi awal yang menunjukkan adanya perbedaan hasil dan perlunya evaluasi lebih lanjut terhadap implementasi metode analisis.

### 5. Keterbatasan Analisis

Beberapa keterbatasan yang perlu diperhatikan dalam interpretasi hasil kelompok A3 adalah sebagai berikut.

1. **Resolusi grid pencarian.** Penggunaan interval grid sebesar 5° menghasilkan 2.520 titik pemindaian. Resolusi ini relatif kasar untuk menentukan posisi hotspot secara presisi, terutama ketika membandingkan posisi kandidat dengan sumber astrofisika tertentu.

2. **Penggunaan model likelihood.** Hasil TS sangat bergantung pada implementasi fungsi likelihood, distribusi latar belakang, serta penggunaan informasi posisi dan galat sudut setiap event. Perbedaan implementasi dapat menghasilkan perbedaan nilai TS.

3. **Respons detektor terbinning.** Penggunaan respons instrumen dalam bentuk binning dapat membatasi ketelitian representasi perubahan respons detektor terhadap deklinasi dan energi. Besarnya pengaruh terhadap hasil A3 belum dikuantifikasi secara khusus.

4. **Jumlah pseudo-experiment.** Simulasi awal hanya menggunakan satu pseudo-experiment. Jumlah tersebut belum cukup untuk memperoleh estimasi signifikansi post-trial yang dapat diandalkan.

5. **Perbandingan dengan sumber tertentu.** Perbandingan lima hotspot dengan NGC 1068 hanya mempertimbangkan jarak sudut terhadap lima posisi dengan TS tertinggi. Hasil tersebut belum menggantikan analisis pencarian sumber pada posisi tetap dengan prosedur dan model yang sesuai.

Keterbatasan tersebut menyebabkan hasil analisis perlu ditafsirkan secara hati-hati. Nilai TS yang tinggi menunjukkan peningkatan kecocokan model, tetapi belum cukup untuk memastikan keberadaan sumber neutrino astrofisika.

### 6. Kesimpulan

Berdasarkan hasil *all-sky scan* pada 2.520 titik koordinat, diperoleh hotspot dengan nilai TS tertinggi sebesar 12,689 pada RA = 335° dan Dec = 0°. Lima hotspot tertinggi tersebar pada beberapa wilayah deklinasi, menunjukkan bahwa posisi dengan nilai TS relatif tinggi ditemukan pada belahan langit utara maupun selatan.

Perbandingan terhadap NGC 1068 menunjukkan bahwa hotspot dengan TS tertinggi tidak berimpit dengan posisi galaksi tersebut. Hotspot yang paling dekat berada pada peringkat ketiga, dengan jarak sudut sekitar 25,022°. Sementara itu, titik grid terdekat dengan NGC 1068 menghasilkan TS sebesar 0,988.

Hasil ini menunjukkan bahwa pemindaian kelompok A3 belum menemukan hotspot dominan yang berdekatan dengan NGC 1068. Namun, temuan tersebut tidak dapat digunakan untuk meniadakan kemungkinan NGC 1068 sebagai sumber neutrino.

Interpretasi distribusi hotspot juga perlu mempertimbangkan perbedaan karakteristik pengamatan pada belahan langit utara dan selatan, terutama pengaruh muon atmosfer, penyaringan oleh Bumi, dan sensitivitas detektor.

Perbandingan dengan publikasi IceCube memperlihatkan bahwa hasil sementara kelompok A3 belum mereproduksi posisi hotspot utara yang dilaporkan dalam penelitian sebelumnya. Selain itu, simulasi pseudo-experiment yang masih terbatas belum memungkinkan penentuan signifikansi post-trial secara meyakinkan.

Secara keseluruhan, analisis ini berhasil menghasilkan peta TS seluruh langit dan mengidentifikasi lima kandidat hotspot tertinggi. Namun, hasil tersebut masih memiliki keterbatasan dalam resolusi grid, implementasi likelihood, respons detektor, dan estimasi signifikansi global. Oleh karena itu, hasil kelompok perlu dipandang sebagai analisis awal terhadap data publik IceCube, bukan sebagai konfirmasi penemuan sumber neutrino baru.

### 7. Referensi

1. IceCube Collaboration. (2020). *Time-Integrated Neutrino Source Searches with 10 Years of IceCube Data*. Physical Review Letters, 124, 051103. https://doi.org/10.1103/PhysRevLett.124.051103

2. IceCube Collaboration. (2022). *Evidence for neutrino emission from the nearby active galaxy NGC 1068*. Science, 378(6619), 538–543. https://doi.org/10.1126/science.abg3395

3. Bellenghi, C., Karl, M., & Wolf, M. (2023). *Extending SkyLLH software for neutrino point source analyses with 10 years of IceCube public data*. arXiv:2308.12733. https://arxiv.org/abs/2308.12733

4. IceCube Public Data. *10-year Point Source Data Release*. https://icecube.wisc.edu/data-releases/2021/01/all-sky-point-source-icecube-data-years-2008-2018/
