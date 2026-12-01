
# Home Credit Default Risk Prediction

## Proje Hakkında

Bu proje, BYM447 Makine Öğrenmesi dersi kapsamında geliştirilmiştir. Home Credit Default Risk veri seti kullanılarak kredi başvurusunda bulunan bireylerin geri ödeme güçlüğü yaşama olasılığının tahmin edilmesi amaçlanmaktadır.

Çalışma, ikili sınıflandırma problemidir. Hedef değişken `TARGET` olup:

- `0`: Geri ödeme güçlüğü gözlenmeyen başvuru
- `1`: Geri ödeme güçlüğü gözlenen başvuru

Proje kapsamında veri analizi, veri ön işleme, farklı makine öğrenmesi modellerinin karşılaştırılması, hiperparametre optimizasyonu, eşik değeri analizi, ablation çalışması, öğrenme ve doğrulama eğrileri ile hata analizi gerçekleştirilmiştir.

## Veri Seti

**Home Credit Default Risk – Kaggle**

Veri seti bağlantısı:

https://www.kaggle.com/competitions/home-credit-default-risk/data

Projede kullanılan dosyalar:

- `application_train.csv`
- `HomeCredit_columns_description.csv`

Veri setinin temel özellikleri:

| Özellik               |                  Değer |
| ---------------------- | ----------------------: |
| Gözlem sayısı       |                 307.511 |
| Toplam sütun sayısı |                     122 |
| Hedef değişken       |              `TARGET` |
| Problem türü         | İkili sınıflandırma |

**Önemli:** Veri dosyaları boyutları nedeniyle GitHub deposunda tutulmamaktadır. Çalıştırmadan önce Kaggle üzerinden indirilerek `data/` klasörüne yerleştirilmelidir.

**Veri Setinin Kullanım Kapsamı**

Home Credit Default Risk veri seti, Kaggle platformunda düzenlenen bir makine öğrenmesi yarışması kapsamında yayımlanmıştır. Bu projede yarışmaya katılım veya yarışma sıralamasında yer alma amacı bulunmamaktadır. Veri seti, BYM447 Makine Öğrenmesi dersi kapsamında akademik bir sınıflandırma problemi üzerinde çalışmak, farklı makine öğrenmesi yöntemlerini karşılaştırmak ve model performanslarını değerlendirmek amacıyla kullanılmıştır.

Çalışmada yalnızca `<span>application_train.csv</span>` ve `<span>HomeCredit_columns_description.csv</span>` dosyalarından yararlanılmıştır.

## Proje Yapısı

```text
HomeCredit-Default-Risk/
│
├── data/
│   └── README.md
│
├── notebooks/
│   └── home_credit_analysis.ipynb
│
├── outputs/
│   └── figures/
│
├── report/
│
├── requirements.txt
├── .gitignore
└── README.md
```

`data/` klasöründe bulunması gereken CSV dosyaları Kaggle üzerinden indirilmelidir.

## Kullanılan Teknolojiler

- Python 3.11.8
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Uygulanan Yöntemler

Proje kapsamında aşağıdaki çalışmalar gerçekleştirilmiştir:

- Keşifsel veri analizi (EDA)
- Eksik değer ve aykırı değer analizi
- Sayısal ve kategorik değişkenlerin incelenmesi
- Veri ön işleme ve özellik dönüştürme
- Eğitim ve test verilerinin ayrılması
- Baseline model oluşturulması
- Logistic Regression
- Decision Tree
- Random Forest
- HistGradientBoosting
- K-Nearest Neighbors
- Çapraz doğrulama ve hiperparametre optimizasyonu
- Sınıflandırma eşik değerinin optimizasyonu
- Ablation analizi
- Öğrenme eğrisi ve doğrulama eğrisi
- Confusion Matrix ve hata analizi

## Model Performansı

Son model olarak Logistic Regression seçilmiştir.

Modelin nihai değerlendirmesinde, çapraz doğrulama ve eşik analizi sonucunda **0.65 karar eşiği** kullanılmıştır.

Test kümesindeki sonuçlar:

| Metrik    | Sonuç |
| --------- | -----: |
| Accuracy  | 0.8355 |
| Precision | 0.2265 |
| Recall    | 0.4298 |
| F1-score  | 0.2967 |
| ROC-AUC   | 0.7487 |
| PR-AUC    | 0.2283 |

Sınıf dengesizliği nedeniyle model değerlendirmesinde yalnızca doğruluk oranı kullanılmamış; Precision, Recall, F1-score ve ROC-AUC gibi metrikler de dikkate alınmıştır.

## Kurulum ve Çalıştırma

Projeyi iki farklı şekilde çalıştırabilirsiniz.

### Yöntem 1: GitHub deposunu indirerek çalıştırma

1. GitHub deposunu ZIP olarak indirin veya aşağıdaki komutla klonlayın:

```bash
git clone https://github.com/Sevval-Demir/HomeCredit-Default-Risk.git
```

2. Proje klasörüne geçin:

```bash
cd HomeCredit-Default-Risk
```

3. Kaggle üzerinden gerekli iki CSV dosyasını indirin.
4. İndirdiğiniz dosyaları proje içerisindeki `data/` klasörüne yerleştirin.
5. Sanal ortam oluşturun:

```bash
python -m venv .venv
```

6. Sanal ortamı etkinleştirin.

Windows:

```bash
.venv\Scripts\activate
```

Linux / macOS:

```bash
source .venv/bin/activate
```

7. Gerekli kütüphaneleri yükleyin:

```bash
python -m pip install -r requirements.txt
```

8. Notebook'u açın:

```bash
jupyter notebook
```

`notebooks/home_credit_analysis.ipynb` dosyasını açarak hücreleri sırasıyla çalıştırın.

### Yöntem 2: Yalnızca Jupyter Notebook dosyasını indirerek çalıştırma

1. `notebooks/home_credit_analysis.ipynb` dosyasını indirin.
2. Kaggle üzerinden aşağıdaki iki CSV dosyasını indirin:
   - `application_train.csv`
   - `HomeCredit_columns_description.csv`
3. İki CSV dosyasını notebook ile aynı klasöre yerleştirin.
4. Gerekli Python kütüphanelerinin kurulu olduğundan emin olun.
5. Notebook'u açarak hücreleri sırasıyla çalıştırın.

Notebook, veri dosyalarının bulunduğu konumu otomatik olarak kontrol eder. Dosyalar bulunamadığında gerekli dosya adlarını ve kontrol edilen klasörleri belirten bir hata mesajı verir.

## Yeniden Üretilebilirlik

- Eğitim ve test ayrımında `random_state=42` kullanılmıştır.
- Çapraz doğrulama süreçlerinde stratified bölme tercih edilmiştir.
- Veri ön işleme adımları Pipeline ve ColumnTransformer yapılarıyla uygulanmıştır.
- Test verisi, model seçimi ve optimizasyon süreçlerinden ayrı tutulmuştur.

Analiz sonuçlarının yeniden üretilebilmesi için gerekli veri dosyalarının belirtilen konumlara yerleştirilmesi ve notebook hücrelerinin sırasıyla çalıştırılması gerekir.

## Akademik Kapsam

Bu çalışma, BYM447 Makine Öğrenmesi dersi kapsamında bireysel dönem projesi olarak hazırlanmıştır.

## Veri Kaynağı

Home Credit Default Risk Competition – Kaggle

https://www.kaggle.com/competitions/home-credit-default-risk/data
