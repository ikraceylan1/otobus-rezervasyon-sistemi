#  Otobüs Rezervasyon Sistemi (C Programlama)

Marmara Üniversitesi Bilgisayar Programcılığı bölümü için geliştirdiğim bu proje, temel C programlama prensiplerini kullanarak çalışan bir otobüs bilet otomasyonudur.

##  Projenin Amacı

Bu çalışma; dinamik veri yönetimi, dosya işlemleri ve algoritmik düşünme becerilerini pekiştirmek amacıyla tasarlanmıştır. Program, kullanıcıların terminal üzerinden koltuk seçimi yapabilmesine ve bu verilerin kalıcı olarak saklanmasına olanak tanır.

##  Kullanılan Teknolojiler ve Yapılar

- **Dil:** C
- **Veri Depolama:** Kayıtların `rezervasyon_verileri.txt` dosyası üzerinde kalıcı olarak tutulması
- **Modüler Yapı:** Fonksiyonların ve tanımlamaların `.h` (header) dosyalarıyla organize edilmesi
- **Algoritmalar:** Koltuk doluluk kontrolü, yolcu kayıt ve veri sorgulama mantığı

##  Öne Çıkan Özellikler

- İnteraktif menü üzerinden otobüs seferlerini ve koltuk şemasını görüntüleme
- Boş koltuklar için yeni yolcu kaydı oluşturma
- Mevcut rezervasyonları dosya tabanlı sistem üzerinden otomatik güncelleme
- Hatalı veri girişlerini engelleyen kontrol mekanizmaları

##  Dosya Yapısı

| Dosya | Açıklama |
|---|---|
| `mainim2.c` | Programın ana döngüsü ve temel mantığı |
| `otobus_rezervasyon.h` | Gerekli kütüphaneler ve fonksiyon prototipleri |
| `rezervasyon_verileri.txt` | Verilerin kalıcı olarak saklandığı veri deposu |
| `PROJE RAPORU.pdf` | Projenin teknik detaylarını ve akış diyagramını içeren doküman |
