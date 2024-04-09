# Transformasi Data 
Transformasi data adalah proses mengubah atau memodifikasi data menjadi format atau representasi lain yang lebih sesuai atau berguna untuk analisis atau keperluan lainnya. Ini bisa mencakup penghapusan atau penggabungan kolom, normalisasi nilai-nilai data, atau bahkan penghitungan statistik baru berdasarkan data yang ada. Transformasi data penting dalam analisis data untuk memastikan data yang digunakan sesuai dengan kebutuhan analisis yang dilakukan.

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

