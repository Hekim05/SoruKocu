# Soru Koçu — kurulum

Uygulama: https://hekim05.github.io/SoruKocu/
Uygulama yalnızca soru fotoğrafı işler; serbest sohbet yoktur. Tüm kayıtlar ebeveyn ekranında görünür.

## 1. Anthropic API (yapay zekâ)
1. https://console.anthropic.com adresinde hesap aç.
2. **Billing** bölümünde kredi yükle ve aylık harcama sınırı koy.
3. **API Keys → Create Key**. Anahtarı kopyala, kimseyle paylaşma.

## 2. Cloudflare sunucusu (anahtarı gizli tutar)
Bilgisayardan yapmak daha kolaydır.
1. https://dash.cloudflare.com adresinde ücretsiz hesap aç.
2. **Storage & Databases → KV → Create**: adı `soru-kocu`.
3. **Workers & Pages → Create → Create Worker**: adı `soru-kocu` → **Deploy**.
4. **Edit code**: içeriği sil, bu depodaki `sunucu/worker.js` dosyasının tamamını yapıştır → **Deploy**.
5. Worker'ın **Settings → Bindings → Add → KV namespace**: Variable name `KOC`, namespace `soru-kocu`.
6. **Settings → Variables and Secrets → Add** (türü *Secret*):
   - `ANTHROPIC_API_KEY` = 1. adımdaki anahtar
   - `COCUK_KODU` = Çınar'ın gireceği kod
   - `EBEVEYN_KODU` = senin gireceğin kod (Çınar'ınkinden farklı)
7. Worker adresini not et: `https://soru-kocu.<hesap-adın>.workers.dev`

İsteğe bağlı değişkenler: `MODEL` (varsayılan `claude-sonnet-5-5`), `GUNLUK_SINIR` (varsayılan 15; ebeveyn ekranından da değişir).

## 3. Telefon
1. Uygulama adresini Chrome'da aç, kodu gir (ilk girişte sunucu adresi de istenir).
2. Chrome menüsü → **Ana ekrana ekle**.
3. Ebeveyn kodu ile girince ebeveyn ekranı açılır: günlük sınır, tüm kayıtlar, Ödev Defteri için dışa aktarma.

## Güvenlik
- API anahtarı yalnızca Cloudflare'de durur; uygulamada ve bu depoda yoktur.
- Yapay zekâ yalnızca ders sorusu fotoğraflarını işler; uygunsuz ya da soru olmayan görseller reddedilir ve ebeveyn ekranında listelenir.
- Uygulama her ekranda yapay zekâ ile konuşulduğunu belirtir.
