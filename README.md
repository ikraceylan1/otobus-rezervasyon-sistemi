# Otobüs rezervasyon sistemi

C ile yazdığım bu terminal uygulamasında bir sefer seçip boş bir koltuğa yolcu kaydedebilir, rezervasyonları listeleyebilir ve iptal edebilirsiniz. Programı kapatıp açtığınızda koltukların doluluk bilgisi korunur.

## Derleme

GCC kurulu bir bilgisayarda depoyu indirin ve proje klasöründe terminal açın.

```bash
gcc -std=c11 -Wall -Wextra mainim2.c -o rezervasyon
```

Windows PowerShell'de `.\rezervasyon.exe`, Linux'ta `./rezervasyon` çalıştırın.

## Kısa bir deneme

1. **1** ile seferlere, **2** ile seçtiğiniz seferin koltuklarına bakın.
2. **3** ile boş bir koltuk seçip örnek bir isim ve telefon girin.
3. **0** ile çıkın. Aynı klasörden tekrar başlatıp **5** ile kaydı kontrol edin.
4. **4** ile rezervasyon numarasını girerek kaydı iptal edin.

[Program](mainim2.c) sefer ve rezervasyon bilgilerini dizilerde tutuyor. [Başlık dosyası](otobus_rezervasyon.h) fonksiyon bildirimlerini içeriyor. Kayıtlar çalışma dizinindeki `rezervasyon_verileri.txt` dosyasına düz metin olarak yazılıyor. Denemelerde gerçek yolcu bilgisi kullanmayın.
