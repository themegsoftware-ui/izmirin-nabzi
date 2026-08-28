Sen kıdemli bir yazılım mimarı, full-stack geliştirici, veri mühendisi, UI/UX tasarımcısı ve açık veri platformları uzmanısın.

Ben **“İzmir'in Nabzı”** adında büyük çaplı bir şehir veri platformu geliştirmek istiyorum.

## PROJENİN AMACI

İzmir iliyle ilgili kamuya açık, lisans açısından kullanılmasına izin verilen ve erişilebilir tüm verileri tek bir modern platformda toplamak, standartlaştırmak, analiz etmek ve vatandaşın kolayca anlayabileceği şekilde görselleştirmek istiyorum.

Bu uygulama bir **“İzmir Dijital Şehir Atlası + Canlı Veri Merkezi + Veri Analiz Platformu”** olacak.

Önemli:
Uygulama hiçbir kamu sistemine izinsiz erişmeyecek, hiçbir sisteme müdahale etmeyecek, trafik ışıkları, kameralar, enerji sistemleri, ulaşım sistemleri veya başka kritik altyapıları kontrol etmeye çalışmayacak. Yalnızca kamuya açık veya resmi API/servisler üzerinden erişim izni bulunan verileri okuyacak ve analiz edecek.

---

# 1. VERİ KAYNAKLARI

Öncelikli kaynak:

İzmir Açık Veri Portalı:
https://acikveri.bizizmir.com/

Bunun yanında resmi ve izinli kaynakları da araştır:

* İzmir Büyükşehir Belediyesi
* İzmir Açık Veri Portalı
* Data İzmir
* İZSU
* ESHOT
* İzmir Metro
* İZDENİZ
* İZUM
* İzmir İtfaiyesi
* İzmir İl Sağlık Müdürlüğü
* TÜİK
* AFAD
* Meteoroloji Genel Müdürlüğü
* Çevre, Şehircilik ve İklim Değişikliği Bakanlığı
* diğer resmi kurum ve açık veri kaynakları

Her veri setinin:

* kaynak kurumu
* kaynak URL'si
* API URL'si
* veri formatı
* lisansı
* güncelleme sıklığı
* son güncelleme zamanı
* veri kapsamı
* güvenilirlik durumu

veritabanında tutulmalı.

---

# 2. VERİ KATEGORİLERİ

Sistemi mümkün olduğunca kapsamlı tasarla.

### Ulaşım

* Metro
* Tramvay
* ESHOT
* İZDENİZ
* İZUM
* toplu ulaşım
* yolcu sayıları
* seferler
* duraklar
* trafik verileri
* yol çalışmaları
* kapalı yollar
* bisiklet yolları
* bisiklet istasyonları
* otoparklar
* araç sayıları
* kaza verileri
* arızalı araç verileri
* ulaşım enerji tüketimi

### Çevre

* hava kalitesi
* sıcaklık
* yağış
* rüzgar
* gürültü
* deniz suyu
* su kalitesi
* atık
* geri dönüşüm
* karbon emisyonları
* yeşil alanlar
* parklar
* ağaçlandırma

### Su

* baraj doluluk oranları
* su tüketimi
* su üretimi
* su kaynakları
* arıtma tesisleri
* İZSU verileri
* altyapı çalışmaları

### Hayvanlar

* sokak hayvanları
* muayene edilen hayvanlar
* tedavi edilen hayvanlar
* sahiplendirilen hayvanlar
* hayvan bakım merkezleri
* mama dağıtımı
* veterinerlik hizmetleri

### Ekonomi

* İZMAR ürünleri
* İZMAR fiyatları
* fiyat değişimleri
* hal fiyatları
* sebze fiyatları
* meyve fiyatları
* balık fiyatları
* tarımsal destekler
* ekonomik göstergeler

### Nüfus ve toplum

* nüfus
* ilçe nüfusları
* yaş grupları
* nüfus değişimi
* göç verileri
* hane verileri
* sosyal hizmetler

Kişisel verileri göstermeden ve KVKK'ya uygun şekilde çalış.

### Şehir ve altyapı

* yol isimleri
* değişen sokak isimleri
* yeni yollar
* yol bakım çalışmaları
* altyapı çalışmaları
* kamu binaları
* tesisler
* parklar
* spor alanları
* kültür merkezleri

### Enerji

* metro enerji tüketimi
* tramvay enerji tüketimi
* belediye enerji tüketimi
* yenilenebilir enerji
* elektrik üretimi
* enerji tasarrufu

### Sağlık

Yalnızca anonim ve kamuya açık toplu istatistikleri kullan:

* sağlık tesisleri
* sağlık hizmetleri
* toplu sağlık istatistikleri
* bölgesel göstergeler

### Afet

* deprem
* meteorolojik olaylar
* sel
* yangın
* afet toplanma alanları
* risk bölgeleri
* afet istatistikleri

---

# 3. ANA EKRAN

Ana ekran klasik bir tablo olmayacak.

Tam ekran modern bir **“İzmir Canlı Şehir Dashboard'u”** olacak.

Örneğin:

İZMİR'İN NABZI

🟢 Ulaşım
🟢 Hava Kalitesi
🟢 Su Durumu
🟢 Trafik
🟢 Enerji
🟢 Çevre
🟢 Şehir Hizmetleri

Her göstergenin yanında:

* mevcut değer
* önceki değer
* değişim yüzdesi
* son güncelleme zamanı
* veri kaynağı

göster.

---

# 4. İNTERAKTİF İZMİR HARİTASI

Uygulamanın en önemli bölümlerinden biri olacak.

İzmir'in interaktif haritasını oluştur.

Kullanıcı:

* ilçe seçebilmeli
* mahalle seçebilmeli
* veri katmanı açıp kapatabilmeli
* ulaşım katmanını açabilmeli
* çevre katmanını açabilmeli
* su katmanını açabilmeli
* tesisleri görebilmeli
* yolları görebilmeli
* afet alanlarını görebilmeli

Harita mümkün olduğunca performanslı çalışmalı.

---

# 5. GRAFİK SİSTEMİ

Her veri setini mümkün olduğunda otomatik olarak uygun grafik tipine dönüştür.

Örneğin:

* zaman serisi → çizgi grafik
* ilçe karşılaştırması → bar grafik
* oran → donut/pie
* konum verisi → harita
* değişim → trend grafiği
* çok boyutlu veri → uygun interaktif grafik

Kullanıcı tarih aralığı seçebilmeli:

2020 → 2021 → 2022 → 2023 → 2024 → 2025 → 2026

---

# 6. VERİ ARAMA MOTORU

Çok güçlü bir arama sistemi oluştur.

Kullanıcı:

“İzmir'de araç sayısı”

“Bornova nüfusu”

“baraj doluluk”

“metro enerji tüketimi”

“İZMAR fiyatları”

gibi doğal ifadeler yazabilmeli.

Sistem ilgili veri setlerini bulmalı.

---

# 7. VERİ SETİ SAYFASI

Her veri setinin kendine ait detay sayfası olsun.

Şunları göster:

* veri seti adı
* açıklama
* kurum
* kaynak
* lisans
* güncelleme tarihi
* veri formatı
* kayıt sayısı
* zaman aralığı
* interaktif grafik
* harita
* tablo
* veri indirme seçeneği

---

# 8. VERİ DEĞİŞİM TAKİBİ

Sistemin önemli bir özelliği:

Bir veri değiştiğinde bunu tespit et.

Örneğin:

“İZMAR ürününün fiyatı değişti.”

“Baraj doluluk oranı %X değişti.”

“Bir ulaşım verisi güncellendi.”

“Yeni veri seti eklendi.”

Bunları kullanıcıya değişim geçmişi olarak göster.

---

# 9. OTOMATİK VERİ GÜNCELLEME

API destekleyen kaynakları otomatik güncelle.

CSV/XLSX kaynaklarını da uygun şekilde kontrol et.

Her veri kaynağı için ayrı güncelleme politikası oluştur.

Örneğin:

* gerçek zamanlı API → mümkün olduğunca sık
* günlük veri → günde bir
* haftalık veri → haftada bir
* aylık veri → ayda bir

Kaynak erişilemiyorsa uygulama çökmemeli.

Eski veriyi koru ve:

“Kaynak şu anda güncellenemiyor.”

şeklinde açıkça belirt.

---

# 10. VERİ KALİTESİ

Verileri doğrudan kullanıcıya göstermeden önce:

* boş değer
* hatalı tarih
* tekrar eden kayıt
* yanlış veri tipi
* ani anormal değişim
* eksik kayıt

kontrolleri yap.

Veriyi değiştirmek yerine mümkün olduğunca ham veriyi koru ve yapılan dönüşümleri kaydet.

---

# 11. TEKNOLOJİ MİMARİSİ

Modern, ölçeklenebilir ve mümkün olduğunca açık kaynak teknolojiler kullan.

Önerilen mimari:

Backend:
Python + FastAPI

Database:
PostgreSQL

Cache:
Redis

Frontend:
React / Next.js

Harita:
MapLibre GL veya uygun açık kaynak harita teknolojisi

Grafikler:
ECharts / Recharts / uygun modern grafik kütüphanesi

Veri işleme:
Python + Pandas/Polars

Zamanlanmış işler:
Celery/APScheduler veya uygun çözüm

Docker ile çalıştırılabilir hale getir.

---

# 12. TASARIM

Tasarım kesinlikle eski tip belediye sitesi gibi görünmemeli.

2026 seviyesinde:

* modern
* profesyonel
* sade
* hızlı
* veri odaklı
* responsive
* mobil uyumlu
* dark/light mode
* animasyonları ölçülü
* erişilebilir
* güçlü tipografi

kullan.

Ana ekran bir **şehir kontrol paneli / dijital şehir merkezi** hissi vermeli.

Fakat tekrar vurguluyorum:

“Kontrol paneli” yalnızca VERİLERİ İZLEME ve ANALİZ ETME anlamında kullanılacak.

Gerçek şehir altyapısına komut gönderme veya müdahale etme özelliği oluşturma.

---

# 13. GÜVENİLİRLİK

Her veri kartında mutlaka:

Kaynak
Son güncelleme
Veri tarihi
Lisans

bilgilerini göster.

Kullanıcı verinin nereden geldiğini her zaman görebilmeli.

Kaynakta bulunmayan bilgileri uydurma.

---

# 14. YÖNETİM PANELİ

Sadece yetkili yönetici için:

* veri kaynakları
* veri setleri
* güncelleme durumları
* API durumları
* hata kayıtları
* veri kalitesi
* kullanıcı istatistikleri
* sistem durumu

görülebilsin.

---

# 15. PERFORMANS

Yüzlerce veri seti olduğunda sistem yavaşlamamalı.

Bu nedenle:

* lazy loading
* caching
* pagination
* indeksleme
* background jobs
* veri ön işleme
* API rate limit
* sorgu optimizasyonu

kullan.

---

# 16. ÖNEMLİ: ÖNCE ARAŞTIR

Kod yazmaya hemen başlama.

Önce İzmir Açık Veri Portalı'nı ve diğer resmi kaynakları analiz et.

Bana:

1. Bulduğun veri kaynaklarını
2. Veri setlerini
3. API'leri
4. CSV/XLSX kaynaklarını
5. Harita verilerini
6. Güncelleme sıklıklarını
7. Lisans bilgilerini
8. Teknik erişim yöntemlerini
9. Hangilerinin gerçekten otomatik alınabileceğini
10. Hangilerinin manuel entegrasyon gerektirdiğini

listele.

Sonra sistem mimarisini çıkar.

Daha sonra projeyi **küçük ve çalışır modüller halinde** geliştir.

Bana tek seferde binlerce satır karmaşık kod gönderme.

Her aşamada:

* dosya yapısı
* hangi dosyanın oluşturulacağı
* tam kod
* kurulum komutları
* çalıştırma komutları
* test yöntemi
* beklenen çıktı

ver.

Kod üretirken eksik veya sahte API URL'leri uydurma.

Gerçek API bulunamıyorsa bunu açıkça belirt ve mock veri kullanıyorsan bunun MOCK olduğunu açıkça yaz.

## SON HEDEF

Ortaya şu deneyimi çıkar:

**“İzmir hakkında bilmek istediğim her şeyi tek yerde görebiliyorum.”**

Uygulamayı açtığımda İzmir'in:

* ulaşımını
* çevresini
* suyunu
* enerjisini
* nüfusunu
* ekonomisini
* hayvan hizmetlerini
* altyapısını
* afet verilerini
* belediye hizmetlerini
* açık veri setlerini

tek bir modern sistem üzerinden keşfedebileyim.

Bu platformun adı:

# İZMİR'İN NABZI

Slogan:

**“İzmir'i verilerle keşfet.”**

Şimdi ilk olarak kod yazmadan **gerçek veri kaynaklarını ve mevcut açık veri altyapısını analiz et ve ayrıntılı proje planını çıkar.**
