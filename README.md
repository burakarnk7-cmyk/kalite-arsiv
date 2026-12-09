# Kalite Kontrol – Ürün Kayıt

Kalite kontrol personeli için basit ürün kayıt aracı: ürün adı, ana fotoğraf, bilgi notu ve her ürüne kabul edilen / hatalı parça örnek fotoğrafları.

Tek dosyadır (`index.html`), kurulum veya derleme gerektirmez.

## GitHub Pages ile yayınlama

1. GitHub'da yeni bir repo oluştur (ör. `kalite-kontrol`).
2. `index.html` ve `README.md` dosyalarını repoya yükle (Add file → Upload files).
3. Repo içinde **Settings → Pages** bölümüne git.
4. **Source:** `Deploy from a branch`, **Branch:** `main` ve `/ (root)` seç, Save.
5. Bir dakika sonra adres hazır olur: `https://KULLANICI-ADIN.github.io/kalite-kontrol/`

## Önemli not

Veriler (ürünler ve fotoğraflar) repoya değil, **kullanılan cihazın tarayıcısına** (IndexedDB) kaydedilir.
- Bir cihazda girilen kayıt başka cihazda görünmez.
- Tarayıcı verisi silinirse kayıtlar da silinir.
- Sayfanın adresi herkese açık olur, ancak kayıtlı ürün verileri sadece kendi cihazında durur.

Cihazlar arası ortak kayıt gerekiyorsa bir sunucu/veritabanı (ör. Firebase, Supabase) eklenmelidir.
