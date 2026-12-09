# raavukatlik.com

RA Hukuk & Danışmanlık – Av. Resul Akyasan internet sitesi.
Statik HTML/CSS/JS. Derleme (build) adımı yok.

- **Yayın:** Cloudflare Workers (ücretsiz plan), GitHub'a bağlı
- **Depo:** https://github.com/resulakyasan/raavukatlik-site (dal: `main`)
- **Alan adı:** raavukatlik.com — kayıt GoDaddy'de, DNS Cloudflare'de
  (`www` → kök ve `http` → `https` yönlendirmeleri Cloudflare > Rules > Redirect Rules'ta)
- **raavukatlık.com** (ı ile): GoDaddy'de kalıyor, GoDaddy yönlendirmesiyle raavukatlik.com'a gider
- **İletişim formu:** Web3Forms (mesajlar av.resulakyasan@gmail.com adresine gelir).
  Anahtar `index.html` içindeki `access_key` alanında.

## Bundan sonra güncelleme nasıl yapılır

1. **Dosyayı düzenleyin** — `C:\Users\User\raavukatlik-site` klasöründe ilgili `.html` dosyasını açıp değiştirin
   (yeni makale için: yeni `.html` dosyası + görseller; `sitemap.xml`, `makaleler.html` ve
   gerekiyorsa `_headers` dosyasına ekleyin).
2. **Kaydedin (commit)** — PowerShell'de:
   ```powershell
   cd C:\Users\User\raavukatlik-site
   git add -A
   git commit -m "Yeni makale: ..."
   ```
3. **Gönderin (push):**
   ```powershell
   git push
   ```
4. **Otomatik yayın** — Cloudflare değişikliği 1–2 dakika içinde kendiliğinden yayınlar.
   Durumu Cloudflare > Workers & Pages > raavukatlik-site > Deployments'tan görebilirsiniz.

Yayınlamadan önce bakmak isterseniz deneme adresi: https://raavukatlik-site.r-akyasann.workers.dev
(her push burada da güncellenir).

## Teknik dosyalar (silmeyin)

| Dosya | Görevi |
|---|---|
| `wrangler.jsonc` | Cloudflare ayarı: `/sayfa` → `sayfa.html`, bulunamayan adreste `404.html` |
| `.assetsignore` | Yayınlanmayacak dosyalar (README, ayar dosyaları, `.git`) |
| `_headers` | Güvenlik başlıkları ve görsel/video önbellek süreleri |
| `.gitignore` | Git'e eklenmeyecek dosyalar |

Yeni bir sayfa adı `.html` ile biter, ama bağlantılarda uzantısız yazılır (`/yeni-makale`).
