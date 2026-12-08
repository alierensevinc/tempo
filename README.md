# Tempo web sitesi

Tempo iPhone uygulamasının tanıtım sitesi; GitHub Pages ile yayınlanır.

| Sayfa | URL (yayınlanınca) |
| --- | --- |
| Ana sayfa | https://alierensevinc.github.io/tempo/ |
| Gizlilik Politikası | https://alierensevinc.github.io/tempo/privacy-policy |
| Kullanım Koşulları | https://alierensevinc.github.io/tempo/terms-and-conditions |
| Destek | https://alierensevinc.github.io/tempo/support |

App Store Connect'te gizlilik politikası, destek ve pazarlama URL'leri olarak bunları kullan.

## Yayınlama

1. Değişiklikleri `main`e push et.
2. GitHub'da repo > **Settings > Pages** > Source: **Deploy from a branch**, Branch: `main`, klasör `/ (root)` > Save.
3. Birkaç dakika sonra site yukarıdaki adreste açılır. GitHub Pages `.html` uzantısız bağlantıları (`/support`) kendisi çözer.

Yerelde bakmak için: `python3 -m http.server` ve `http://localhost:8000/` (yerelde uzantısız linkler çalışmaz; `support.html` diye aç).

## Dosyalar

- `index.html`, `privacy-policy.html`, `terms-and-conditions.html`, `support.html`
- `assets/legal.css`: ortak stil, ana renk `#135026` (uygulamayla aynı)
- `assets/screens/*.jpg`: sitede kullanılan küçültülmüş ekran görüntüleri (kaynakları `assets/*.png`)
- `assets/og.jpg`: paylaşım önizleme görseli (`header.png`'den)
- `assets/store/`: App Store görselleri (sitede kullanılmıyor)

## Yapılacaklar

- Uygulama App Store'a çıkınca `index.html`'deki "Yakında App Store'da" düğmesini gerçek App Store linkiyle değiştir (dosyada yorum satırı var) ve `<head>`e `<meta name="apple-itunes-app" content="app-id=...">` ekle.
- Gizlilik/koşullarda uygulamaya veri toplayan bir şey (analiz, reklam, hesap) eklenirse metni güncelle.
