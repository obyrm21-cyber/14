# Metinden Reels — Kurgu Canavarı modülü

Bu klasör, mevcut Kurgu Canavarı editörüne dokunmadan eklenecek bağımsız bir Reels/Shorts üretim modülüdür.

## Hedef akış

1. Kullanıcı metin yapıştırır veya bilgi görseli yükler.
2. Görsel yüklenmişse OCR ile metin çıkarılır; kullanıcı metni hızlıca düzeltebilir.
3. Metin cümlelere/sahnelere ayrılır; her sahne için görsel arama terimleri ve animasyon planı hazırlanır.
4. Türkçe erkek anlatıcı sesi yerel TTS ile WAV olarak üretilir.
5. Kelime zamanlamalı altyazılar oluşturulur ve anlatımla senkronlanır.
6. Wikimedia Commons'tan lisansı gösterilen görsel/video bulunur; uygun gerçek görüntü yoksa animasyonlu bilgi kartı/harita/grafik sahnesi kullanılır.
7. Müzik ve efektler isteğe bağlı eklenir.
8. 9:16, 1080×1920 MP4 ve SRT dışa aktarılır; YouTube başlık/açıklama/etiket paketi hazırlanır.

## Tasarım ilkeleri

- Cebeci AI'dan iş akışı olarak esinlenir; marka, arayüz metinleri veya kaynak kodu kopyalanmaz.
- Varsayılan görsel yaklaşım gerçek fotoğraf/video + temiz motion graphics'tir; çizgi film karakterleri varsayılan değildir.
- Üretim mümkün olduğunca cihazda yapılır; hesap, abonelik ve zorunlu API anahtarı olmaz.
- Ses ve render gerçekten MP4'e gömülmeden "hazır" denmez.
- Ücretli servisler varsa isteğe bağlı adaptör olarak kalır; temel akış ücretsiz olmalıdır.
- Wikimedia varlıklarında kaynak ve lisans bilgisi proje çıktısında korunur.

## Planlanan motorlar

- TTS: Supertonic 3 ONNX WebGPU/WASM, Türkçe ve erkek ses profili; model lisansı ve dağıtım koşulları doğrulanır.
- OCR: Tesseract.js, Türkçe dil modeli.
- Görsel arama: Wikimedia Commons API; Pexels/Pixabay ancak kullanıcı kendi API anahtarını eklerse.
- Sahne/altyazı: Canvas/SVG tabanlı animasyon ve kelime zamanlaması.
- Render: MediaRecorder + FFmpeg.wasm; ses WAV/WebAudio üzerinden gerçek kayıt akışına bağlanır.

## Aşamalı teslim

- V1: metin/görsel OCR girişi, sahne planı, yerel Türkçe TTS, kelime altyazısı, animasyonlu sahneler, MP4/SRT.
- V1.1: Wikimedia görsel/video arama, lisans/atıf listesi, müzik/SFX.
- V1.2: düzenlenebilir sahne zaman çizelgesi, YouTube yayın paketi, PWA/Windows paketleme.

## Kabul ölçütleri

- Dışa aktarılan MP4'te ses, görüntü ve altyazı aynı zaman çizelgesinde olmalı.
- Orijinal bilgi görseli istenmedikçe videoda gösterilmemeli; yalnızca metin kaynağı olarak kullanılmalı.
- Her sahne anlatılan cümleyle ilişkili olmalı.
- 8 GB RAM'li Windows bilgisayarda düşük bellekli mod ve 720p seçeneği bulunmalı.
