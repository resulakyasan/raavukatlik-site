# raavukatlik.com – Claude için çalışma notları

Av. Resul Akyasan (RA Hukuk & Danışmanlık, Ankara) internet sitesi. Statik HTML/CSS/JS, build adımı yok.
Kullanıcı Türkçe konuşur; yanıtlar Türkçe ve sade olmalı (teknik terimleri açıkla).

## Yayın akışı
- Depo: github.com/resulakyasan/raavukatlik-site, dal `main`. `git push` → Cloudflare Workers otomatik yayınlar (1–2 dk).
- Deneme adresi: https://raavukatlik-site.r-akyasann.workers.dev — canlı alan adı: https://raavukatlik.com
- Git yolu PATH'te olmayabilir: `C:\Program Files\Git\cmd\git.exe`.
- Push sonrası 30 URL'yi kontrol et (sitemap.xml'deki tüm `<loc>` adresleri 200 dönmeli).

## Kurallar
- İçerik, tasarım ve metinleri kullanıcı istemedikçe değiştirme.
- Yayın, DNS, Cloudflare ayarı gibi geri dönüşü zor işlerden önce onay al.
- Netlify artık kullanılmıyor; Netlify'a özgü hiçbir şey ekleme.

## Yapı
- Her sayfa kökte tek bir `.html` dosyası; bağlantılar uzantısız (`/is-hukuku`). CSS ve JS sayfa içinde (inline).
- Makale sayfaları ortak bir şablon izler (ör. `ihbar-tazminati-tavani.html`): yeni makalede en yakın mevcut makaleyi kopyalayıp düzenle.
- Makale görselleri: `<konu>-kapak.webp`, `<konu>-adimlar.webp`, `<konu>-og.jpg`, `<konu>-video.mp4`, `<konu>-video-poster.jpg`.
- Yeni makale eklerken güncelle: `makaleler.html` (liste), `sitemap.xml` (`_headers` görsel/videoları `/*.webp` gibi genel kurallarla kapsıyor; dosya başına kural ekleme, Cloudflare en fazla 100 kural kabul ediyor), gerekirse ilgili alan sayfası (ör. `is-hukuku.html`).
- Hesaplama araçları: `kidem-tazminati-hesaplama.html`, `fazla-mesai-hesaplama.html`, `arac-mahrumiyet-bedeli-hesaplama.html` (form.calc, JS ile; yıllık tavan/oranlar güncellenecekse bu dosyalarda).
- İletişim formu `index.html` → Web3Forms (`access_key` gizli alan); başarıda JS ile `/tesekkurler`'e yönlenir. KVKK metni: `kvkk-aydinlatma-metni.html`.
- `wrangler.jsonc` (uzantısız URL + 404.html), `.assetsignore` (yayınlanmayan dosyalar), `_headers` – silme.
