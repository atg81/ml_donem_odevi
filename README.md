# Makine Öğrenmesi Dönem Ödevi

Bu proje, Makine Öğrenmesi dersi kapsamında hazırlanan **Sınıflandırma (Classification)**, **Regresyon (Regression)** ve **Kümeleme (Clustering)** uygulamalarını içermektedir.

---

## 📁 Proje Yapısı ve İçerik

Proje 3 ana bölümden oluşmaktadır:

### 1. 📊 Sınıflandırma (`1_classification/`)
* **Veri Seti:** `Customer-Churn-Records.csv` (Müşteri Terk Analizi)
* **Notebook:** `siniflandirma.ipynb`
* **Açıklama:** Müşterilerin banka/hizmet ayrılma (churn) durumlarını tahmin etmeye yönelik sınıflandırma modelleri (Logistic Regression, Random Forest, SVM vb.) eğitilmiş ve başarı metrikleri karşılaştırılmıştır.

### 2. 📈 Regresyon (`2_regression/`)
* **Veri Seti:** `Clean_Dataset.csv` (Uçak Bileti Fiyatları)
* **Notebook:** `regresyon.ipynb`
* **Açıklama:** Uçuş özelliklerine (uçuş süresi, havayolu şirketi, aktarma sayısı, kalkış/varış zamanı vb.) bağlı olarak bilet fiyatlarını tahmin eden regresyon modelleri kurulmuştur.

### 3. 🎯 Kümeleme (`3_clustering/`)
* **Veri Seti:** `CC GENERAL.csv` (Kredi Kartı Müşteri Verileri)
* **Notebook:** `kümeleme.ipynb`
* **Açıklama:** Kredi kartı kullanıcılarının harcama ve ödeme alışkanlıklarına göre segmentlere ayrılması (K-Means, Hiyerarşik Kümeleme vb.) hedeflenmiştir.

---

## 🛠️ Gereksinimler ve Kurulum

Projedeki Jupyter Notebook'ları çalıştırabilmek için aşağıdaki Python kütüphaneleri gereklidir:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## 🚀 Kullanım

1. Repoyu klonlayın veya indirin.
2. İlgili konunun klasörüne gidin (`1_classification`, `2_regression` veya `3_clustering`).
3. `.ipynb` uzantılı Jupyter Notebook dosyasını açıp hücreleri sırayla çalıştırın.
