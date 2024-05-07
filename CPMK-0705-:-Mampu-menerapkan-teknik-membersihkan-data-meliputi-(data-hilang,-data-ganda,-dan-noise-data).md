# 3.1 Cleaning Data 
Membersihkan data membuat data lebih mudah disimpan, dicari, dan digunakan kembali. Misalnya menyimpan data dalam model yang tepat jauh lebih mudah setelah dibersihkan terlebih dahulu. Bayangkan jika memiliki data dengan kolom yang harus disimpan dalam format tertentu, misalnya tanggal, angka, atau alamat email. Dengan menstandardisasi data dan membersihkan atau menghapus catatan yang tidak sesuai, Anda dapat memastikan konsistensi data sehingga akan mempermudah pekerjaan dalam analisis data lebih lanjut

Ada beberapa jenis anomali data yang mungkin perlu dibersihkan saat melakukan proses pembersihan data. Beberapa di antaranya missing value, outlier, duplikat data dll

**Missing Values (Nilai yang Hilang)**

![image](https://images.squarespace-cdn.com/content/v1/5e714fa1f7d532536a90c6e0/ec3a30a5-f850-497e-9cb0-774f29cb5553/missing+values.png?format=1500w)

Data yang tidak lengkap atau tidak ada (NULL) perlu diidentifikasi dan diatasi. Hal ini dapat dilakukan dengan menghapus baris atau kolom yang memiliki nilai yang hilang, atau dengan mengisi nilai yang hilang dengan metode seperti rata-rata, median, atau interpolasi. 

1. **Missing Completely at Random (MCAR)**:
   - Missing value yang tidak memiliki hubungan dengan nilai yang hilang atau dengan nilai yang ada dalam data.
   - Kemunculannya tidak berkaitan dengan variabel-variabel lain dalam dataset.
   - Contoh: Suatu survei di mana responden tidak mengisi beberapa pertanyaan secara acak.

2. **Missing at Random (MAR)**:
   - Missing value yang memiliki hubungan dengan variabel-variabel yang ada dalam dataset, tetapi tidak memiliki hubungan dengan nilai yang hilang itu sendiri.
   - Kemunculannya mungkin bergantung pada variabel lain dalam dataset.
   - Contoh: Data pendapatan yang tidak dilaporkan oleh responden dengan pendapatan tinggi.

3. **Missing Not at Random (MNAR)**:
   - Missing value yang memiliki hubungan dengan nilai yang hilang itu sendiri.
   - Kemunculannya bergantung pada nilai yang hilang atau tidak diukur dalam dataset.
   - Contoh: Data kesehatan yang tidak dilaporkan oleh responden yang memiliki kondisi kesehatan yang buruk.

Memahami jenis-jenis missing value ini penting dalam analisis data, karena dapat mempengaruhi metode yang digunakan untuk menangani nilai yang hilang. Misalnya, jika data diperkirakan MCAR, maka teknik pengisian nilai yang hilang seperti imputasi dengan mean atau median bisa lebih cocok. Namun, jika data diperkirakan MAR atau MNAR, metode imputasi yang lebih kompleks atau model yang memperhitungkan mekanisme missing value mungkin diperlukan.

## 3.1.2 Mengecek Missing Value
Mengecek missing value adalah proses untuk memeriksa apakah ada nilai yang hilang atau tidak lengkap dalam suatu dataset. Nilai yang hilang ini dapat muncul dalam bentuk NULL, NaN (Not a Number), None, atau tanda lain yang menandakan bahwa data tidak tersedia atau tidak ada.

Tujuan dari mengecek missing value adalah sebagai berikut:

1. **Identifikasi Data yang Tidak Lengkap**: Mengecek missing value membantu Anda mengidentifikasi kolom atau baris dalam dataset Anda yang memiliki nilai yang hilang. Ini penting karena nilai yang hilang dapat mempengaruhi hasil analisis atau model yang Anda bangun.

2. **Evaluasi Kualitas Data**: Dengan mengecek missing value, Anda dapat mengevaluasi kualitas data Anda. Data yang memiliki banyak nilai yang hilang mungkin perlu diperbaiki atau dihapus, tergantung pada kebutuhan analisis Anda.

3. **Persiapan Data untuk Analisis**: Sebelum melakukan analisis data, penting untuk membersihkan dan menyiapkan data dengan benar. Mengecek missing value adalah langkah awal dalam proses pembersihan data untuk memastikan data Anda siap digunakan.

4. **Pengambilan Keputusan yang Akurat**: Data yang lengkap dan berkualitas merupakan dasar untuk pengambilan keputusan yang akurat. Dengan mengecek missing value, Anda dapat memastikan bahwa data yang Anda gunakan untuk mengambil keputusan adalah lengkap dan dapat dipercaya.

Dengan demikian, mengecek missing value merupakan langkah penting dalam analisis data yang memungkinkan Anda untuk memastikan kualitas dan keberlanjutan hasil analisis Anda.
```python
import pandas as pd
import numpy as np

# Membuat DataFrame dengan missing value
data = {
    'A': [1, 2, 9, 4],
    'B': [5, np.nan, np.nan, 8],
    'C': [np.nan, 10, 11, 12]
}
df = pd.DataFrame(data)
df
```
```output
         A	 B	 C
0	1.0	5.0	NaN
1	2.0	NaN	10.0
2	9.0	NaN	11.0
3	4.0	8.0	12.0
````
Cek Tipe data dengan `.dtypes`
```python
df.dtypes
````
atau dengan menggunakan `.info()`
```python 
df.info()
```
Cek missing value dengan `.isnull()`
```python 
#cek jumlah missing value
missing_value = df.isnull().sum()
missing_value

#memunculkan persentase missing value data 
persentase_missing_value = df.isnull().mean()*100
persentase_missing_value
```
Memunculkan baris dengan missing value
```python
# Memunculkan baris-baris dengan missing value
missing_rows = df[df.isnull().any(axis=1)]
missing_rows
```
Memunculkan kolom dengan missing value 
```python
# Memunculkan kolom-kolom dengan missing value
missing_columns = df.columns[df.isnull().any()]
missing_columns
```

## 3.1.3 Handling Missing Value
Handling missing values adalah proses mengatasi nilai-nilai yang hilang dalam dataset. Nilai yang hilang dapat muncul karena berbagai alasan, seperti ketidakhadiran data, kesalahan pengumpulan data, atau kegagalan sistem. Penanganan yang tepat terhadap missing values penting untuk menjaga integritas dan keandalan analisis data. Berikut adalah konsep dan implementasi handling missing values dalam bahasa Python:

1. **Identifikasi Missing Values**: Pertama, identifikasi nilai yang hilang dalam dataset. Biasanya, missing values direpresentasikan sebagai NaN (Not a Number) atau None dalam Python.

2. **Pemahaman Tipe Missing Values**: Ada dua jenis missing values yang umum: missing values yang muncul secara acak (Missing Completely at Random/MCAR) atau missing values yang terkait dengan fitur atau variabel lain (Missing Not at Random/MNAR). Memahami tipe missing values dapat membantu dalam memilih metode yang tepat untuk menanganinya.

3. **Strategi Penanganan Missing Values**: Terdapat beberapa strategi yang umum digunakan untuk menangani missing values:
   - a. Menghapus baris/kolom yang mengandung missing values: Metode ini digunakan jika missing values hanya berjumlah kecil atau tidak signifikan dalam dataset.
   - b. Mengisi missing values dengan nilai khusus: Metode ini melibatkan pengisian missing values dengan nilai yang relevan, seperti nilai rata-rata, median, modus, atau nilai yang dihasilkan oleh model prediktif.
   - c. Menggunakan teknik imputasi yang lebih canggih: Metode ini melibatkan penggunaan algoritma atau model machine learning untuk mengisi missing values dengan pendekatan yang lebih canggih.

4. **Implementasi**: Library pandas dalam bahasa Python menyediakan berbagai metode dan fungsi yang memudahkan penanganan missing values. Berikut adalah beberapa contoh implementasi:
   - Mengidentifikasi Missing Values: Gunakan metode .isnull() atau .isna() untuk mengidentifikasi missing values dalam data frame.
   - Menghapus Baris/Kolom dengan Missing Values: Gunakan metode .dropna() untuk menghapus baris atau kolom yang mengandung missing values.
   - Mengisi Missing Values dengan Nilai Khusus: Gunakan metode .fillna() untuk mengisi missing values dengan nilai yang ditentukan.

Penanganan missing values adalah langkah yang penting untuk memastikan data yang diperoleh adalah akurat dan relevan dalam analisis.

### Handling Missing Value dengan menghapus data
![image](https://miro.medium.com/v2/resize:fit:640/format:webp/1*O_f-msrDfLc7P_wb6fIekA.png)
#### Listwise Deletion (Penghapusan Keseluruhan Baris)

Listwise deletion, juga dikenal sebagai complete-case analysis, adalah metode untuk menangani missing values dengan menghapus baris data yang memiliki nilai yang hilang dalam salah satu kolom. Ini berarti jika ada setidaknya satu nilai yang hilang dalam baris data, baris tersebut akan dihapus dari analisis.

Keuntungan dari listwise deletion adalah sederhana dan tidak memerlukan banyak pemrosesan data tambahan. Namun, kelemahannya adalah dapat menyebabkan kehilangan jumlah data yang signifikan, terutama jika ada banyak missing values dalam dataset. Selain itu, penghapusan baris secara acak dapat mengubah distribusi data, yang dapat mempengaruhi validitas hasil analisis.

```python
import pandas as pd
import numpy as np

# Membuat DataFrame dengan missing values
data = {'A': [1, 2, np.nan, 4],
        'B': [5, np.nan, np.nan, 8],
        'C': [4, 5, np.nan, np.nan]}

df = pd.DataFrame(data)

# Menghapus baris dengan setidaknya satu nilai yang hilang
cleaned_df = df.dropna()

print("DataFrame setelah listwise deletion:")
cleaned_df
```

#### Column-wise Deletion atau Pairwise Deletion

Ini berarti kolom yang mengandung setidaknya satu nilai yang hilang akan dihapus dari dataset. Ini merupakan kebalikan dari "Listwise Deletion", di mana baris yang mengandung setidaknya satu nilai yang hilang dihapus.

```python
import pandas as pd
import numpy as np

# Membuat DataFrame dengan missing values
data = {'A': [1, 2, np.nan, 4],
        'B': [5, np.nan, np.nan, 8],
        'C': [np.nan, np.nan, np.nan, np.nan]}

df = pd.DataFrame(data)

# Menghapus kolom yang mengandung setidaknya satu nilai yang hilang
cleaned_df = df.dropna(axis=1)

print("DataFrame setelah column-wise deletion:")
cleaned_df
```
### Handling Missing Value dengan inputasi mean, median dan modus

```python 
import pandas as pd
import numpy as np

# Membuat DataFrame dengan nilai NaN
data = {'A': [1, 2, np.nan, 4, 5],
        'B': [np.nan, 2, 3, np.nan, 5],
        'C': [1, np.nan, 3, 4, np.nan]}
df = pd.DataFrame(data)

print("DataFrame awal:")
print(df)
```

```python
# Inputasi nilai yang hilang menggunakan mean
df_mean = df.fillna(df.mean())

print("\nDataFrame setelah inputasi dengan mean:")
print(df_mean)
```

```python
# Inputasi nilai yang hilang menggunakan median
df_median = df.fillna(df.median())

print("\nDataFrame setelah inputasi dengan median:")
print(df_median)
```

```python
# Inputasi nilai yang hilang menggunakan modus
df_mode = df.apply(lambda x: x.fillna(x.mode()[0]))

print("\nDataFrame setelah inputasi dengan modus:")
print(df_mode)
```


### Handling missing value dengan menggunakan metode bfill dan ffill

**ffill (forward fill)**:
   - Metode ini mengisi nilai yang hilang dengan nilai yang terakhir kali ditemukan sebelumnya. 
   - Jika terdapat nilai yang hilang pada suatu baris, nilai tersebut akan diisi dengan nilai dari baris sebelumnya yang memiliki nilai terakhir (tidak kosong).
   - Ini berguna saat kita ingin menjaga tren atau pola dari data yang ada, dengan mengisi nilai yang hilang dengan nilai terdekat sebelumnya.

**bfill (backward fill)**:
   - Metode ini mengisi nilai yang hilang dengan nilai yang pertama kali ditemukan setelahnya.
   - Jika terdapat nilai yang hilang pada suatu baris, nilai tersebut akan diisi dengan nilai dari baris setelahnya yang memiliki nilai pertama (tidak kosong).
   - Biasanya digunakan saat kita ingin memproyeksikan nilai-nilai ke belakang dari data yang ada, seperti dalam peramalan, di mana kita mengisi nilai yang hilang dengan nilai yang pertama kali muncul setelahnya.


```python
import pandas as pd
import numpy as np

# Membuat DataFrame dengan nilai NaN
data = {'A': [1, np.nan, 3, np.nan, 5],
        'B': [np.nan, 2, np.nan, 4, 5],
        'C': [1, np.nan, 3, np.nan, np.nan]}
df = pd.DataFrame(data)

print("DataFrame awal:")
print(df)

# Forward fill
df_ffill = df.fillna(method='ffill')

print("\nDataFrame setelah forward fill:")
print(df_ffill)

# Backward fill
df_bfill = df.fillna(method='bfill')

print("\nDataFrame setelah backward fill:")
print(df_bfill)
```
Dalam konteks pengisian nilai yang hilang, pemilihan antara `ffill` dan `bfill` tergantung pada kebutuhan analisis data dan konteks dari data yang sedang dihadapi.

# 3.3 OUTLIER 
Outlier adalah sehimpunan nilai yang  bersifat sangat berbeda dalam sebuah kumpulan data.
Berikut pendekatan dalam analisis outlier:
* Pendekatan Grafis

**Boxplot**
 
![WhatsApp Image 2024-05-01 at 20 11 03_f936dd12](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/6abe320a-113f-4fd9-a663-5a7aebc1a29f)

**Scatter Plot**

![image](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/eaeb1dc7-ceb0-454e-ba95-aa583c866b0c)

**QQ-Plot**

![image](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/17b7a7b2-3419-49e8-b792-d2f2aec97747)

**Histogram**

![image](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/8ca7c848-e613-46ee-bcd7-e159c7bb1903)


* Model Based (Statistical Approach)
Memanfaatkan uji statistik untuk mendeteksi Outlier harus memperhatikan distribusi data (ex. distribusi normal, distribusi poison, distribusi gamma,dsb), parameter distribusi (ex: mean, median, varian), jumlah outlier yang dapat diterima (selang kepercayaan).

* Distance Based
Data direpresentasikan ke dalam bentuk vektor. Contoh: 

1.  Density Based
![image](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/dd22b745-f780-4bba-947b-d2475687c1d8)

Berdasakan pendekatan density based, outlier adalah titik yg berada pada daerah dengan kepadatan rendah.

![image](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/75e64b14-367a-4b9f-9157-92ae307a3014)

N(x,k) adalah himpunan yg berisi k tetangga terdekat x, y adalah tetangga terdekat dari x dan |N(x,k)| adalah banyaknya anggota himpunan N(x,k).

2. Nearest Neighbor Based 

3. Cluster Based 

![image](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/bb22af7b-d65d-42d5-953e-861463081264)
 

## 3.3.1 Metode Deteksi Outlier 
### IQR (Inter-quartile range)
Metode ini digunakan untuk mengukur sebaran data antar kuantil pertama (Q1) dan kuartil ketiga(Q3) dalam kumpulan data. Jika suatu titik data berada di luar batas atas (Q3 + 1,5 * IQR) atau batas bawah (Q1 - 1,5 * IQR), maka data tersebut merupakan outlier. 
```python
import numpy as np

def detect_outliers_iqr(data):
    # Disini didapat Quartil 1 dan Quartil 3
    q1 = np.percentile(data, 25)
    q3 = np.percentile(data, 75)

    # Menghitung IQR - Interquartil Range - Jangkauan
    iqr = q3 - q1

    # Menghitung Batas atas dan Bawahnya, untuk menentukan jika ada nilai yang lebih dari ini maka dianggap outlier.
    lower_bound = q1 - (1.5 * iqr)
    upper_bound = q3 + (1.5 * iqr)

    # Nah disini seperti yang aku bilang diatas adalah untuk mengidentifikasi outlier
    outliers = [x for x in data if x < lower_bound or x > upper_bound]
    # jika x lebih kecil dari batas bawah atau lebih besar dari batas atas maka dianggap outlier

    return outliers

# Contoh penggunaan
data = [1, 2, 3, 4, 5, 6, 7, 30, 100]
outliers = detect_outliers_iqr(data)
print("Outliers:", outliers)
```

### Z-Score 
Z-Score digunakan untuk mengukur seberapa jauh suatu nilai dari nilai rata-rata dalam satuan standar deviasi. Perlu dicatat bahwa metode Z-score memiliki asumsi bahwa datanya mengikuti `distribusi normal`. Formula Z-score adalah sebagai berikut:
![image](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/ca136ea7-9720-42f6-bfc2-93f3b980fb1d)

Di mana:
- \( Z \) adalah Z-score,
- \( X \) adalah nilai yang ingin dihitung Z-score-nya,
- \( miu \) adalah nilai rata-rata dari sampel atau populasi,
- \( sigma \) adalah standar deviasi dari sampel atau populasi.

``` python
import numpy as np
from scipy import stats

def detect_outliers_zscore(data, threshold=3):
    # Menghitung skor Z
    z_scores = np.abs(stats.zscore(data))

    # Mengidentifikasi outlier
    outliers = [data[i] for i, z in enumerate(z_scores) if z > threshold]
    return outliers

# Contoh penggunaan
data = [10, 15, 20, 25, 30, 35, 40, 45, 50, 55, 60, 65, 70, 500]
outliers = detect_outliers_zscore(data)
print("Outliers:", outliers)
```

## 3.3.2 Handling Outlier
1. Menghapus Outlier
```python
import numpy as np

def remove_outliers(data, threshold=3):
    mean = np.mean(data)
    std_dev = np.std(data)
    outliers = [x for x in data if (x - mean) / std_dev > threshold]
    data_clean = [x for x in data if x not in outliers]
    return data_clean

# Contoh penggunaan
data = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 100]
data_clean = remove_outliers(data)
print("Data clean:", data_clean)
```

# 3.4 TRANSFORMASI DATA 
Transformasi data adalah proses mengubah atau memodifikasi data menjadi format atau representasi lain yang lebih sesuai atau berguna untuk analisis atau keperluan lainnya. Ini bisa mencakup penghapusan atau penggabungan kolom, normalisasi nilai-nilai data, atau bahkan penghitungan statistik baru berdasarkan data yang ada. Transformasi data penting dalam analisis data untuk memastikan data yang digunakan sesuai dengan kebutuhan analisis yang dilakukan.
![image](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/c886460e-6394-49dd-a093-e5ceb2f4216f)
`Wide vs. Long Format Data`, about the data Daily temperature from the [National Centers for Environmental Information (NCEI) API](https://www.ncdc.noaa.gov/cdo-web/webservices/v2).
```python
import matplotlib.pyplot as plt
import pandas as pd

wide_df = pd.read_csv('data/wide_data.csv', parse_dates=['date'])
long_df = pd.read_csv(
    'data/long_data.csv', 
    usecols=['date', 'datatype', 'value'], 
    parse_dates=['date']
)[['date', 'datatype', 'value']] # sort columns

# Wide format
wide_df.head(6)
# Long format
long_df.head(6)
```

```python
# Visualisasi Data
wide_df.plot(
    kind='line', y=['TMAX', 'TMIN', 'TOBS'], x='date', 
    title='Temperature in NYC in October 2018',
    figsize=(15, 5)
).set_ylabel('Temperature in Celsius')
plt.show()
```
## 3.4.1 Data Duplikat
Duplikat data merujuk pada kondisi di mana ada beberapa baris dalam dataset yang memiliki nilai yang sama di beberapa atau semua kolomnya. Ini adalah masalah umum dalam analisis data dan dapat memengaruhi hasil analisis jika tidak ditangani dengan benar. Ada beberapa jenis data duplikat yakni :

1. **Duplikat Baris Penuh:** Ini terjadi ketika semua nilai di dua atau lebih baris identik. Dalam kasus ini, seluruh baris dianggap duplikat satu sama lain.

   Contoh:
   ```
   Nama    Usia   Kota
   John    25     New York
   Alice   30     Los Angeles
   John    25     New York   (duplikat)
   ```

2. **Duplikat Berdasarkan Kolom Kunci:** Ini terjadi ketika hanya nilai pada satu atau lebih kolom tertentu yang sama di beberapa baris. Kolom kunci biasanya dipilih sebagai acuan untuk menentukan apakah baris tersebut merupakan duplikat satu sama lain.

   Contoh:
   ```
   ID   Nama
   1    John
   2    Alice
   3    John
   ```

   Jika kolom 'Nama' dianggap sebagai kolom kunci, baris kedua dan ketiga dianggap duplikat.

3. **Duplikat Parsial:** Ini terjadi ketika beberapa nilai dalam satu baris identik dengan beberapa nilai dalam baris lainnya, tetapi tidak semuanya sama.

   Contoh:
   ```
   Nama    Usia   Kota
   John    25     New York
   Alice   30     Los Angeles
   John    30     New York   (duplikat parsial)
   ```

   Di sini, baris kedua dan ketiga dianggap duplikat parsial karena nama dan kota mereka sama, meskipun usia berbeda.

1. Mengidentifikasi data duplikat
```python
import pandas as pd

# Membuat dataframe contoh
data = {
    'Nama Superhero': ['Iron Man', 'Captain America', 'Thor', 'Hulk', 'Black Widow', 'Iron Man','Captain America'],
    'Tim': ['Avengers', 'Avengers', 'Avengers', 'Avengers', 'Avengers', 'Avengers','Avengers'],
    'Kekuatan Utama': ['Teknologi', 'Keterampilan Tempur', 'Kekuatan Dewa', 'Kekuatan Super', 'Keterampilan Mata-mata', 'Teknologi','Keterampilan Tempur'],
    'Kota Asal': ['New York', 'Brooklyn', 'Asgard', 'Dayton', 'Stalingrad', 'Malibu','Brooklyn']
}

df2 = pd.DataFrame(data)
df2
```

```python
# Mengidentifikasi data duplikat
duplikat = df2.duplicated()
duplikat
```

2. Menghapus duplikat berdasarkan kolom kunci
```python
# Menentukan kolom kunci
kolom_kunci = ['Nama Superhero']  # Misalnya menggunakan kolom 'Nama' sebagai kolom kunci

# Mengidentifikasi data duplikat berdasarkan kolom kunci
duplikat = df2.duplicated(subset=kolom_kunci)

# Menghapus baris duplikat berdasarkan kolom kunci
df_cleaned = df2.drop_duplicates(subset=kolom_kunci)

# Tampilkan DataFrame yang sudah dibersihkan
print(df_cleaned)
```
3. Menghapus duplikat data
```python
import pandas as pd

# Membuat dataframe contoh
data = {'Nama': ['John', 'Jane', 'John', 'Adam', 'Jane'],
        'Usia': [25, 30, 25, 35, 30],
        'Kota': ['Jakarta', 'Surabaya', 'Jakarta', 'Bandung', 'Surabaya']}
df3 = pd.DataFrame(data)
# cek duplikat
df3.duplicated()
```

```python
# Menghapus data duplikat (menyimpan baris terakhir yang ditemukan)
df3.drop_duplicates(keep='last')
```

```python
# Menghapus data duplikat (menyimpan baris pertama yang ditemukan)
df.drop_duplicates(keep='first')
```