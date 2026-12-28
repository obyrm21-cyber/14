# Metinden Reels — teknik klon mimarisi

## Kaynak incelemesi ve sınır
Hedef URL: https://www.cebeciai.com/metinden-reels/

Sayfanın herkese açık arama dizininde doğrulanabilen ürün tanımı: kullanıcı metin/konu girer; araç seslendirilmiş ve animasyonlu Reels videosu hazırlar. Hedef sayfanın HTML/JavaScript kaynak dosyaları bu geliştirme oturumunda doğrudan indirilemedi; bu nedenle Cebeci AI'ın iç kaynak kodu, algoritması, promptları veya servis uç noktaları incelenmiş gibi sunulmaz. Bu proje, aynı kullanıcı akışını bağımsız kodla yeniden kurar; Cebeci'nin özel kodunu kopyalamaz.

## Kullanılacak teknoloji yığını

| Katman | Teknoloji | Sorumluluk |
|---|---|---|
| Metin → konuşma | Supertonic 3 / ONNX Runtime | Türkçe anlatıcı WAV üretimi; model tarayıcıda/cihazda çalıştırılır |
| Konuşma → zaman kodu | OpenAI Whisper | Üretilen sesin Türkçe dökümü ve segment/kelime zamanları; altyazı hizalama |
| Cümle/konu eşleştirme | multilingual-e5-small | Anlatım cümlesi ile stok medya açıklaması arasındaki anlamsal benzerliği puanlama |
| Kurgu/animasyon | Remotion | Sahne zaman çizelgesi, hareket, geçiş, altyazı, ses ve çıktı |
| Stok video/fotoğraf | Pixabay API | Konuya göre video ve fotoğraf arama; kullanıcı API anahtarını kendi cihazında saklar |
| Yer/yapı görselleri | Wikimedia Commons API | Tarihî yapı, anıt, coğrafya ve belirli yer görselleri; lisans/atıf metadatası |
| Nesne görselleri | Microsoft Fluent Emoji | Gerçek stok bulunmayan sahnelerde nesne/ikon görselleştirme |
| Ses efektleri | CC0 kaynaklı SFX | İsteğe bağlı efektler; dosya bazında kaynak kaydı |

## Üretim akışı

1. Kullanıcı yalnızca konu ve süre/format seçer.
2. Hikâye motoru anlatımı giriş-gelişme-sonuç yapısında üretir. Gerçek iddialar için kaynak kontrolü eklenir; doğrulanmamış ayrıntı uydurulmaz.
3. Metin sahnelere ayrılır. Her sahne için kısa, görsel odaklı arama sorgusu çıkarılır.
4. Pixabay video ve fotoğraf sonuçları, Wikimedia yer/yapı sonuçları ve Fluent Emoji alternatifleri toplanır.
5. multilingual-e5-small, sahne cümlesi ile medya açıklaması/etiketlerini karşılaştırıp en alakalı varlıkları sıralar. E5 bir hikâye yazarı veya görsel üreticisi değildir; semantik eşleştirme katmanıdır.
6. Supertonic 3, Türkçe anlatımı yerel ONNX çalışma zamanı ile sese dönüştürür. Türkçe dil kodu tr seçilir. Kullanılabilir ses profili/voice style listesi model paketinden okunur; mevcut olmayan bir erkek ses profili varmış gibi sabitlenmez.
7. Whisper, üretilen WAV üzerinde çalışır. Segment/kelime zamanları çıkarılır; gerekirse ses-metni hizalama ve noktalama düzeltmesi uygulanır. Whisper MIT kod/model lisansı doğrulanır.
8. Remotion sahneleri, klipleri, ses efektlerini, anlatımı ve kelime senkron altyazıları aynı frame zaman çizelgesinde birleştirir.
9. 9:16 dikey MP4 render alınır. Önizleme, sahne sırası, ses ve altyazı kullanıcı tarafından düzenlenebilir.
10. Kaynak/lisans dökümü videonun yanında indirilir.

## Önemli uygulama kararları

- Pixabay API anahtarı gerektirir. Anahtar kullanıcı tarafından eklenir; gizli anahtar GitHub'a commit edilmez. Pixabay API, arama sonuçlarında Pixabay kaynağının gösterilmesini ve API koşullarına uyulmasını ister; görsel hotlinking yerine varlık indirme/uygun kullanım akışı gerekir.
- Wikimedia dosyalarında lisans ve atıf bilgisi dosya bazında kontrol edilir; her Commons dosyası otomatik olarak kamu malı değildir.
- Supertonic 3 örnek kodu MIT olsa da model ağırlıkları OpenRAIL-M lisanslıdır. OpenRAIL-M, MIT ile aynı değildir; kullanım kısıtları ve atıf şartları ayrıca korunur.
- Whisper MIT lisanslıdır. Temel Whisper transkripsiyonu kelime seviyesinde zaman kodunu her zaman doğrudan vermez; kelime altyazısı için hizalama adımı ayrıca gerekir.
- multilingual-e5-small MIT lisanslıdır ve çok dilli anlamsal benzerlik için kullanılır.
- Microsoft Fluent Emoji resmi deposundaki görseller MIT lisanslıdır; yalnızca resmi Microsoft deposundan alınır.
- Remotion, OSI anlamında açık kaynak değil, source-available ve özel lisanslıdır. Bireyler ve en fazla 3 kişilik uygun ekipler ücretsiz lisans kapsamında olabilir; Remotion yazılımını yeniden satmak/alt lisanslamak veya kendi Remotion render hizmeti olarak sunmak lisans koşullarına takılabilir. Kullanım şekli yayın öncesi kontrol edilir.
- 8 GB RAM hedefi nedeniyle medya indirmeleri sınırlı tutulur, 720p düşük bellek seçeneği bulunur ve sahneler sırayla işlenir.

## Geliştirme aşamaları

### A — Çalışan motor temeli
- Vite + React + Remotion proje iskeleti.
- Konu formu, anlatım taslağı, sahne JSON şeması.
- Pixabay/Wikimedia arama adaptörleri ve lisans metadata kaydı.
- Remotion Player önizlemesi.

### B — Ses ve altyazı
- Supertonic 3 ONNX TTS entegrasyonu.
- Whisper transkripsiyon ve kelime hizalama.
- Zaman kodlu altyazı düzenleyicisi.
- SFX miksajı.

### C — Akıllı medya eşleştirme ve render
- multilingual-e5-small embedding çıkarımı ve sıralama.
- Otomatik sahne seçimi, gerçek video + animasyon karışımı.
- Remotion render ve MP4 dışa aktarma.
- Kaynak/atıf raporu.

## Kabul testleri
- Kullanıcı yalnızca konu yazarak baştan sona üretim başlatabilmeli.
- Her sahne anlatılan cümleyle anlam bakımından ilişkili olmalı.
- Türkçe anlatım ses dosyası gerçekten üretilmeli ve MP4 içine gömülmeli.
- Altyazı sesle zaman kodu düzeyinde eşleşmeli.
- Çıktı 9:16 MP4 olmalı; 720p düşük bellek modu çalışmalı.
- Kullanılan her stok varlığın kaynağı/lisans bilgisi kaydedilmeli.
- Bir adım başarısızsa uygulama sahte bir tamamlandı durumu göstermemeli.
