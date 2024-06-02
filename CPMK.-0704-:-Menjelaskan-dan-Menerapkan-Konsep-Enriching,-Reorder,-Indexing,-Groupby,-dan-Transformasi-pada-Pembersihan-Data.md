# 4.1 Enriching Data
Enrinching data merupakan proses untuk meningkatkan atau memeperbaiki data mentah/ raw data yang sudah ada. Salah satu metodenya yaitu penggabungan data menjadi satu kesatuan agar dapat menjadi acuan keperluan bisnis.
**How to Enrich?**
![image](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/54e7721c-6547-4eed-b524-7b79c268ab7f)
### 4.1.1 Penggabungan DataFrame
#### Concat
Concatenation (Penggabungan) adalah metode penggabungan DataFrame yang paling sederhana. Pada dasarnya, metode ini menyatukan DataFrame secara berdampingan atau vertical. Kita dapat menggunakan method concat dari library pandas untuk melakukannya. Namun, perlu diperhatikan bahwa DataFrame yang akan digabungkan harus memiliki kolom yang sama.
 
![image](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/b11ba0d6-228b-4166-aff7-4b346a80a96d)

Contoh penggabungan dua dataframe menggunakan concat():
```python
pd.concat([dataFrame1, dataFrame2], axis=1)
```
#### Merge
Merge adalah metode penggabungan DataFrame yang lebih kompleks dan sering digunakan dalam analisis data. Metode ini memungkinkan kita untuk menggabungkan DataFrame berdasarkan nilai pada kolom tertentu. Sehingga kita dapat menggabungkan DataFrame yang memiliki kolom yang berbeda namun terhubung oleh satu kolom yang sama.

Berikut adalah beberapa contoh penggabungan DataFrames menggunakan fungsi merge:
```python
Contoh 1: Menggabungkan dua dataframe berdasarkan kolom kunci
merged_df = df1.merge(df2, on='key_column')
Contoh 2: Menggabungkan dua dataframe dengan inner join
merged_df = df1.merge(df2, how='inner', on='key_column')
Contoh 3: Menggabungkan dua dataframe dengan left join
merged_df = df1.merge(df2, how='left', on='key_column')
Contoh 4: Menggabungkan dua dataframe dengan right join
merged_df = df1.merge(df2, how='right', on='key_column')
Contoh 5: Menggabungkan dua dataframe dengan outer join
merged_df = df1.merge(df2, how='outer', on='key_column')
```

NB. fungsi merge() digunakan dari library pandas untuk menggabungkan dataframe -> Argumen `on='key_column'` digunakan untuk menentukan kolom kunci yang akan digunakan sebagai basis penggabungan. Argumen `how` digunakan untuk menentukan jenis penggabungan (inner, left, right, atau outer join).

```python
# Read data
import pandas as pd
weather = pd.read_csv('data/nyc_weather_2018.csv')
station_info = pd.read_csv('data/weather_stations.csv')
# Inner join
inner_join = weather.merge(station_info, left_on='station', right_on='id')
inner_join.sample(5, random_state=0)
```
We can remove the duplication of information in the `station` and `id` columns by renaming one of them before the merge and then simply using `on`:
```python
weather.merge(station_info.rename(dict(id='station'), axis=1), on='station').sample(5, random_state=0)
```
```python
left_join = station_info.merge(weather, left_on='id', right_on='station', how='left')
right_join = weather.merge(station_info, left_on='station', right_on='id', how='right')

right_join.tail()
```

# 4.2 Agregasi Data
Agregasi data merupakan proses penggabungan, peringkasan, atau transformasi data dari bentuk yang lebih rinci menjadi bentuk yang lebih ringkas atau lebih mudah dipahami. Ini sering melibatkan penggunaan fungsi statistik atau operasi matematis untuk menghitung nilai-nilai ringkasan dari kumpulan data yang lebih besar. Berikut adalah beberapa poin penting dalam konsep agregasi data:

### **Tujuan Agregasi Data:**
   * Menggabungkan data yang berbeda menjadi bentuk yang lebih sederhana dan lebih mudah dipahami.
   * Memperoleh wawasan statistik atau pola dari data yang besar atau kompleks.
   * Menyajikan data dalam format yang lebih informatif dan terstruktur.

```python 
import pandas as pd

# Membuat DataFrame contoh
data = {'Nama': ['Alice', 'Bob', 'Charlie', 'David', 'Emily'],
        'Usia': [25, 30, 35, 40, 45],
        'Gaji': [50000, 60000, 70000, 80000, 90000],
        'Anak': [1, 2, 0, 3, 2]}

df = pd.DataFrame(data)

# Menampilkan DataFrame
print("DataFrame Awal:")
print(df)
print()

# Menggunakan fungsi agg() untuk melakukan beberapa agregasi data sekaligus
aggregated_data = df.agg({'Usia': ['min', 'max', 'mean'],
                          'Gaji': 'sum',
                          'Anak': 'mean'})

# Menampilkan hasil agregasi data
print("Hasil Agregasi Data:")
print(aggregated_data)
```

Agregasi data sangat penting dalam analisis data karena memungkinkan kita untuk menyajikan informasi yang relevan dan bermakna dari dataset yang besar dan kompleks. Dengan menggunakan fungsi agregasi yang tepat, kita dapat mengungkap pola, tren, atau hubungan dalam data yang akan membantu pengambilan keputusan yang lebih baik.

## 4.2.3 Groupby
Groupby adalah operasi yang umum digunakan dalam analisis data untuk mengelompokkan data berdasarkan nilai tertentu pada satu atau beberapa kolom. Setelah dilakukan pengelompokan, kita dapat menerapkan fungsi agregasi untuk merangkum informasi yang berkaitan dengan kelompok tersebut.

### Fungsi Agregasi dalam Groupby:
Setelah kita mengelompokkan data, kita ingin merangkum informasi dalam setiap kelompok. Beberapa fungsi agregasi umum yang dapat digunakan melibatkan perhitungan statistik seperti sum, mean, median, min, max, dan lainnya.

### Kapan Kita Menggunakan Groupby?
* Analisis Berdasarkan Kategori: Groupby sangat berguna ketika kita ingin menganalisis data berdasarkan kategori tertentu. Misalnya, kita dapat mengelompokkan data penjualan berdasarkan kategori produk, kota, atau waktu.

* Segmentasi Pelanggan: Dalam analisis pemasaran, kita sering ingin mengelompokkan pelanggan berdasarkan karakteristik tertentu seperti pembelian total atau frekuensi pembelian. Ini memungkinkan kita mengidentifikasi segmentasi pelanggan untuk strategi pemasaran yang lebih baik.

* Aggregasi Waktu: Groupby sering digunakan untuk merangkum data berdasarkan interval waktu tertentu. Misalnya, mengelompokkan data penjualan bulanan atau tahunan untuk melihat tren jangka panjang.

* Data Cleansing dan Pemrosesan: Groupby juga digunakan untuk membersihkan atau memproses data. Misalnya, menghapus atau mengganti nilai-nilai yang hilang berdasarkan kelompok tertentu.

```python
import numpy as np
import pandas as pd
data = {
     'Nama': ['Alice', 'Bob', 'Charlie', 'David', 'Eva', 'Frank', 'Alice', 'Bob', 'Charlie', 'David'],
     'Kota': ['Jakarta', 'Bandung', 'Jakarta', 'Surabaya', 'Bandung', 'Surabaya', 'Jakarta', 'Bandung', 'Jakarta', 'Surabaya'],
     'Usia': [25, 30, 35, 40, 45, 50, 28, 33, 38, 43],
     'Nilai': [85, 92, 78, 88, 95, 82, 89, 90, 84, 91]}
df = pd.DataFrame(data)
```
```python
grouped_df = df.groupby('Kota')

for name, group in grouped_df:
     print("Kota:", name)
     print(group)
     print("\n")
```
```python 
import pandas as pd

# Create a sample DataFrame
data = {
    'Region': ['East', 'West', 'East', 'South', 'North', 'West', 'East', 'South'],
    'Product': ['Apple', 'Banana', 'Apple', 'Banana', 'Apple', 'Banana', 'Apple', 'Banana'],
    'Sales': [100, 150, 200, 120, 180, 130, 220, 140]
}

df = pd.DataFrame(data)

```
```python
# Group by 'Region' and sum the 'Sales'
region_sales = df.groupby('Region')['Sales'].sum()
print(region_sales)
```

### GroupBy dengan Agregate
```python
# GroupBy berdasarkan kolom 'nama_kolom' dan menghitung rata-rata nilai di setiap grup
result = df.groupby('nama_kolom').agg({'Value': 'mean'})
print(result)
```
Fungsi agregasi 'mean' dapat diganti dengan fungsi agregasi lainnya seperti 'sum', 'min', 'max', 'count', dll. sesuai dengan tujuan analisis data yang dilakukan.

## 4.2.4 Pivot
Pivot table adalah alat analisis yang kuat dalam pengolahan data, terutama digunakan untuk merangkum dan menganalisis informasi dalam dataset tabular. Fungsinya adalah mengorganisir dan menyusun data dalam bentuk tabel yang lebih informatif dan mudah dipahami.

### Kapan Pivot Table Digunakan?
* Agregasi Data Berdasarkan Kategori: Pivot table sangat berguna ketika kita ingin melihat ringkasan data berdasarkan beberapa kriteria tertentu. Misalnya, dalam dataset penjualan, kita dapat menggunakan pivot table untuk melihat total penjualan berdasarkan kategori produk atau wilayah geografis.

* Menganalisis Data Waktu: Jika kita memiliki data yang mencakup dimensi waktu, pivot table dapat membantu menganalisis tren dan pola seiring waktu. Misalnya, kita dapat membuat pivot table untuk melihat penjualan bulanan atau tahunan.

* Menggabungkan Data dari Beberapa Sumber: Pivot table dapat digunakan untuk menggabungkan informasi dari beberapa tabel atau dataset. Ini membantu dalam menyusun data yang tersebar menjadi suatu tampilan yang lebih terstruktur.

* Analisis Kategori Silang: Jika kita ingin memahami hubungan antara dua atau lebih kategori, pivot table dapat membantu membuat tabel silang (cross-tabulation). Contohnya, kita dapat membuat pivot table untuk melihat seberapa banyak produk tertentu yang dibeli oleh pelanggan dari berbagai kelompok usia.

Untuk melakukan pivoting dataframe pada Pandas, terdapat dua metode yang dapat digunakan yaitu pivot() dan pivot_table(). Metode `pivot()` digunakan untuk mengubah bentuk data dari baris ke kolom tanpa ada perhitungan tambahan, sedangkan metode `pivot_table()` digunakan untuk mengubah bentuk data dengan melakukan pengelompokan berdasarkan nilai tertentu dari data yang ada.

Contoh Penerapan Pivot Table dalam Python

### 4.4.1 Pivot with ``pd.pivot``
```python
pivoted_df = long_df.pivot(index='date', columns='datatype', values='temp_C')
pivoted_df.head()
```
```python
pivoted_df['temp_F']['TMIN'].head()
```
```python
import pandas as pd
# Dataframe
data = pd.DataFrame({
  'kelas': 6*['A'] + 6*['B'],
  'murid': 2*['A1'] + 2*['A2'] + 2*['A3'] + 2*['B1'] + 2*['B2'] + 2*['B3'],
  'pelajaran': 6*['math','english'],
  'nilai': [90,60,70,85,50,60,100,40,95,80,60,45]
}, columns=['kelas','murid','pelajaran','nilai'])

# Pivoting with single column measurement
pivot1 = data.pivot(index='murid', columns='pelajaran', values='nilai')
print('Pivoting with single column measurement:\n', pivot1)
```
### 4.4.2 Unpivot with ``pd.melt``
Untuk melakukan unpivoting dataframe pada Pandas, kita dapat menggunakan metode melt(). Fungsi melt() digunakan untuk unpivoting atau melebur pivot table -> mengubah bentuk data dari kolom ke baris dengan memecah data pada kolom-kolom tertentu menjadi beberapa baris. Dengan demikian, kita dapat melihat data yang tadinya terkonsentrasi menjadi lebih terurai sehingga lebih mudah diproses.

Contoh 4: Unpivoting atau melebur pivot table
```python
import pandas as pd
# Dataframe
data = pd.DataFrame({
  'kelas': 6*['A'] + 6*['B'],
  'murid': 2*['A1'] + 2*['A2'] + 2*['A3'] + 2*['B1'] + 2*['B2'] + 2*['B3'],
  'pelajaran': 6*['math','english'],
  'nilai': [90,60,70,85,50,60,100,40,95,80,60,45]
}, columns=['kelas','murid','pelajaran','nilai'])

# Pivoting dataframe
data_pivot = data.pivot_table(index='kelas',columns='pelajaran',values='nilai',aggfunc='mean').reset_index()
print('Pivoting dataframe:\n', data_pivot)
# [1] Melting dataframe data_pivot
data_melt_1 = pd.melt(data_pivot)
print('Melting dataframe:\n', data_melt_1)
```
```python
import pandas as pd
# Dataframe
data = pd.DataFrame({
  'kelas': 6*['A'] + 6*['B'],
  'murid': 2*['A1'] + 2*['A2'] + 2*['A3'] + 2*['B1'] + 2*['B2'] + 2*['B3'],
  'pelajaran': 6*['math','english'],
  'nilai': [90,60,70,85,50,60,100,40,95,80,60,45]
}, columns=['kelas','murid','pelajaran','nilai'])
# Pivoting dataframe
data_pivot = data.pivot_table(index='kelas',columns='pelajaran',values='nilai', aggfunc='mean').reset_index()
print('Pivoting dataframe:\n', data_pivot)
# [3.a] Melting dataframe data_pivot dengan value_vars
data_melt_3a = pd.melt(data_pivot, value_vars=['math'])
print('Melting dataframe dengan value_vars:\n', data_melt_3a)
# [3.b] Melting dataframe data_pivot dengan id_vars dan value_vars
data_melt_3b = pd.melt(data_pivot, id_vars='kelas', value_vars=['math'])
print('Melting dataframe dengan id_vars dan value_vars:\n', data_melt_3b)
# [4] Melting dataframe data_pivot dengan id_vars, value_vars, var_name. dan value_name
data_melt_4 = pd.melt(data_pivot, id_vars='kelas', value_vars=['english','math'], var_name='pelajaran', value_name='nilai')
print('Melting dataframe dengan id_vars, value_vars, var_name. dan value_name:\n', data_melt_4)
```