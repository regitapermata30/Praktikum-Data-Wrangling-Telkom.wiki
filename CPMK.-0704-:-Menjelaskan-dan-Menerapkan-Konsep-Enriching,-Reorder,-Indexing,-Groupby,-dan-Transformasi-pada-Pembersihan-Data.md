# Transformasi Data 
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
### Visualisasi Data
```python
wide_df.plot(
    kind='line', y=['TMAX', 'TMIN', 'TOBS'], x='date', 
    title='Temperature in NYC in October 2018',
    figsize=(15, 5)
).set_ylabel('Temperature in Celsius')
plt.show()
```

##  4.1 Enriching Data
Enrinching data merupakan proses untuk meningkatkan atau memeperbaiki data mentah/ raw data yang sudah ada. Salah satu metodenya yaitu penggabungan data menjadi satu kesatuan agar dapat menjadi acuan keperluan bisnis.
**How to Enrich?**
![image](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/54e7721c-6547-4eed-b524-7b79c268ab7f)
### 4.1.1 Merging DataFrame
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

## 4.2 Reordering dan Indexing
## 4.3 Groupby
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
### 4.3.2 GroupBy dengan Agregate
```python
# GroupBy berdasarkan kolom 'nama_kolom' dan menghitung rata-rata nilai di setiap grup
result = df.groupby('nama_kolom').agg({'Value': 'mean'})
print(result)
```
Fungsi agregasi 'mean' dapat diganti dengan fungsi agregasi lainnya seperti 'sum', 'min', 'max', 'count', dll. sesuai dengan tujuan analisis data yang dilakukan.
## 4.4 Pivot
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
### 4.4.2 Pivot with ``pd.melt``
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