# GÖLGE MOBILE PWA

## İçerik
- `index.html`: GÖLGE arayüzü
- `manifest.json`: Android PWA kurulum tanımı
- `service-worker.js`: Uygulama kabuğu önbelleği
- `icons/`: Uygulama ikonları

## Yerel test
1. Bu klasörü VS Code ile aç.
2. Live Server ile `index.html` dosyasını çalıştır.
3. Tarayıcı geliştirici araçlarında Application > Manifest ve Service Workers bölümlerini kontrol et.

## Android kurulumu
1. Dosyaları HTTPS destekleyen bir statik web barındırma alanına yükle; `index.html`, `manifest.json`, `service-worker.js` ve `icons/` aynı klasör yapısında kalmalı.
2. Android Chrome'da HTTPS adresini aç.
3. Menüden `Uygulamayı yükle` veya `Ana ekrana ekle` seçeneğini kullan.

## Çevrimdışı sınırı
Service worker uygulama arayüzünü önbelleğe alır. Harita karoları ve OSRM rota servisi harici sunuculardan geldiği için internet gerektirir. Bu paket henüz çevrimdışı Ankara haritası içermez.
