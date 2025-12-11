# 😊 World Happiness Report 2019 – Çok Değişkenli Veri Analizi

Bu proje, **2019 Dünya Mutluluk Raporu (World Happiness Report)** verilerini kullanarak ülkelerin mutluluk skorları ile ekonomik ve sosyal parametreler arasındaki ilişkileri inceleyen çok değişkenli bir veri analizidir.

Analizde özellikle şu ilişkiler ele alınmıştır:

- 💰 **GDP per capita → Happiness Score**
- 🕊️ **Freedom to make life choices → Happiness Score**
- 🔥 **Korelasyon heatmap** ile çok değişkenli ilişki inceleme
- 📈 **Lineer regresyon modeli** ile mutluluk skorunun tahmini

Veri seti Kaggle’daki 2019 mutluluk raporu dosyasından alınmıştır.

---

## 📁 Proje Yapısı

```text
WORLD_HAPPINESS_MULTIVARIATE_ANALYSIS/
├── data/
│   └── world_happiness.csv
├── figures/
│   ├── gdp_vs_happiness_2019.png
│   └── happiness_corr_heatmap_2019.png
├── notebooks/
│   └── world_happiness_analysis.ipynb
├── README.md
└── requirements.txt
````

---

## 🔍 Analiz Adımları

### 1️⃣ Veri Hazırlama

* Kaggle’dan indirilen **2019 World Happiness Report** CSV dosyası `data/world_happiness.csv` olarak kaydedilir.
* Kullanılan kolonlar:

  * `Score` (Mutluluk Skoru)
  * `GDP per capita`
  * `Freedom to make life choices`
* Eksik veriler temizlenir.

### 2️⃣ Veri Görselleştirme

Projede farklı grafiklerle ilişkiler analiz edilmiştir:

#### • GDP per capita → Happiness

Scatter + regresyon çizgisi ile ekonomik refahın mutluluk üzerindeki etkisi gösterilmiştir.

#### • Freedom to make life choices → Happiness

Özgürlük seviyesinin mutlulukla ilişkisi incelenmiştir.

#### • Korelasyon Heatmap

Tüm sayısal özelliklerin çok değişkenli korelasyonu çıkarılmıştır:

* Social support
* Healthy life expectancy
* Generosity
* Perceptions of corruption
* GDP
* Freedom
* Happiness score

Bu grafik, mutluluğa katkı yapan başlıca faktörlerin genel görünümünü sağlar.

---

## 📊 Modelleme: Lineer Regresyon

Mutluluk skorunu tahmin etmek için şu iki değişken kullanılmıştır:

* GDP per capita
* Freedom to make life choices

Modelden elde edilen performans metrikleri:

* RMSE (Hata Ortalaması Kökü)
* MAE (Mutlak Hata Ortalaması)
* R² (Modelin açıklayıcılık oranı)

Ayrıca **Gerçek vs Tahmin** grafiği ile model uyumu görselleştirilmiştir.

---

## 🖼️ Örnek Grafikler

### GDP vs Happiness Score (2019)

![GDP vs Happiness](figures/gdp_vs_happiness_2019.png)

### Korelasyon Heatmap

![Correlation Heatmap](figures/happiness_corr_heatmap_2019.png)

---

## 🔧 Kullanılan Teknolojiler

* Python
* pandas
* numpy
* matplotlib
* seaborn
* scikit-learn

---

## 🚀 Çalıştırma

### 1. Gerekli paketleri yükleyin:

```bash
pip install -r requirements.txt
```

### 2. Notebook’u açın:

```bash
jupyter notebook
```
