# Şile Hikâyeleri – ArenaSile

**Hazırlayan:** Mert Cumhur Kelle · **Ders:** YÖBİ2213 Lab

## Fikir
Şile kampüsünde geçen üçüncü şahıs bir açık dünya oyunu. Hocanın hazırladığı temel oyunun kampüsünü, dolaşma ve sürüş deneyimini, ana görevlerini ve penguen toplama özelliğini korur. Öğrencinin geliştirmeleri bu dünyaya yeni etkinlikler ve arkadaşlarla oynama olanağı ekler.

## Kimin için
Kampüsü keşfetmek, arkadaşlarıyla buluşmak ve kısa etkinliklere katılmak isteyen öğrenciler için; ders projesi olarak da oyun geliştirme ve web teknolojilerini göstermeyi amaçlar.

## His
Kampüse gelmiş gibi rahatça dolaşma ve keşfetme; arkadaşlarla oynarken de neşeli, hareketli ve rekabetçi olma. Çatışma modu kampüs ilerlemesinden ayrı, kurgusal bir Arena bölümüdür.

## İmza etkileşimi
Oyuncu çevrimiçi lobi kurar veya altı karakterli oda koduyla katılır; arkadaşları aynı sanal kampüste buluşur, araç kullanır ve birlikte etkinlik başlatır. Oda sekiz oyuncuya kadar desteklenir; araçlarda dört koltuk bulunur.

## Bölümler
- **Hocanın hazırladığı temel oyun:** kampüs açık dünyası, yürüme ve sürüş, “Derse yetiş” ve “Kahve molası” görevleri, penguen toplama.
- **Öğrencinin ekledikleri:** 12 karakter seçimi; öğretmen NPC’leri, diyalog ve bilgi yarışması; beş ek kampüs görevi; garajda seçilen dört araç; market, envanter, XP, başarımlar ve keşif ödülleri.
- **Bağımsız Arena ve çevrimiçi etkinlikler:** botların bulunduğu kurgusal çatışma (Kum Vadisi, Liman Mahallesi, Depo Sahası), sportif hedef vurma ve çevrimiçi parkur.

## Diğer etkileşimler
WASD ile yürüme/sürüş, Shift ile koşma, E ile konuşma ve çevre etkileşimleri, F ile araca binme, C ile karakter değiştirme; görevleri, haritayı, kayıtlı oyunu ve başarımları kullanma.

## Görsel dil
Renkli, sade, düşük poligonlu 3B görünüm; kampüste üçüncü şahıs kamera. Kampüs binaları/yolları ve arazi verisi kaynaklarına göre işlenir; Arena haritaları ve pek çok çevre nesnesi kodla oluşturulur.

## Üretilen görseller ve kullanım yerleri
Kampüs binaları, yollar, ağaçlar, nizamiye ve toplanabilir nesneler oyun koduyla çizilir; dört araç modeli üretim betikleriyle hazırlanıp sürüşte kullanılır. Nizamiyedeki bayrak ve giriş yakınındaki katkı afişi oyunda gösterilir. `CREDITS.md` kaynakları ve izin kapsamlarını açıklar: Kenney modelleri CC0, Barlow Condensed SIL Open Font License, OpenStreetMap verisi ODbL ve arazi verisi zorunlu atıfla kullanılır. Bayrak ve afiş için bu proje/yayında kullanım izni doğrulanmıştır; bunlar açık lisanslı olarak sunulmaz.

## Teknolojiler ve kütüphaneler
TypeScript, React 19 ve Vite; 3B sahne için Three.js, React Three Fiber ve Drei; arayüz durumu için Zustand. Çevrimiçi oyun hizmeti Node.js ile çalışır. GitHub Pages statik oyunu sunar; çevrimiçi giriş [arenasile.onrender.com](https://arenasile.onrender.com/) adresine yönlendirilir.

## Beş adımlık yapım planı
1. ✅ Hocanın temel kampüs oyununu ve korunacak oynanışı belirleme.
2. ✅ Öğrenciye ait görev, karakter, NPC, garaj ve ilerleme sistemlerini ekleme.
3. ✅ Kampüsten ayrı kurgusal Arena’yı ve sportif/parkur etkinliklerini oluşturma.
4. ✅ Oda, oyuncu eşitleme ve çok koltuklu araçlarla çevrimiçi oyunu ekleme.
5. ✅ Üretim derlemesini alıp GitHub Pages’te yayımlama; çevrimiçi düğmesini Render’a bağlama.

## Sonra (şimdilik yapılmayacaklar)
GitHub Pages üzerinde Node.js sunucusu çalıştırmak, yeni oyun modu/harita eklemek veya mevcut tasarım ve mekanikleri değiştirmek bu teslimin kapsamında değildir. README.md ayrı bir istekte hazırlanacaktır.
