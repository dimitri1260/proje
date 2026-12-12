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
Renkli, sade, düşük poligonlu 3B görünüm; kampüste üçüncü şahıs kamera. Ana arayüzün kaynak koddaki paleti koyu `#1d1a16`, krem `#f7f0e1`, altın `#ffcc33` ve mercan `#e2553a` renklerinden oluşur. Ana yazı tipi Barlow Condensed; bağımsız FPS/Arena arayüzünde Arial kullanılır.

## Üretilen görseller ve kullanım yerleri
**Temel oyunun varlıkları:** kampüs binaları, yollar, ağaçlar, nizamiye ve toplanabilir nesneler oyun koduyla çizilir; kampüs haritası OpenStreetMap verisinden, arazi verisi Mapzen/Terrain Tiles kaynaklarından gelir. Karakter modelleri Kenney Mini Characters paketindendir (CC0 1.0).

**Öğrencinin ekledikleri:** dört araç modeli üretim betikleriyle, kullanıcı fotoğrafları yalnızca görsel referans olarak kullanılarak hazırlanmıştır. Nizamiyedeki bayrak kullanıcı tarafından sağlanan bir görselden düzenlenmiştir; kampüs panosundaki `ornek-afis.png`, oyun ekran görüntüsü referans alınarak ChatGPT desteğiyle düzenlenen katkı afişidir.

Bu teslimde beş yeni, özgün SVG tanıtım afişi eklendi. Tasarımlar bu çalışma için yazılan vektör şekil ve metinlerden oluşur; internetten veya hazır görsel kaynağından içerik alınmadı. Yapay zekâ kompozisyon ve metin taslağına destek verdi; görseller dışarıdan alınmış yapay zekâ görsel dosyaları değildir.

Bu beş afiş için ayrı bir açık lisans beyanı yapılmıyor; kaynak ve kullanım notları `CREDITS.md` dosyasındadır.

| Dosya | Üretim ve kullanım yeri |
| --- | --- |
| `garaj-afis.svg` | Özgün SVG vektör tasarımı; garaj etkileşim alanına yakın. Yapay zekâ, kompozisyon ve metin geliştirmesine destek oldu. |
| `sportif-arena.svg` | Özgün SVG vektör tasarımı; Spor Salonu yanındaki sportif etkinlik alanına yakın. Yapay zekâ, kompozisyon ve metin geliştirmesine destek oldu. |
| `parkur-yarismasi.svg` | Özgün SVG vektör tasarımı; parkur başlangıcına yakın. Yapay zekâ, kompozisyon ve metin geliştirmesine destek oldu. |
| `kampusu-kesfet.svg` | Özgün SVG vektör tasarımı; kampüs içi keşif güzergâhında. Yapay zekâ, kompozisyon ve metin geliştirmesine destek oldu. |
| `arkadaslarinla-oyna.svg` | Özgün SVG vektör tasarımı; Sosyal Merkez yakınındaki çevrimiçi buluşma alanında. Yapay zekâ, kompozisyon ve metin geliştirmesine destek oldu. |

`CREDITS.md` kaynakları ve izinleri kaydeder: OpenStreetMap ODbL 1.0; arazi verisi zorunlu atıfla; Barlow Condensed SIL Open Font License 1.1. Proje sahibi bayrak ve afişin yalnızca bu proje ve yayında kullanımına izin vermiştir; bu varlıklar açık lisanslı değildir ve izin başka kullanımlara genellenmez. Geliştirme notları ChatGPT desteğini kod inceleme/düzeltmelerinde de kaydeder; oyun bütünüyle yapay zekâ tarafından üretilmemiştir. Bu raporun güncel metni de ChatGPT desteğiyle düzenlenmiştir.

## Teknolojiler ve kütüphaneler
TypeScript, React 19 ve Vite; 3B sahne için Three.js, React Three Fiber ve Drei; arayüz durumu için Zustand. Çevrimiçi oyun hizmeti Node.js ile çalışır. Arena 23.3.1, ilk izlenen kaynak paket tanımına kıyasla yeni npm bağımlılığı eklememiştir; bu karşılaştırma öğretmenin en erken sürümündeki paketleri tek başına belirlemez. Kaynakta 7 çalışma zamanı ve 7 geliştirme bağımlılığı vardır. Üç kütüphane sınırı tüm bağımlılıkları kapsıyorsa mevcut paket sayısı bu sınırı aşar; çalışan paketler bu nedenle kaldırılmamıştır. GitHub Pages statik oyunu sunar; çevrimiçi giriş [arenasile.onrender.com](https://arenasile.onrender.com/) adresine yönlendirilir.

## Beş adımlık yapım planı
Bu adımlar tamamlanan geliştirmeleri geriye dönük özetler; promptlar her aşamanın hedefini kısaca ifade eder.

1. ✅ Hocanın temel kampüs oyununu ve korunacak oynanışı belirleme. *Prompt: Mevcut kampüs, yürüme/sürüş, görev ve penguen toplama döngüsünü koru.*
2. ✅ Öğrenciye ait görev, karakter, NPC, garaj ve ilerleme sistemlerini ekleme. *Prompt: Yeni görevleri, karakterleri ve kampüs etkileşimlerini var olan oyunu bozmadan ekle.*
3. ✅ Kampüsten ayrı kurgusal Arena’yı ve sportif/parkur etkinliklerini oluşturma. *Prompt: Kampüs ilerlemesinden bağımsız Arena ve etkinlik modları oluştur.*
4. ✅ Oda, oyuncu eşitleme ve çok koltuklu araçlarla çevrimiçi oyunu ekleme. *Prompt: Oda kodu, hazır durumu, oyuncu eşitlemesi ve dört koltuklu araçlarla çok oyunculu oyunu destekle.*
5. ✅ Üretim derlemesini alıp GitHub Pages’te yayımlama; çevrimiçi düğmesini Render’a bağlama. *Prompt: Statik Pages yayını derle; Node.js çevrimiçi hizmetini mevcut Render adresinde ayrı tut.*

## Sonra (şimdilik yapılmayacaklar)
GitHub Pages üzerinde Node.js sunucusu çalıştırmak, yeni oyun modu/harita eklemek veya mevcut tasarım ve mekanikleri değiştirmek bu teslimin kapsamında değildir. README.md ayrı bir istekte hazırlanacaktır.
