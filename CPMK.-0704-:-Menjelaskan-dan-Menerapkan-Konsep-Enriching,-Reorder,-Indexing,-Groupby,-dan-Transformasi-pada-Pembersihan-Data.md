# Transformasi Data 
Transformasi data adalah proses mengubah atau memodifikasi data menjadi format atau representasi lain yang lebih sesuai atau berguna untuk analisis atau keperluan lainnya. Ini bisa mencakup penghapusan atau penggabungan kolom, normalisasi nilai-nilai data, atau bahkan penghitungan statistik baru berdasarkan data yang ada. Transformasi data penting dalam analisis data untuk memastikan data yang digunakan sesuai dengan kebutuhan analisis yang dilakukan.
![image](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/c886460e-6394-49dd-a093-e5ceb2f4216f)
`Wide vs. Long Format Data`, about the data :
Daily temperature data from the [National Centers for Environmental Information (NCEI) API](https://www.ncdc.noaa.gov/cdo-web/webservices/v2).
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


## 4.2 Indexing
## 4.3 Groupby
## 4.4 Pivot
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

