# Online Kütüphane Yönetim Sistemi

Java Swing tabanlı masaüstü **Online Kütüphane Yönetim Sistemi** uygulamasıdır. Öğrenci ve kitap kayıtlarının yönetilmesini, kitap ödünç verme/iade işlemlerinin takip edilmesini ve günlük işlem raporlarının görüntülenip UTF-8 `.txt` dosyası olarak kaydedilmesini sağlar[cite: 1, 2, 3, 4, 5, 6, 7, 8].

## Özellikler

* **Ana Ekran ve Anlık İstatistikler:** Toplam öğrenci, toplam kitap ve ödünçteki kitap sayılarını kartlar halinde gösterir; alt modüllere erişim sunar ve çıkış onayı ister[cite: 1].
* **Öğrenci İşlemleri:** Öğrenci numarası, ad ve soyad bilgileriyle öğrenci ekleme, tablodan seçerek veya numara girerek silme ve listeleme işlemleri yapar. İade edilmemiş kitabı bulunan öğrencilerin silinmesini engeller[cite: 6, 7].
* **Kitap İşlemleri:** Kitap numarası, kitap adı, yazar ve yayınevi bilgileriyle kitap ekleme, silme ve listeleme işlemleri yapar. Varsayılan durumu `"Rafta"` olarak atar ve `"Ödünçte"` durumundaki kitapların silinmesine izin vermez[cite: 2, 3].
* **Ödünç İşlemleri:** Kayıtlı öğrenci ve kitap numaralarıyla ödünç verme (varsayılan alış tarihi bugün, teslim tarihi +14 gün `gg.aa.yyyy` formatında) ve iade alma işlemlerini yönetir; kitap durumunu `"Ödünçte"` ve `"Rafta"` olarak günceller[cite: 1, 4, 5].
* **Günlük Raporlar:** Yapılan işlemleri tarih ve saat (`[dd.MM.yyyy] [HH:mm:ss]`) bilgisiyle kaydeder, tarih (`dd.MM.yyyy`) filtresine göre listeler ve `JFileChooser` aracılığıyla UTF-8 metin dosyası (`gunluk_rapor_gg-aa-yyyy.txt`) olarak kaydetmeyi sağlar.

## Proje Yapısı

Tüm sınıflar `kutuphane` paketinde yer alır[cite: 1, 2, 3, 4, 5, 6, 7, 8]:

* `AnaEkran.java`: Uygulamanın giriş noktası (`main`), ana menü, özet istatistikler ve bellek içi merkezi veri koleksiyonları (`ogrenciler`, `kitaplar`, `oduncler`, `islemKayitlari`)[cite: 1].
* `Ogrenci.java`: Öğrenci model sınıfı (`ogrenciNo`, `ad`, `soyad`, `getTamAd()`)[cite: 6].
* `OgrenciEkrani.java`: Öğrenci ekleme, silme ve tablo listeleme penceresi[cite: 7].
* `Kitap.java`: Kitap model sınıfı (`kitapNo`, `kitapAdi`, `yazar`, `yayinevi`, `durum`)[cite: 2].
* `KitapEkrani.java`: Kitap ekleme, silme ve tablo listeleme penceresi[cite: 3].
* `Odunc.java`: Ödünç alma ve iade kayıt modeli (`ogrenciNo`, `ogrenciAdi`, `kitapNo`, `kitapAdi`, `alisTarihi`, `teslimTarihi`, `durum`)[cite: 4].
* `OduncEkrani.java`: Kitap ödünç verme, iade etme ve ödünç geçmişi penceresi[cite: 5].
* `RaporEkrani.java`: Günlük işlem kayıtlarını filtreleme ve dosyaya aktarma penceresi[cite: 8].

## Kurulum ve Çalıştırma

1. Tüm `.java` dosyalarını `kutuphane/` dizini altına yerleştirin[cite: 1, 2, 3, 4, 5, 6, 7, 8].
2. Proje kök dizininden (yani `kutuphane` klasörünün bulunduğu dizinden) derleyin ve çalıştırın:

```bash
javac -encoding UTF-8 kutuphane/*.java
java kutuphane.AnaEkran
