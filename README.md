# JBL Clone — SCSS

JBL ürün tanıtım sitesinin SCSS ile hazırlanmış klonu.

![Site ekranı](docs/ekran.png)

## Neler var

- SCSS modüler dosya yapısı
- Değişkenler ve iç içe yazım
- Ayrı `_responsive.scss` ile mobil uyumluluk
- Ürün, favoriler, model ve sponsor bölümleri

## Çalıştırma

`index.html` dosyasını tarayıcıda açman yeterli.

SCSS'i değiştirdikten sonra CSS'i yeniden üretmek için:

```bash
npx sass styles/style.scss styles/style.css --watch
```
