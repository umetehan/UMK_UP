# UMK_UP

Temel bilim ve sanat disiplinlerini kısa bilgi kartlarıyla öğreten ücretsiz mobil web uygulaması (PWA).

## Dosyalar

| Dosya | Ne işe yarar |
|---|---|
| `index.html` | Uygulamanın kendisi (ekranlar, küp, kartlar) |
| `icerik.json` | Tüm kategoriler, disiplinler ve bilgi kartları |
| `manifest.webmanifest` | Uygulamanın adı, ikonu, renkleri (ana ekrana ekleme için) |
| `sw.js` | Çevrimdışı çalışmayı sağlayan servis çalışanı |
| `icons/` | Uygulama ikonları |

## GitHub Pages'te yayınlama

1. GitHub'da yeni bir depo aç (örneğin `umkup`), **Public** seç.
2. **Add file → Upload files** ile bu klasördeki her şeyi (icons klasörü dahil) yükle ve **Commit changes** de.
3. **Settings → Pages** bölümüne gir. **Source** olarak "Deploy from a branch", dal olarak `main` ve klasör olarak `/ (root)` seç, **Save** de.
4. Bir iki dakika sonra uygulama şu adreste yayında olur:
   `https://KULLANICI-ADIN.github.io/umkup/`

## Telefona yükleme

- **Android (Chrome):** Adresi aç → menü (⋮) → **Ana ekrana ekle** / **Uygulamayı yükle**.
- **iPhone (Safari):** Adresi aç → Paylaş düğmesi → **Ana Ekrana Ekle**.

Yüklendikten sonra uygulama kendi ikonuyla, tam ekran açılır ve internet olmadan da çalışır.

## İçerik veya kod güncellerken

1. `icerik.json` dosyasını (veya `index.html`'i) değiştirip GitHub'a yükle.
2. `sw.js` içindeki `const CACHE = 'umkup-v1';` satırındaki sürümü artır (`umkup-v2` gibi) ve onu da yükle.

Böylece kullanıcıların telefonundaki eski sürüm yenisiyle değiştirilir.

## Bilgisayarda deneme

Dosyayı doğrudan çift tıklayarak açarsan içerik yüklenmez (tarayıcı güvenliği). Bunun yerine klasörde bir terminal açıp şunu çalıştır:

```
python3 -m http.server 8000
```

Sonra tarayıcıda `http://localhost:8000` adresine git.
