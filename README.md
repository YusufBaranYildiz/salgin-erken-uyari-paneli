# Salgın Erken Uyarı Paneli

Bölgesel vaka serilerini hareketli ortalama, z-skoru ve haftalık değişim üzerinden izleyen etkileşimli bir erken uyarı panosu. Uygulama sentetik gösterim verisiyle doğrudan açılır. Kullanıcı kendi CSV dosyasını yükleyerek bölge ve tarih filtrelerini, alarm eşiklerini ve kısa vadeli trend tahminini aynı akışta çalıştırabilir.

![Salgın erken uyarı paneli](screenshots/outbreak-dashboard.jpg)

## Özellikler

- 6 bölge ve 365 günlük sentetik gösterim verisi
- CSV yükleme ve zorunlu sütun doğrulaması
- Bölge, tarih aralığı, hareketli ortalama, baz periyodu ve tahmin ufku seçimi
- Vaka hareketi grafiği, güncel bölge sinyalleri ve risk sınıfı özeti
- Ayarlanabilir düşük, orta ve yüksek alarm eşikleri
- Son 60 günün doğrusal eğilimine dayanan kısa vadeli trend tahmini
- Filtrelenmiş veriyi UTF-8 CSV olarak indirme

## Hugging Face Bağlantıları

| Kaynak | Bağlantı | İçerik |
| --- | --- | --- |
| Proje vitrini | [salgin-erken-uyari-paneli](https://huggingface.co/spaces/YusufBaranYildiz/salgin-erken-uyari-paneli) | Halk sağlığı bülteni estetiğindeki statik vitrin |
| Model arşivi | [salgin-erken-uyari-paneli-model](https://huggingface.co/YusufBaranYildiz/salgin-erken-uyari-paneli-model) | `outbreak_risk_model.pkl` ve `outbreak_lstm_model.h5` notebook çıktıları |

Space üzerindeki sayfa statik proje vitrinidir. Panelin canlı hesaplamaları hareketli ortalama, z-skoru ve doğrusal eğilim üzerine kuruludur; notebooklardaki eğitilmiş model dosyaları ayrı model deposunda arşivlenir.

## Risk Hesabı

Her bölge için günlük vaka sayısının hareketli ortalaması, geçmiş baz döneme göre z-skoru ve yedi günlük yüzde değişimi hesaplanır. Varsayılan eşiklerde z-skoru yüksek eşiği aştığında veya haftalık artış `%50` seviyesine ulaştığında bölge `Yüksek` risk grubuna girer. Daha düşük eşiklerde `Orta` ve `İzle` grupları oluşur.

## Kurulum ve Çalıştırma

```powershell
python -m pip install -r requirements.txt
streamlit run app.py
```

## CSV Biçimi

Yüklenen dosyada aşağıdaki sütunlar bulunmalıdır.

| Sütun | Zorunlu | Açıklama |
| --- | --- | --- |
| `date` | Evet | ISO tarih biçiminde günlük gözlem tarihi |
| `region` | Evet | Bölge veya il adı |
| `cases` | Evet | Günlük vaka sayısı |
| `population` | Hayır | Bölge nüfusu |

Sütun adları büyük küçük harfe duyarsız okunur. Boş veya sayısal olarak çözülemeyen tarih ve vaka satırları analiz öncesinde çıkarılır.

## Analiz Notebookları

| Notebook | İçerik |
| --- | --- |
| [notebooks/outbreak-erken-uyari-analizi.ipynb](notebooks/outbreak-erken-uyari-analizi.ipynb) | JHU vaka serileri, arama trendleri, haber metinleri, sınıflandırma modelleri, LSTM tahmini ve erken uyarı sinyali analizi |
| [notebooks/saglik-sinyalleri-veri-hazirligi.ipynb](notebooks/saglik-sinyalleri-veri-hazirligi.ipynb) | `disease.sh`, Google Trends, Hugging Face metin verisi ve ülke bazlı veri hazırlama akışı |

Notebooklardaki analiz John Hopkins CSSE vaka verileri, Google Trends arama ilgileri ve haber akışını birleştirir. Çalışmada arama ve haber sinyallerinin resmi vaka artışlarından yaklaşık 12 gün önce yükseldiği raporlanır. Veri dosyaları ve eğitilmiş model çıktıları GitHub deposuna eklenmedi; model çıktıları [Hugging Face model arşivinde](https://huggingface.co/YusufBaranYildiz/salgin-erken-uyari-paneli-model) tutulur.

Notebook bağımlılıklarını ayrı kurmak için aşağıdaki komut kullanılabilir.

```powershell
python -m pip install -r requirements-notebooks.txt
jupyter notebook
```

## Proje Yapısı

| Dosya | Açıklama |
| --- | --- |
| [app.py](app.py) | Streamlit erken uyarı paneli |
| [notebooks/outbreak-erken-uyari-analizi.ipynb](notebooks/outbreak-erken-uyari-analizi.ipynb) | Erken uyarı modelleme ve değerlendirme akışı |
| [notebooks/saglik-sinyalleri-veri-hazirligi.ipynb](notebooks/saglik-sinyalleri-veri-hazirligi.ipynb) | Sağlık sinyali verilerini hazırlama |
| [assets/outbreak_city.webp](assets/outbreak_city.webp) | Panel başlığındaki şehir fotoğrafı |
| [screenshots/outbreak-dashboard.jpg](screenshots/outbreak-dashboard.jpg) | Uygulama ekran görüntüsü |
| [CREDITS.md](CREDITS.md) | Görsel kaynağı ve lisans bilgisi |
