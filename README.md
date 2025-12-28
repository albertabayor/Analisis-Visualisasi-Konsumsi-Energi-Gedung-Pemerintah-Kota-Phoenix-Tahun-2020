# Tugas Visualisasi Analisis Data - Energy Consumption 2020

## Instalasi

1. **Create virtual environment (recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/Mac
   # atau
   venv\\Scripts\\activate  # Windows
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run Jupyter:**
   ```bash
   jupyter notebook index.ipynb
   ```

   Atau gunakan Jupyter Lab:
   ```bash
   jupyter lab index.ipynb
   ```

## Isi Notebook

Notebook ini mencakup analisis visualisasi konsumsi energi gedung pemerintah Kota Phoenix tahun 2020 dengan 5 jenis visualisasi:

1. **Ranking** (2 chart)
   - Konsumsi Listrik per Departemen (Top 15)
   - Konsumsi Listrik per Gedung (Top 15)

2. **Correlation** (2 chart)
   - Matriks Korelasi Variabel Energi
   - Scatter Plot Building Area vs Electricity Usage

3. **Distribution** (4 chart)
   - Histogram Konsumsi Listrik
   - Box Plot per Departemen (Top 10)
   - Violin Plot per Provider
   - Pie Chart Building Type

4. **Time Series** (1 chart)
   - Simulasi Tren Konsumsi Listrik Bulanan (Top 5 Gedung)

5. **Spasial** (2 chart)
   - Peta Sebaran dengan Folium
   - Scatter Map dengan Plotly

## Struktur Notebook

- Pendahuluan
- Import Library & Load Data
- Data Preprocessing
- Visualisasi & Interpretasi
- Kesimpulan & Insight

## Data Sumber
Data diambil dari [Kaggle - Energy consumption
](https://www.kaggle.com/code/a3amat02/energy-consumption/input).

Best regards,
Emmanuel Albert A Bayor (Emmy)