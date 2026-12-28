# Cebeci AI Metinden Reels — yüklenen HTML incelemesi

## İncelenen materyal
Kullanıcının sağladığı `metinden-reels` sayfasının HTML çıktısı. Bu dosya sayfanın DOM yapısını, arayüz metinlerini, form alanlarını, adım akışını ve yüklenen istemci dosyalarının yollarını içerir. Harici JavaScript modüllerinin içerikleri bu HTML dosyasına gömülü değildir.

## HTML'den doğrudan doğrulanan kullanıcı akışı

1. **İçerik:** Kullanıcı metin yazar veya kendi sesini kaydeder / ses-video dosyası yükler. Metin alanı 4.000 karakterle sınırlıdır; ayrıca okunan metin için ayrı bir alan vardır.
2. **Ses:** Kullanıcı ses profili seçer ve konuşma hızını ayarlar. Arayüzde ses örneği çalma ve yeniden seslendirme düğmeleri bulunur.
3. **Görünüm:** Renk teması, gerçek görüntüler, altyazı, müzik, kullanıcı imzası/profil fotoğrafı, anlatım biçimi, geçişler, ara planlar, müzik/efekt seviyeleri ve ortam sesi seçenekleri vardır.
4. **Video:** Kullanıcı videoyu hazırlar; son çalışma alanında önizleme, sahne düzenleme, altyazı düzenleme, fotoğraf/video değiştirme, ses-görünüm ayarları ve yapay zekâ ile sahne kurgusu alanları bulunur. MP4 indirme ve SRT indirme seçenekleri HTML'de tanımlıdır.

Ayrıca:
- Dört ana adım için gezinme düğmeleri ve ayarları atlayıp doğrudan hazırlama seçeneği vardır.
- Ses kaydı için kayıt başlatma, durdurma, duraklatma ve dalga formu alanları bulunur.
- Yüklenen medya için cihazdan çıkmadığına dair arayüz açıklaması yer alır.
- Gerçek görüntü kaynağı olarak Pixabay; yer ve yapılar için Wikimedia Commons belirtilir.
- Nesne seçme penceresi, stok video/fotoğraf arama penceresi ve fotoğraf kırpma penceresi bulunur.
- Sahneler, altyazı, medya, ayarlar ve yapay zekâ ayrı düzenleme sekmeleridir.
- Yapay zekâ sahne tasarımı için ChatGPT/Claude/Gemini'ye komut kopyalama ve JSON yanıtını içeri aktarma akışı vardır.
- Kullanıcı adı ve profil fotoğrafı kapanışta gösterilebilir.
- MP4 indirme öncesinde Remotion lisans kaydı için IP/site bilgisinin Remotion'a iletilmesine yönelik ayrı bir onay kutusu bulunur.
- Sayfa açıklaması, ücretsiz/kayıtsız/tarayıcıda çalışma iddiası içerir; bu iddia yalnız HTML metnidir, bu incelemede çalışma zamanı testi yapılmamıştır.

## HTML'nin işaret ettiği gerçek istemci dosyaları

- Stil: `/metinden-reels/assets/app.css?v=1798465162`
- Ana modül: `/metinden-reels/assets/uygulama.js?v=1798465164`
- Stok arama uç noktası: `/metinden-reels/stok.php`
- Sayfa sayaç uç noktası: `/arac-istatistik/kaydet.php`

HTML ayrıca Supertonic 3, Whisper, multilingual-e5-small, CC0 ses efektleri, Remotion ve Fluent Emoji bileşenlerini sayfa altındaki künyede beyan ediyor. Bu HTML, bu kütüphanelerin nasıl yüklendiğini veya uygulama içindeki algoritmalarını tek başına göstermiyor.

## Klon için çıkarım

Önceki basit prototip yalnızca konu/metin, sınırlı sahne önizlemesi ve temel ses denemesinden oluşuyordu; hedef sayfanın iş akışını karşılamıyor. Bağımsız klon şu sırayla geliştirilmeli:

- İçerik girişinde metin ve ses kaydı/yükleme seçenekleri.
- Ayrı Ses ve Görünüm adımları.
- Dördüncü adımda gerçek bir çalışma alanı: sahne listesi, sahne düzenleme, altyazı/SRT, medya seçimi, ses ve görünüm ayarları.
- Gerçek MP4 çıktısı ve kaynak/lisans dökümü.
- Yapay zekâ ile sahne tasarımı isteğe bağlı olmalı; kullanıcı kendi metnini verdiğinde metin izinsiz biçimde yeniden yazılmamalı.

Bu inceleme Cebeci AI'ın HTML arayüzünü temel alır; özel JavaScript kaynak kodu, sunucu tarafı algoritmaları veya API uygulaması incelenmiş değildir. Klon özgün kodla geliştirilecektir.
