# Finansal Oran Analiz Aracı (Masaüstü Uygulaması)

Temel bilanço ve gelir tablosu kalemlerinden **likidite**, **kârlılık** ve **faaliyet (devir hızı)** oranlarını hesaplayan, eşik değerlere göre renklendirerek yorumlayan, grafikler oluşturan ve sonuçları **Word (`.docx`)** ile **Excel uyumlu CSV** formatında dışa aktarabilen Python/Tkinter masaüstü uygulamasıdır.

---

## Özellikler

- **Kullanıcı Dostu Arayüz (Tkinter):** Üst KPI özet kartları, sol veri giriş paneli ve 4 sekmeli (*Analiz Sonuçları, Grafik Görünümü, Rapor Önizleme, Formül & Eşik Rehberi*) modern masaüstü tasarımı.
- **Akıllı Veri Doğrulama:** Nokta (`.`) ve virgül (`,`) ondalık ayırıcılarını destekler; negatif olmaması gereken kalemleri ve bilanço mantık tutarlılığını (ör. *Stoklar > Dönen Varlıklar* veya *Toplam Varlıklar < Dönen Varlıklar*) otomatik kontrol eder.
- **Otomatik Yorumlama ve Renklendirme:** Her oranı genel kabul görmüş finansal eşik değerlere göre sınıflandırır (`ÇOK İYİ`, `İYİ`, `DİKKAT`, `YÜKSEK`, `RİSKLİ`) ve şirketin **Genel Finansal Durumu** hakkında özet değerlendirme üretir.
- **Görsel Analiz (Grafikler):** Likidite, kârlılık ve devir hızı oranlarını üçlü sütun grafiği halinde uygulama içinde gösterir.
- **Profesyonel Raporlama:**
  - **Word (`.docx`):** Kapak başlık bandı, KPI özet kartları, girilen veri tablosu, renkli oran analiz tablosu, faaliyet süreleri ve yüksek çözünürlüklü gömülü grafikler içerir.
  - **CSV (Excel Uyumlu):** Türkçe karakter ve Excel sütun uyumluluğu için `UTF-8-SIG` kodlaması ve noktalı virgül (`;`) ayırıcısı ile kaydedilir.
- **Hızlı Demo Modu:** Tek tıkla örnek şirket verilerini (*Anadolu Teknoloji ve Sanayi A.Ş.*) yükleyip analiz etme imkânı sunar.

---

## Gereksinimler ve Kurulum

Uygulama **Python 3.8+** ile çalışır. Arayüz için kullanılan `tkinter` standart kütüphane ile hazır gelir.

### 1. Opsiyonel Kütüphanelerin Kurulumu

Grafik çizimi ve Word (`.docx`) raporu oluşturma özellikleri için aşağıdaki paketleri kurabilirsiniz:

```bash
pip install python-docx matplotlib
```

> **Not:** Bu kütüphaneler kurulu olmasa bile uygulamanın tüm hesaplama, yorumlama, metin önizleme ve CSV dışa aktarma özellikleri sorunsuz çalışır.

### 2. Uygulamayı Çalıştırma

```bash
python finansal_oran_analizi_bilanco.py
```

---

## Hesaplanan Oranlar ve Formüller

| Kategori | Finansal Oran | Formül | Referans Eşik |
| :--- | :--- | :--- | :--- |
| **Likidite** | Cari Oran | $\frac{\text{Dönen Varlıklar}}{\text{Kısa Vadeli Yükümlülükler}}$ | $1.50 - 2.50$ |
| **Likidite** | Asit-Test (Likidite) Oranı | $\frac{\text{Dönen Varlıklar} - \text{Stoklar}}{\text{Kısa Vadeli Yükümlülükler}}$ | $\ge 1.00$ |
| **Likidite** | Nakit Oranı | $\frac{\text{Nakit ve Benzerleri}}{\text{Kısa Vadeli Yükümlülükler}}$ | $0.20 - 0.50$ |
| **Kârlılık** | ROA (Aktif Kârlılığı) | $\left(\frac{\text{Net Dönem Kârı}}{\text{Toplam Varlıklar}}\right) \times 100$ | $\ge \%5$ |
| **Kârlılık** | ROE (Özkaynak Kârlılığı) | $\left(\frac{\text{Net Dönem Kârı}}{\text{Özkaynaklar}}\right) \times 100$ | $\ge \%15$ |
| **Kârlılık** | Net Kâr Marjı | $\left(\frac{\text{Net Dönem Kârı}}{\text{Net Satışlar}}\right) \times 100$ | $\ge \%5$ |
| **Faaliyet / Devir** | Stok Devir Hızı | $\frac{\text{Satışların Maliyeti}}{\text{Stoklar}}$ | $3\text{x} - 8\text{x}$ |
| **Faaliyet / Devir** | Alacak Devir Hızı | $\frac{\text{Net Satışlar}}{\text{Ticari Alacaklar}}$ | $4\text{x} - 10\text{x}$ |
| **Faaliyet / Devir** | Aktif Devir Hızı | $\frac{\text{Net Satışlar}}{\text{Toplam Varlıklar}}$ | $0.50\text{x} - 1.50\text{x}$ |
| **Faaliyet / Devir** | Özkaynak Devir Hızı | $\frac{\text{Net Satışlar}}{\text{Özkaynaklar}}$ | $1.00\text{x} - 3.00\text{x}$ |

### Ek Faaliyet Süre Göstergeleri
- **Ortalama Stokta Kalma Süresi (OSTS):** $\frac{365}{\text{Stok Devir Hızı}}$
- **Ortalama Tahsilat Süresi (OTS):** $\frac{365}{\text{Alacak Devir Hızı}}$

---

## Kullanım Adımları

1. Uygulamayı başlatın.
2. Sol paneldeki **Şirket Bilgileri**, **Bilanço Kalemleri (TL)** ve **Gelir Tablosu Kalemleri (TL)** alanlarını doldurun (veya hızlı test için **Örnek Veri Yükle** butonuna tıklayın).
3. **Analiz Et ve Yorumla** butonuna basın (veya herhangi bir giriş alanındayken `Enter` tuşuna basın).
4. Sağ paneldeki sekmelerden sonuç tablosunu, grafikleri ve metin raporunu inceleyin.
5. Sonuçları kaydetmek için **Word (.docx) Raporu Kaydet** veya **CSV (Excel) Kaydet** butonlarını kullanın.

---

## Kod Mimarisi

Tek dosya (`finansal_oran_analizi_bilanco.py`) halinde modüler olarak yapılandırılmıştır:

1. **Veri Doğrulama ve Dönüştürme:** Sayısal dönüşüm, bilanço tutarlılık kontrolleri ve örnek veri üretimi.
2. **Hesaplama ve Yorumlama Motoru:** Güvenli bölme (`ZeroDivisionError` koruması), oran hesaplamaları, eşik değer yorumları ve genel sağlık puanlaması.
3. **Grafik ve Raporlama:** `matplotlib` figür oluşturma, `python-docx` ile biçimlendirilmiş Word belgesi ve `csv` dışa aktarımı.
4. **Tkinter Masaüstü Arayüzü (`FinansalOranUygulamasi`):** Tüm pencere, sekme, tablo ve kullanıcı etkileşim yönetimi.

---

## Yasal / Akademik Not

Bu uygulama eğitim ve analiz amaçlı geliştirilmiştir. Raporda kullanılan eşik değerler genel finans literatürü referans alınarak belirlenmiştir; gerçek yatırım veya yönetim kararları öncesinde ilgili sektör ortalamaları ve geçmiş dönem trendleriyle karşılaştırma yapılması önerilir.