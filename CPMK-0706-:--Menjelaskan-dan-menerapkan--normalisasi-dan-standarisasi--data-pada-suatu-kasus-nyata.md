## 5.1 Normalisasi Data
Normalisasi adalah teknik untuk mengubah nilai data ke dalam rentang tertentu, biasanya antara 0 dan 1, atau -1 dan 1. Tujuannya adalah untuk memastikan bahwa data memiliki skala yang seragam, terutama jika ada perbedaan yang signifikan dalam skala fitur. 

## 5.2 Standarisasi Data 
Standarisasi adalah teknik untuk mengubah nilai data sehingga memiliki distribusi dengan rata-rata 0 dan standar deviasi 1. Teknik ini penting jika data memiliki berbagai skala dan variabel dengan varians yang sangat berbeda.

## 5.3 Metode Normalisasi dan Standarisasi

#### 1. Min Max Normalization
Min-Max Normalization, juga dikenal sebagai Feature Scaling, adalah teknik yang digunakan untuk merubah skala nilai dalam suatu fitur sehingga berada dalam rentang yang telah ditentukan, biasanya antara 0 dan 1. Tujuannya adalah untuk menghilangkan perbedaan skala antar variabel, memastikan bahwa setiap variabel memberikan kontribusi seimbang terhadap analisis atau pemodelan yang dilakukan, terutama jika metode atau algoritma yang digunakan sensitif terhadap skala variabel.

```python
from sklearn.preprocessing import MinMaxScaler

# Contoh data
data = [[-1, 2], [-0.5, 6], [0, 10], [1, 18]]

# Membuat objek scaler
scaler = MinMaxScaler()

# Melakukan Min-Max Normalization
data_normalized = scaler.fit_transform(data)

# Menampilkan data yang sudah dinormalisasi
print("Data Asli:")
print(data)
print("\nData Setelah Min-Max Normalization:")
print(data_normalized)
```
#### 2. Z-Score Transformation
Z-Score Transformation adalah teknik statistik yang digunakan untuk menstandarisasi data dengan mengubah setiap nilai dalam dataset sehingga memiliki rata-rata 0 dan standar deviasi 1. Ini dilakukan dengan mengurangkan nilai setiap observasi dari rata-rata seluruh dataset dan kemudian membaginya dengan standar deviasi. Hasilnya adalah distribusi data yang terpusat di sekitar nol, dengan sebaran yang diukur dalam satuan standar deviasi.

```python
import numpy as np
from scipy.stats import zscore

# Contoh data
data = np.array([2, 4, 6, 8, 10, 12])

# Melakukan Z-Score Transformation
data_zscore = zscore(data)

# Menampilkan hasil transformasi
print("Original Data:", data)
print("Z-Score Transformed Data:", data_zscore)
```

#### 3