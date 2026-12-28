# Metinden Reels — bağımsız uygulama

Bu klasör, Kurgu Canavarı editöründen bağımsız çalışan ayrı bir web uygulamasıdır. Ana editörün dosyalarını değiştirmez.

## Şu anki prototipte çalışanlar
- Konu girişi ve süre/görsel tarzı seçimi.
- Gemini API anahtarı girilirse konuya göre Türkçe anlatım taslağı üretme.
- API anahtarı yoksa örnek anlatım metni oluşturma (bu mod yapay zekâ üretimi değildir).
- Anlatımı cümlelere bölerek sahne kartları hazırlama.
- Wikimedia Commons'ta her sahne için görsel arama ve bulunan varlıkların kaynak/lisans bağlantılarını gösterme.
- Dikey 9:16 sahne önizlemesi, tarayıcı konuşma motoruyla sesli önizleme.
- Kullanıcının yüklediği MP3/WAV/M4A sesini sahnelerle birlikte WebM olarak kaydetme.

## Henüz tamamlanmayanlar
- Otomatik, kaliteli Türkçe erkek TTS üretimi ve sesin otomatik olarak videoya eklenmesi.
- Gerçek stok video kliplerinin otomatik seçimi ve sahneye göre hareketli video montajı.
- Kelime kelime zaman kodlu altyazı.
- MP4 kodlama ve YouTube yayın paketi.
- Otomatik anlatım doğrulama / kaynak kontrolü.

## Kullanım
index.html dosyasını bir web sunucusu üzerinden aç. Gemini anahtarı olmadan temel prototip çalışır; konuya özel özgün metin için Google AI Studio'dan alınan Gemini API anahtarı girilebilir. Anahtar yalnızca tarayıcı oturumunda kullanılır; uygulama sunucusuna gönderilmez. Üretim için API sağlayıcısının güncel ücretsiz kullanım limitleri ve koşulları geçerlidir.

Wikimedia Commons arama sonuçlarının lisans bilgileri sahne kartında gösterilir. Her medya varlığının lisans ve atıf koşulları kullanımdan önce ayrıca kontrol edilmelidir.

## Teknik not
Bu sürüm WebM kaydı yapar. MP4 çıktısı, otomatik Türkçe TTS ve kelime senkron altyazı henüz eklenmemiştir. Bunlar tamamlanmadan uygulama Cebeci AI ile aynı seviyede veya tam otomatik olarak tanımlanmamalıdır.
