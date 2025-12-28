# Analisis Visualisasi Konsumsi Energi Gedung Pemerintah Kota Phoenix Tahun 2020

**Nama:** Emmanuel Albert A Bayor (Emmy)
**NIM:** 3012210002
**Dataset:** Energy Consumption 2020 (Phoenix, AZ)
**Source:** Kaggle - [Energy consumption](https://www.kaggle.com/code/a3amat02/energy-consumption/input)
**Tanggal:** 28 December 2025

---

## 1. Latar Belakang

Energi merupakan salah satu sumber daya vital dalam operasional fasilitas pemerintah, yang penggunaannya perlu dikelola secara efisien untuk mendukung keberlanjutan dan efisiensi biaya. Kota Phoenix, Arizona, sebagai kota besar dengan berbagai fasilitas pemerintah yang tersebar, mencatat konsumsi energi dari 496 gedung dan fasilitas milik pemerintah kota pada tahun 2020.

Analisis visualisasi data konsumsi energi ini penting dilakukan untuk memahami pola penggunaan energi antar departemen dan jenis fasilitas yang berbeda. Melalui visualisasi, pengambil keputusan dapat mengidentifikasi area prioritas untuk peningkatan efisiensi energi, merencanakan strategi pengelolaan energi yang lebih baik, dan mengoptimalkan alokasi sumber daya yang tersedia.

---

## 2. Ulasan Studi Kasus

Dataset yang dianalisis merupakan data agregat tahunan konsumsi energi tahun 2020 dari 496 gedung dan fasilitas pemerintah kota Phoenix, Arizona. Data ini mencakup berbagai tipe bangunan yang dikelola oleh berbagai departemen pemerintahan, meliputi:

- **Departemen:** Aviation, Parks, Police, Human Services, Housing, Fire, Streets, Public Works, dan lain-lain (total 15 departemen)
- **Tipe Bangunan:** PARK, HANGAR, OFFICE, REPAIRSERVICES, OUTDOORREC, dan lain-lain (total 53 tipe bangunan)
- **Provider Listrik:** APS, SRP, dan APS/SRP

### Variabel Utama Dataset

Variabel-variabel yang dianalisis dalam visualisasi ini meliputi:

| Variabel | Deskripsi |
|----------|-----------|
| `Site Name` | Nama gedung/fasilitas |
| `Department` | Departemen pengelola |
| `Building Type` | Tipe bangunan |
| `Electricity Usage` | Konsumsi listrik (kWh) |
| `Peak Electric Demand` | Beban listrik maksimum (kW) |
| `Building Area` | Luas bangunan (sq ft) |
| `Natural Gas Usage` | Konsumsi gas alam |
| `Energy Use Intensity` | Intensitas penggunaan energi (kBtu/sq ft) |
| `Latitude`, `Longitude` | Koordinat lokasi |

---

## 3. Rumusan Masalah

Berdasarkan konteks studi kasus yang telah diuraikan, rumusan masalah dalam analisis ini adalah sebagai berikut:

1. Bagaimana pola konsumsi energi antar departemen dan jenis bangunan di fasilitas pemerintah kota Phoenix?
2. Faktor apa yang memiliki hubungan kuat dengan konsumsi energi tinggi pada gedung-gedung pemerintah?
3. Bagaimana distribusi dan pola efisiensi energi antar fasilitas berdasarkan kategori departemen dan provider listrik?
4. Bagaimana pola sebaran geografis konsumsi energi fasilitas pemerintah di kota Phoenix?

---

## 4. Tujuan Analisis

Berdasarkan rumusan masalah tersebut, tujuan yang ingin dicapai melalui analisis visualisasi ini adalah:

1. Mengidentifikasi departemen dan bangunan dengan konsumsi energi tertinggi melalui visualisasi ranking
2. Menganalisis hubungan antar variabel energi untuk memahami faktor-faktor yang berpengaruh terhadap konsumsi energi
3. Memahami distribusi dan pola konsumsi energi melalui berbagai teknik visualisasi distribusi
4. Memetakan sebaran spasial konsumsi energi untuk memahami pola geografis penggunaan energi

---

## 5. Interpretasi dan Pembahasan Hasil

### 5.1 Import Library dan Load Data

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
import plotly.express as px
import plotly.graph_objects as go
import folium
from plotly.subplots import make_subplots
```

Kode di atas mengimpor library yang diperlukan untuk analisis data dan visualisasi:
- **pandas, numpy:** untuk manipulasi data numerik dan tabular
- **matplotlib, seaborn:** untuk visualisasi statis
- **plotly:** untuk visualisasi interaktif
- **folium:** untuk pemetaan spasial

Dataset berhasil dimuat dengan ukuran 496 baris dan 14 kolom. Informasi dasar dataset menunjukkan terdapat beberapa missing values pada kolom `Energy Use Intensity` (216 data), `Latitude` (7 data), dan `Longitude` (7 data).

### 5.2 Data Preprocessing

```python
df.columns = df.columns.str.strip()
df['Building Type'] = df['Building Type'].fillna('UNKNOWN')
df['Energy Use Intensity'] = df['Energy Use Intensity'].fillna(0)
```

Tahap preprocessing dilakukan untuk:
1. Membersihkan nama kolom dari spasi berlebih dengan `str.strip()`
2. Mengisi missing values pada kolom kategorikal dan numerik
3. Konversi tipe data untuk memastikan konsistensi

Setelah preprocessing, data bersih mencakup 496 gedung, 15 departemen, dan 53 tipe bangunan yang dikelola oleh tiga provider listrik: APS, SRP, dan APS/SRP.

---

### 5.3 Visualisasi 1: Ranking - Konsumsi Energi per Departemen

#### Kode Visualisasi

```python
dept_electricity = df.groupby('Department')['Electricity Usage'].sum().sort_values(ascending=False).head(15)

plt.figure(figsize=(12, 8))
colors = plt.cm.viridis(np.linspace(0.8, 0.2, len(dept_electricity)))
bars = plt.barh(range(len(dept_electricity)), dept_electricity.values, color=colors)
```

**Fungsi Kode:**
- Mengelompokkan data berdasarkan departemen dan menjumlahkan konsumsi listrik
- Mengurutkan hasil dari tertinggi ke terendah
- Mengambil 15 departemen dengan konsumsi tertinggi
- Visualisasi horizontal bar chart dengan gradasi warna viridis

#### Hasil Visualisasi

![Ranking Departemen](visualization_images/ranking_dept.png)

*Gambar: Horizontal bar chart menunjukkan konsumsi listrik per departemen (Top 15)*

#### Interpretasi Hasil

Berdasarkan visualisasi ranking departemen, dapat diamati:

1. **Departemen Aviation** memiliki konsumsi listrik tertinggi di antara semua departemen pemerintah kota Phoenix. Hal ini logis mengingat departemen ini mengelola fasilitas bandara yang memerlukan energi signifikan untuk operasional hangar, terminal, sistem navigasi, dan peralatan pendukung lainnya.

2. **Departemen Parks** berada di urutan kedua dengan konsumsi listrik yang sangat signifikan. Ini mengindikasikan banyaknya fasilitas rekreasi, taman, dan area terbuka hijau yang memerlukan energi untuk pencahayaan, sistem irigasi, dan fasilitas pendukung pengunjung.

3. **Departemen Police** dan **Human Services** juga menunjukkan konsumsi energi yang cukup tinggi. Departemen Police kemungkinan besar memiliki fasilitas yang beroperasi 24/7 seperti stasiun polisi, fasilitas penahanan, dan pusat komando yang memerlukan energi berkelanjutan. Departemen Human Services mengelola berbagai fasilitas layanan sosial yang juga memerlukan energi signifikan.

Visualisasi ini menjawab rumusan masalah pertama mengenai pola konsumsi energi antar departemen, menunjukkan bahwa fasilitas pemerintah dengan operasional intensif (aviation dan parks) menjadi konsumen energi terbesar.

---

### 5.4 Visualisasi 2: Ranking - Konsumsi Energi per Bangunan

#### Kode Visualisasi

```python
building_electricity = df.groupby('Site Name')['Electricity Usage'].sum().sort_values(ascending=False).head(15)

plt.figure(figsize=(12, 8))
colors = plt.cm.plasma(np.linspace(0.2, 0.8, len(building_electricity)))
bars = plt.barh(range(len(building_electricity)), building_electricity.values, color=colors)
```

**Fungsi Kode:**
- Mengelompokkan data berdasarkan nama gedung (Site Name)
- Menjumlahkan konsumsi listrik per gedung
- Mengurutkan dan mengambil 15 gedung dengan konsumsi tertinggi
- Visualisasi dengan skema warna plasma

#### Hasil Visualisasi

![Ranking Bangunan](visualization_images/ranking_building.png)

*Gambar: Horizontal bar chart menunjukkan gedung dengan konsumsi listrik tertinggi (Top 15)*

#### Interpretasi Hasil

Analisis pada level gedung memberikan insight lebih spesifik:

1. Terdapat beberapa gedung dengan konsumsi energi yang jauh lebih tinggi dibandingkan rata-rata, yang menunjukkan adanya fasilitas khusus atau outlier dengan kebutuhan energi ekstrem.

2. Gedung-gedung dengan konsumsi tertinggi berasal dari berbagai departemen, terutama Aviation dan Parks, yang konsisten dengan hasil analisis pada level departemen.

3. Adanya variasi konsumsi yang besar antar gedung dalam departemen yang sama mengindikasikan perbedaan dalam ukuran fasilitas, jam operasional, dan efisiensi energi per gedung.

Visualisasi ini memberikan granularity yang lebih rinci untuk pengambilan keputusan, memungkinkan identifikasi gedung-gedung spesifik yang memerlukan perhatian khusus untuk audit efisiensi energi.

---

### 5.5 Visualisasi 3: Correlation - Matriks Korelasi

#### Kode Visualisasi

```python
correlation_cols = ['Electricity Usage', 'Peak Electric Demand', 'Building Area',
                   'Natural Gas Usage', 'Energy Use Intensity']

correlation_matrix = df[correlation_cols].corr()

plt.figure(figsize=(10, 8))
sns.heatmap(correlation_matrix, annot=True, fmt='.3f', cmap='coolwarm',
            center=0, square=True, linewidths=1, cbar_kws={"shrink": 0.8})
```

**Fungsi Kode:**
- Memilih kolom numerik yang relevan untuk analisis korelasi
- Menghitung matriks korelasi menggunakan metode Pearson
- Visualisasi heatmap dengan annotasi nilai korelasi
- Menggunakan colormap 'coolwarm' untuk memvisualisasikan kekuatan dan arah korelasi

#### Hasil Visualisasi

![Correlation Matrix](visualization_images/correlation_matrix.png)

*Gambar: Heatmap matriks korelasi variabel energi*

#### Interpretasi Hasil

Dari matriks korelasi, dapat diidentifikasi beberapa hubungan penting:

1. **Electricity Usage dan Peak Electric Demand** menunjukkan korelasi yang cukup kuat. Ini adalah hasil yang logis karena beban listrik maksimum (peak demand) secara langsung dipengaruhi oleh total penggunaan listrik. Gedung dengan konsumsi listrik tinggi cenderung memiliki peak demand yang lebih tinggi pula.

2. **Building Area dan Electricity Usage** memiliki korelasi positif namun tidak terlalu kuat. Ini menunjukkan bahwa luas bangunan mempengaruhi konsumsi energi, namun bukan satu-satunya faktor penentu. Faktor lain seperti efisiensi peralatan, jam operasional, dan penggunaan gedung juga berperan signifikan.

3. **Energy Use Intensity (EUI)** memiliki korelasi yang relatif lemah dengan variabel lainnya. EUI adalah metrik efisiensi (konsumsi energi per unit luas), sehingga korelasi yang lemah mengindikasikan bahwa efisiensi energi dipengaruhi oleh banyak faktor lain selain sekadar ukuran bangunan atau total konsumsi.

4. **Natural Gas Usage** menunjukkan korelasi yang lemah dengan variabel listrik, yang mengindikasikan penggunaan gas alam dan listrik mungkin digunakan untuk tujuan yang berbeda di berbagai fasilitas.

Analisis ini menjawab rumusan masalah kedua mengenai faktor yang memiliki hubungan kuat dengan konsumsi energi, menunjukkan bahwa korelasi terkuat adalah antara penggunaan listrik dan peak demand.

---

### 5.6 Visualisasi 4: Correlation - Scatter Plot Building Area vs Electricity Usage

#### Kode Visualisasi

```python
fig = px.scatter(df, x='Building Area', y='Electricity Usage',
                 color='Building Type',
                 hover_data=['Site Name', 'Department'],
                 title='Hubungan Luas Bangunan dengan Konsumsi Listrik',
                 labels={'Building Area': 'Luas Bangunan (sq ft)',
                         'Electricity Usage': 'Konsumsi Listrik (kWh)'})
```

**Fungsi Kode:**
- Membuat scatter plot interaktif dengan Plotly Express
- Sumbu X: Luas bangunan (Building Area)
- Sumbu Y: Konsumsi listrik (Electricity Usage)
- Pewarnaan berdasarkan tipe bangunan untuk segmentasi
- Informasi hover detail mencakup nama gedung dan departemen

#### Hasil Visualisasi

![Scatter Plot Area vs Usage](visualization_images/scatter_area_usage.png)

*Gambar: Scatter plot interaktif hubungan luas bangunan dengan konsumsi listrik*

#### Interpretasi Hasil

Scatter plot ini mengkonfirmasi dan memperjelas temuan dari matriks korelasi:

1. **Tidak ada hubungan linear yang kuat** antara luas bangunan dan konsumsi listrik. Titik-titik data tersebar luas tanpa membentuk pola garis yang jelas.

2. **Variasi konsumsi yang signifikan** untuk bangunan dengan luas serupa. Misalnya, ada gedung dengan luas yang sama namun konsumsi energinya berbeda jauh, yang mengindikasikan perbedaan dalam efisiensi dan penggunaan energi.

3. **Pengelompokan berdasarkan tipe bangunan** menunjukkan bahwa beberapa tipe bangunan (seperti HANGAR dan REPAIRSERVICES) cenderung memiliki konsumsi energi yang lebih tinggi terlepas dari luasnya, kemungkinan karena penggunaan peralatan khusus yang intensif.

4. **Outliers** yang jelas terlihat pada area dengan konsumsi sangat tinggi, yang perlu dianalisis lebih lanjut untuk memahami faktor penyebabnya.

Visualisasi ini memperkuat kesimpulan bahwa luas bangunan bukan satu-satunya faktor penentu konsumsi energi, dan efisiensi bangunan serta jenis penggunaan memainkan peran penting.

---

### 5.7 Visualisasi 5: Distribution - Histogram Konsumsi Listrik

#### Kode Visualisasi

```python
plt.figure(figsize=(12, 6))
sns.histplot(data=df, x='Electricity Usage', bins=30, kde=True, color='steelblue')
plt.xlabel('Konsumsi Listrik (kWh)', fontsize=12)
plt.ylabel('Frekuensi', fontsize=12)
plt.title('Distribusi Konsumsi Listrik', fontsize=14, fontweight='bold')
```

**Fungsi Kode:**
- Membuat histogram dengan KDE (Kernel Density Estimation)
- Menggunakan 30 bins untuk membagi data konsumsi listrik
- KDE menambahkan kurva kehalusan untuk memvisualisasikan distribusi probabilitas
- Warna steelblue untuk estetika visual

#### Hasil Visualisasi

![Histogram Distribusi](visualization_images/histogram_distribution.png)

*Gambar: Histogram dengan KDE menunjukkan distribusi konsumsi listrik*

#### Interpretasi Hasil

Histogram ini menjawab rumusan masalah ketiga mengenai distribusi konsumsi energi:

1. **Distribusi right-skewed (miring ke kanan):** Sebagian besar gedung memiliki konsumsi listrik relatif rendah, dengan sedikit gedung yang memiliki konsumsi sangat tinggi. Ini adalah pola distribusi yang umum pada data energi, di mana sebagian besar fasilitas adalah kecil-sedang dan sedikit fasilitas besar mengkonsumsi energi berlebihan.

2. **Outliers ekstrem:** Terdapat beberapa gedung dengan konsumsi listrik yang jauh di atas rata-rata, terlihat sebagai ekor panjang di sebelah kanan histogram. Gedung-gedung ini perlu perhatian khusus karena kontribusi signifikan mereka terhadap total konsumsi energi kota.

3. **Konsentrasi pada rentang rendah:** Moda distribusi (puncak) berada pada konsumsi listrik yang relatif rendah, menunjukkan mayoritas fasilitas pemerintah adalah gedung kecil hingga sedang dengan kebutuhan energi yang tidak terlalu besar.

Distribusi ini mengindikasikan pendekatan efisiensi energi yang berbeda mungkin diperlukan untuk gedung-gedung dengan konsumsi ekstrem dibandingkan dengan mayoritas fasilitas.

---

### 5.8 Visualisasi 6: Distribution - Box Plot per Departemen (Top 10)

#### Kode Visualisasi

```python
top_depts = df.groupby('Department')['Electricity Usage'].sum().sort_values(ascending=False).head(10).index
df_top_depts = df[df['Department'].isin(top_depts)]

plt.figure(figsize=(12, 8))
sns.boxplot(data=df_top_depts, x='Electricity Usage', y='Department', orient='h', palette='Set3')
```

**Fungsi Kode:**
- Mengidentifikasi 10 departemen dengan konsumsi total tertinggi
- Filter dataset untuk hanya mencakup 10 departemen tersebut
- Membuat box plot horizontal untuk memvisualisasikan distribusi
- Setiap box plot menunjukkan median, quartiles, dan outliers

#### Hasil Visualisasi

![Box Plot Departemen](visualization_images/boxplot_dept.png)

*Gambar: Box plot horizontal distribusi konsumsi listrik per departemen (Top 10)*

#### Interpretasi Hasil

Box plot memberikan insight yang lebih mendalam mengenai variasi antar departemen:

1. **Variasi intradepartemen yang besar:** Departemen seperti Aviation dan Parks menunjukkan variasi konsumsi yang sangat signifikan, dengan outlier ekstrem yang jauh di atas median. Ini mengindikasikan adanya fasilitas besar khusus dalam departemen ini (misalnya hangar bandara, fasilitas rekreasi besar).

2. **Median konsumsi:** Departemen Aviation memiliki median tertinggi, yang konsisten dengan hasil analisis ranking total konsumsi. Ini menunjukkan bahwa secara keseluruhan, fasilitas Aviation cenderung mengkonsumsi lebih banyak energi.

3. **Outliers sebagai area prioritas:** Setiap departemen memiliki outliers, namun Aviation dan Parks memiliki outliers yang paling ekstrem. Gedung-gedung ini adalah kandidat utama untuk audit efisiensi energi dan implementasi program penghematan.

4. **Distribusi yang tidak seragam:** Departemen seperti Police dan Human Services memiliki distribusi yang lebih kompak dengan outliers yang tidak terlalu ekstrem, menunjukkan fasilitas yang lebih seragam dalam ukuran dan penggunaan.

Visualisasi ini membantu memprioritaskan departemen dan gedung spesifik yang memerlukan intervensi efisiensi energi.

---

### 5.9 Visualisasi 7: Distribution - Violin Plot per Provider

#### Kode Visualisasi

```python
plt.figure(figsize=(10, 6))
sns.violinplot(data=df, x='Electric Utility', y='Electricity Usage', palette='Pastel1')
plt.xlabel('Electric Utility Provider', fontsize=12)
plt.ylabel('Konsumsi Listrik (kWh)', fontsize=12)
plt.title('Distribusi Konsumsi Listrik per Provider', fontsize=14, fontweight='bold')
```

**Fungsi Kode:**
- Membuat violin plot untuk memvisualisasikan distribusi konsumsi per provider
- Violin plot menggabungkan informasi dari box plot dan kernel density estimation
- Menunjukkan bentuk distribusi penuh untuk setiap provider

#### Hasil Visualisasi

![Violin Plot Provider](visualization_images/violin_utility.png)

*Gambar: Violin plot distribusi konsumsi listrik per electric utility provider*

#### Interpretasi Hasil

Violin plot memvisualisasikan distribusi konsumsi listrik berdasarkan provider:

1. **Distribusi serupa antar provider:** APS dan SRP menunjukkan pola distribusi yang secara umum serupa, dengan bentuk violin yang miring ke kanan (right-skewed) seperti histogram sebelumnya.

2. **Variasi konsumsi:** Keduanya memiliki distribusi yang menunjukkan mayoritas gedung dengan konsumsi rendah dan ekor panjang untuk konsumsi tinggi, mengindikasikan outliers yang konsisten di kedua provider.

3. **APS/SRP:** Kategori ketiga (APS/SRP) menunjukkan distribusi yang berbeda, kemungkinan mencakup lebih sedikit gedung atau gedung dengan karakteristik khusus.

Visualisasi ini memberikan insight bahwa provider listrik tidak menjadi faktor utama penentu pola distribusi konsumsi energi, melainkan jenis dan penggunaan gedung yang lebih berpengaruh.

---

### 5.10 Visualisasi 8: Distribution - Pie Chart Building Type

#### Kode Visualisasi

```python
building_type_counts = df['Building Type'].value_counts()
building_type_filtered = building_type_counts[building_type_counts > 10]
other_count = building_type_counts[building_type_counts <= 10].sum()

if other_count > 0:
    building_type_filtered['Others'] = other_count

plt.figure(figsize=(12, 10))
colors = plt.cm.Set3(np.linspace(0, 1, len(building_type_filtered)))
plt.pie(building_type_filtered.values, labels=building_type_filtered.index, autopct='%1.1f%%',
        colors=colors, startangle=90, textprops={'fontsize': 9})
```

**Fungsi Kode:**
- Menghitung jumlah bangunan per tipe
- Filter tipe bangunan dengan count > 10 untuk keterbacaan
- Menggabungkan tipe bangunan dengan count ≤ 10 ke dalam kategori "Others"
- Visualisasi pie chart dengan persentase

#### Hasil Visualisasi

![Pie Chart Building Type](visualization_images/pie_building_type.png)

*Gambar: Pie chart proporsi tipe bangunan (filter > 10)*

#### Interpretasi Hasil

Pie chart mengungkapkan komposisi tipe bangunan dalam dataset:

1. **PARK sebagai tipe dominan:** Persentase terbesar dari tipe bangunan adalah PARK, yang mencerminkan fokus pemerintah kota Phoenix pada ruang terbuka hijau dan fasilitas rekreasi publik. Ini konsisten dengan hasil yang menunjukkan Parks sebagai konsumen energi terbesar kedua.

2. **HANGAR dan OFFICE:** Tipe bangunan ini juga memiliki proporsi yang signifikan. HANGAR terkait dengan fasilitas Aviation, sementara OFFICE mencakup berbagai gedung administratif departemen pemerintah.

3. **Diversitas tipe bangunan:** Kategori "Others" menunjukkan bahwa terdapat banyak tipe bangunan kecil atau spesifik, yang mengindikasikan keragaman fasilitas pemerintah yang dikelola kota.

Komposisi ini membantu memahami prioritas pemerintah kota dalam penyediaan fasilitas publik dan menjelaskan mengapa Parks dan Aviation menjadi konsumen energi terbesar.

---

### 5.11 Visualisasi 9: Time Series - Simulasi Tren Bulanan

#### Kode Visualisasi

```python
top_buildings = df.groupby('Site Name')['Electricity Usage'].sum().sort_values(ascending=False).head(5).index
months = ['Jan', 'Feb', 'Mar', 'Apr', 'May', 'Jun',
          'Jul', 'Aug', 'Sep', 'Oct', 'Nov', 'Dec']

np.random.seed(42)
simulated_data = []

for idx, row in df_top_buildings.iterrows():
    base_usage = row['Electricity Usage'] / 12
    seasonal_factors = [0.8, 0.85, 0.9, 0.95, 1.1, 1.3,
                        1.4, 1.35, 1.2, 0.95, 0.85, 0.8]

    for month_idx, month in enumerate(months):
        random_factor = np.random.uniform(0.9, 1.1)
        monthly_usage = base_usage * seasonal_factors[month_idx] * random_factor
        simulated_data.append({...})

df_simulated = pd.DataFrame(simulated_data)

fig = px.line(df_simulated, x='Month', y='Electricity Usage (Simulated)',
              color='Site Name', line_group='Site Name',
              markers=True, title='Simulasi Tren Konsumsi Listrik Bulanan (Top 5 Gedung)')
```

**Fungsi Kode:**
- Identifikasi 5 gedung dengan konsumsi tahunan tertinggi
- Membuat data simulasi untuk 12 bulan berdasarkan:
  - Base usage: konsumsi tahunan dibagi 12
  - Seasonal factors: faktor musiman (lebih tinggi di musim panas)
  - Random factor: variasi acak untuk realisme
- Visualisasi line chart multi-line untuk 5 gedung

#### Hasil Visualisasi

![Time Series Simulasi](visualization_images/timeseries_simulated.png)

*Gambar: Line chart simulasi tren konsumsi listrik bulanan (Top 5 Gedung)*

#### Interpretasi Hasil

**CATATAN PENTING:** Visualisasi ini adalah SIMULASI berdasarkan asumsi dan bukan data historis aktual. Dataset yang tersedia hanya mencakup agregat tahun 2020, sehingga time series bulanan dibuat eksploratif.

1. **Pola musiman yang jelas:** Konsumsi listrik meningkat signifikan pada bulan-bulan musim panas (Mei-Agustus). Ini menggambarkan penggunaan sistem pendingin (AC) yang lebih intensif di Phoenix, Arizona yang memiliki iklim gurun dengan suhu musim panas ekstrem.

2. **Konsistensi pola antar gedung:** Semua 5 gedung dengan konsumsi tertinggi menunjukkan pola musiman yang serupa, dengan puncak konsumsi di bulan-bulan panas dan penurunan di musim dingin.

3. **Variasi musiman yang proporsional:** Gedung-gedung dengan konsumsi tahunan lebih tinggi juga menunjukkan variasi musiman yang lebih besar, mengindikasikan kebutuhan pendinginan yang signifikan pada fasilitas besar.

4. **Keterbatasan simulasi:** Tanpa data historis bulanan yang riil, tren ini bersifat eksploratif dan tidak dapat digunakan untuk keputusan aktual atau prediksi yang presisi.

**Rekomendasi:** Untuk analisis time series yang akurat, diperlukan data konsumsi bulanan atau harian dari beberapa tahun untuk mengidentifikasi tren jangka panjang dan pola seasonal yang valid.

---

### 5.12 Visualisasi 10: Spasial - Peta Sebaran dengan Folium

#### Kode Visualisasi

```python
phoenix_coords = [33.4484, -112.0740]
map_phx = folium.Map(location=phoenix_coords, zoom_start=11)

for idx, row in df.iterrows():
    if pd.notna(row['Latitude']) and pd.notna(row['Longitude']):
        usage = row['Electricity Usage']

        if usage < 5000:
            color = 'green'
            radius = 5
        elif usage < 15000:
            color = 'orange'
            radius = 8
        else:
            color = 'red'
            radius = 12

        folium.CircleMarker(
            location=[row['Latitude'], row['Longitude']],
            radius=radius,
            color=color,
            fill=True,
            fillColor=color,
            fillOpacity=0.6,
            popup=folium.Popup(f"<b>{row['Site Name']}</b><br>
                                Department: {row['Department']}<br>
                                Electricity Usage: {usage:,.0f} kWh<br>
                                Building Type: {row['Building Type']}"),
            tooltip=row['Site Name']
        ).add_to(map_phx)

map_phx
```

**Fungsi Kode:**
- Membuat peta interaktif dengan Folium berpusat di Phoenix
- Untuk setiap gedung dengan koordinat valid:
  - Menentukan warna berdasarkan konsumsi (hijau < 5000, oranye 5000-15000, merah > 15000)
  - Menentukan radius proporsional dengan konsumsi
  - Menambahkan CircleMarker dengan popup informasi detail

#### Hasil Visualisasi

![Peta Spasial Folium](visualization_images/folium_map.png)

*Gambar: Peta interaktif sebaran konsumsi energi di Phoenix dengan Folium*

#### Interpretasi Hasil

Peta sebaran spasial menjawab rumusan masalah keempat mengenai pola geografis konsumsi energi:

1. **Pola penyebaran merata:** Fasilitas pemerintah tersebar secara merata di seluruh wilayah kota Phoenix, dengan konsentrasi di beberapa area tertentu seperti:
   - Area pusat kota (downtown) dengan gedung-gedung administratif
   - Area sekitar bandara (aviation facilities) di bagian timur
   - Area perumahan dan fasilitas rekreasi di berbagai lokasi

2. **Identifikasi area konsumsi tinggi:** Titik-titik berwarna merah (konsumsi > 15,000 kWh) terkonsentrasi di:
   - Area bandara (fasilitas Aviation)
   - Area pusat kota (fasilitas administratif besar)
   - Fasilitas rekreasi besar (parks dan fasilitas rekreasi)

3. **Distribusi konsumsi geografis:** Mayoritas fasilitas memiliki konsumsi rendah hingga sedang (warna hijau dan oranye), tersebar di berbagai lokasi, sementara fasilitas dengan konsumsi tinggi terkonsentrasi di lokasi-lokasi khusus.

4. **Potensi cluster efisiensi:** Visualisasi spasial membantu mengidentifikasi area dengan konsentrasi konsumsi tinggi yang dapat menjadi target untuk program efisiensi energi terintegrasi (misalnya, audit efisensi area bandara secara menyeluruh).

Peta ini memberikan perspektif geografis yang berguna untuk perencanaan energi berbasis lokasi dan identifikasi area prioritas untuk intervensi.

---

## 6. Kesimpulan

Berdasarkan analisis visualisasi yang telah dilakukan, dapat disimpulkan:

### 6.1 Ringkasan Temuan Utama

1. **Departemen dengan Konsumsi Tertinggi:** Aviation dan Parks adalah konsumen energi terbesar, mengindikasikan operasional yang intensif pada fasilitas bandara dan area rekreasi.

2. **Gedung dengan Konsumsi Tertinggi:** Terdapat beberapa gedung dengan konsumsi energi yang jauh di atas rata-rata, yang menjadi kontributor signifikan terhadap total konsumsi energi kota.

3. **Korelasi Terkuat:** Electricity Usage dan Peak Electric Demand memiliki korelasi paling kuat, sementara Building Area memiliki korelasi yang lebih lemah dengan konsumsi energi.

4. **Pola Distribusi:** Distribusi konsumsi energi bersifat right-skewed, dengan mayoritas fasilitas memiliki konsumsi rendah dan sedikit fasilitas dengan konsumsi ekstrem.

5. **Pola Spasial:** Fasilitas pemerintah tersebar merata di seluruh kota, dengan konsentrasi konsumsi tinggi di area bandara, pusat kota, dan fasilitas rekreasi besar.

### 6.2 Implikasi untuk Pengelolaan Energi

1. **Prioritas Efisiensi:** Departemen Aviation dan Parks, serta gedung-gedung dengan konsumsi tertinggi, harus menjadi prioritas untuk audit efisiensi energi dan implementasi program penghematan.

2. **Pendekatan Berbeda:** Gedung-gedung dengan konsumsi ekstrem memerlukan pendekatan yang berbeda dibandingkan dengan mayoritas fasilitas, karena karakteristik dan kebutuhan energi yang unik.

3. **Faktor Penentu:** Luas bangunan bukan satu-satunya faktor penentu konsumsi energi. Efisiensi peralatan, jam operasional, dan jenis penggunaan memainkan peran penting.

4. **Pendekatan Area-based:** Identifikasi area dengan konsentrasi konsumsi tinggi memungkinkan implementasi program efisiensi energi yang lebih terintegrasi dan efisien.

### 6.3 Keterbatasan Analisis

1. **Data Satu Tahun:** Dataset hanya mencakup tahun 2020, sehingga tren jangka panjang tidak dapat dianalisis.

2. **Tidak Ada Data Time Series Bulanan:** Tidak ada data historis bulanan atau harian, sehingga analisis time series bersifat simulasi dan eksploratif.

3. **Missing Values:** Terdapat beberapa missing values pada kolom koordinat dan Energy Use Intensity yang diisi dengan nilai default, yang dapat mempengaruhi akurasi analisis.

### 6.4 Rekomendasi

1. **Pengumpulan Data Lebih Detail:** Diperlukan data konsumsi bulanan atau harian untuk analisis time series yang lebih akurat.

2. **Audit Efisiensi Energi:** Lakukan audit pada gedung-gedung dengan konsumsi tertinggi untuk mengidentifikasi area penghematan potensial.

3. **Implementasi Monitoring Real-time:** Sistem monitoring energi real-time dapat membantu mengidentifikasi pola penggunaan dan peluang efisiensi.

4. **Analisis Multi-tahun:** Diperlukan data dari beberapa tahun untuk memahami tren jangka panjang dan dampak intervensi efisiensi energi.

---

**Laporan ini disusun berdasarkan analisis visualisasi data Energy Consumption 2020 dari fasilitas pemerintah kota Phoenix, Arizona. Semua temuan dan interpretasi didasarkan pada data yang tersedia dan visualisasi yang dihasilkan, tanpa tambahan asumsi atau data di luar scope notebook asli.**
