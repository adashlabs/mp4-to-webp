![adash labs MP4 to WebP Converter ekran görüntüsü](assets/adash-labs-mp4-to-webp-converter.png)

# adash labs MP4 to WebP Converter

adash labs MP4 to WebP Converter, videoları sunucuya yüklemeden doğrudan tarayıcıda ayrı WebP karelerine dönüştüren açık kaynak bir Vue.js uygulamasıdır.

## Özellikler

- Sürükle-bırak veya dosya seçerek video ekleme
- Saniyedeki kare sayısını (FPS) ayarlama
- WebP kalite ve görsel genişliği ayarları
- Sıralı dosya adları (`video-01.webp`, `video-02.webp`, ...)
- Oluşturulan kareleri tek tek önizleme ve indirme
- Tüm kareleri tek tıkla ZIP olarak indirme
- Tamamen yerel çalışma; video hiçbir sunucuya gönderilmez
- Mobil uyumlu, erişilebilir arayüz

## Yerelde çalıştırma

Node.js 20.19+ veya 22.12+ gereklidir.

```bash
npm install
npm run dev
```

Terminalde gösterilen yerel adresi tarayıcıda açın.

## Üretim paketi

```bash
npm run build
npm run preview
```

Hazır dosyalar `dist` klasöründe oluşturulur. Bu klasörü herhangi bir statik web sunucusunda yayınlayabilirsiniz.

## Nasıl çalışır?

Video, tarayıcının yerel video çözücüsüyle okunur. Seçilen FPS değerine göre ilgili zamanlara gidilir, kareler Canvas üzerinde çizilir ve WebP olarak kodlanır. ZIP paketi de tarayıcının içinde oluşturulur. Hiçbir medya dosyası ağa yüklenmez.

Örnek: 10 saniyelik bir videoda 10 FPS seçildiğinde 100 ayrı WebP dosyası üretilir.

## Tarayıcı desteği

Güncel Chrome, Edge ve Firefox önerilir. Video format desteği tarayıcıya göre değişir; en geniş uyumluluk için H.264 kodlu MP4 kullanın.

## Katkı

Issue ve pull request'ler memnuniyetle karşılanır. Büyük bir değişiklik önermeden önce yaklaşımı konuşmak için bir issue açabilirsiniz.

## Lisans

[MIT](LICENSE)
