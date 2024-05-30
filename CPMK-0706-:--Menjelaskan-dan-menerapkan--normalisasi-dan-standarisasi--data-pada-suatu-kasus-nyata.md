# 5.1 Normalisasi Data
Normalisasi adalah teknik untuk mengubah nilai data ke dalam rentang tertentu, biasanya antara 0 dan 1, atau -1 dan 1. Tujuannya adalah untuk memastikan bahwa data memiliki skala yang seragam, terutama jika ada perbedaan yang signifikan dalam skala fitur. Berikut merupakan rumusnya:
![image](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/9f523532-124e-4321-94dc-acf0909572a1)

# 5.2 Standarisasi Data 
Standarisasi adalah teknik untuk mengubah nilai data sehingga memiliki distribusi dengan rata-rata 0 dan standar deviasi 1. Teknik ini penting jika data memiliki berbagai skala dan variabel dengan varians yang sangat berbeda. Berikut merupakan rumusnya:

![image](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/123433139/a8e03a90-7bd1-44fc-aab2-586b9a0c8737)


![d7is2b4g](https://github.com/regitapermata30/Praktikum-Data-Wrangling-Telkom/assets/160235710/b87963e9-aab0-467d-aa25-9ccddab2c8db)

## 5.3 Metode Normalisasi dan Standarisasi

### 1. Min Max Normalization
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
Dengan menggunakan Min-Max Normalization, kita dapat memastikan bahwa data memiliki rentang yang seragam, membuatnya lebih mudah untuk dibandingkan dan digunakan dalam berbagai analisis atau pemodelan.

### 2. Z-Score Transformation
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
Z-Score Transformation berguna ketika kita ingin membandingkan atau menggabungkan data yang memiliki skala atau unit yang berbeda. Ini memudahkan interpretasi dan analisis data dengan menghilangkan perbedaan skala yang tidak relevan.

### 3. Box-Cox Transformation
Box-Cox Transformation adalah metode statistik yang digunakan untuk mengubah distribusi data menjadi lebih mendekati distribusi normal. Metode ini mengandalkan parameter λ (lambda) yang dapat memvariasikan transformasi yang diterapkan pada data.

```python
# Box-cox Transformation of non-normal data

# import modules
import numpy as np
from scipy import stats

# plotting modules
import seaborn as sns
import matplotlib.pyplot as plt

# generate non-normal data (exponential)
original_data = np.random.exponential(size = 1000)

# transform training data & save lambda value
fitted_data, fitted_lambda = stats.boxcox(original_data)

# creating axes to draw plots
fig, ax = plt.subplots(1, 2)

# plotting the original data(non-normal) and 
# fitted data (normal)
sns.distplot(original_data, hist = False, kde = True,
			kde_kws = {'shade': True, 'linewidth': 2}, 
			label = "Non-Normal", color ="green", ax = ax[0])

sns.distplot(fitted_data, hist = False, kde = True,
			kde_kws = {'shade': True, 'linewidth': 2}, 
			label = "Normal", color ="green", ax = ax[1])

# adding legends to the subplots
plt.legend(loc = "upper right")

# rescaling the subplots
fig.set_figheight(5)
fig.set_figwidth(10)

print(f"Lambda value used for Transformation: {fitted_lambda}")
```
Melalui Box-Cox Transformation, kita dapat meningkatkan normalitas data, seperti yang tercermin dalam perbandingan histogram sebelum dan sesudah transformasi. Transformasi ini berguna terutama ketika data awalnya tidak terdistribusi normal, dan kita ingin memenuhi asumsi normalitas untuk metode statistik tertentu.

#### 4. Uji normalitas data
Uji normalitas adalah teknik statistik yang digunakan untuk menentukan sejauh mana data mengikuti distribusi normal atau Gaussian. Dalam konteks pengolahan data, uji normalitas sering digunakan untuk memastikan bahwa data memenuhi asumsi distribusi normal sebelum menerapkan teknik analisis atau model tertentu yang memerlukan asumsi tersebut.

```python
from scipy.stats import shapiro

def normality_test(data):
    # Melakukan uji normalitas menggunakan tes Shapiro-Wilk
    stat, p_value = shapiro(data)
    
    # Menampilkan hasil uji
    print(f'Statistic = {stat:.3f}, p-value = {p_value:.3f}')
    
    # Menentukan apakah data mengikuti distribusi normal
    if p_value > 0.05:
        print('Data mungkin mengikuti distribusi normal.')
    else:
        print('Data tidak mengikuti distribusi normal.')

# Contoh penggunaan
data_example = [0.873, 2.817, 0.121, -0.945, -0.055, -1.436, 0.360, -1.478, -1.637, -1.869]
normality_test(data_example)
```