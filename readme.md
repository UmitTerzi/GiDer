# GiDer

Reklamsız, hesapsız ve çevrimdışı çalışabilen **Araç Gider, Bakım, Hatırlatma ve Raporlama** web uygulaması (PWA). Veriler dış sunuculara gönderilmez; tarayıcı veritabanında (`IndexedDB`) yerel olarak saklanır.

## Öne Çıkan Özellikler

- **Çoklu Araç Yönetimi ve Kart Seçimi:** Birden fazla araç ekleyin, kartlara tıklayarak aktif aracı anında seçin (yeşil çerçeve göstergesi), araç fotoğrafı ekleyin ve konum/sığdırma ayarı yapın.
- **Araç Belgeleri (Resim & PDF):** Ruhsat, sigorta poliçesi, muayene raporu, kasko poliçesi ve diğer belgeleri resim veya PDF formatında araca ekleyip görüntüleyin.
- **Birleşik Gider ve Yakıt/Şarj Takibi:** Yakıt/şarj dolumları ve bakım/sigorta/MTV/muayene/otopark/ceza gibi tüm gider kalemlerini tek **Gider ekle** akışıyla kaydedin ve düzenleyin.
- **Tüketim ve Km Maliyeti Hesabı:** Tam dolum kayıtlarına göre `L/100 km` veya `kWh/100 km` tüketim değerlerini ve kilometre başına maliyeti otomatik hesaplayın.
- **Gelişmiş Süzme:** Gider listesini **Yıl**, **Gider kalemi** ve **Not / İstasyon** araması ile anında filtreleyin.
- **Hatırlatmalar:** Muayene, sigorta, kasko, MTV ve bakım için tarih veya hedef kilometre bazlı hatırlatmalar oluşturun, düzenleyin ve yaklaşan/geciken işleri takip edin.
- **Kapsamlı Raporlama:** Seçili araç veya tüm araçlar için dönem/yıl/özel tarih aralığı ve gider kalemi filtreleriyle özet kartlar, yakıt/tüketim analizi, gider dağılımı, yıllık karşılaştırma ve aylık seyir raporları alın.
- **Yedekleme, CSV ve Yazdırma:** Tüm verileri JSON yedek dosyası olarak kaydedip geri yükleyin, CSV (Excel) olarak dışa aktarın veya raporları yazdırın/PDF olarak kaydedin.
- **Tema ve Dil Desteği:** Türkçe (`TR`) ve İngilizce (`EN`) dil desteği ile **Sistem**, **Açık** ve **Koyu** tema seçenekleri.
- **PWA ve Mobil Kısayollar:** Ana ekrana uygulama olarak eklenebilir; destekleyen cihazlarda uygulama simgesine basılı tutarak *Yakıt gideri ekle*, *Gider ekle* ve *Hatırlatmalar* kısayollarına ulaşılabilir.

## Dosya Yapısı

```text
├── index.html      # Uygulama arayüzü, stilleri ve istemci taraflı mantığı
├── manifest.json   # PWA yapılandırması, simgeler ve uygulama kısayolları
├── sw.js           # Çevrimdışı çalışma için Service Worker önbelleği
├── icon-192.png    # 192x192 uygulama simgesi
└── icon-512.png    # 512x512 uygulama simgesi