# Şile Hikâyeleri – ArenaSile

**Hazırlayan:** Mert Cumhur Kelle · **Ders:** YÖBİ2213 Lab

**GitHub Pages:** [dimitri1260.github.io/proje](https://dimitri1260.github.io/proje/) · **Online oyun:** [arenasile.onrender.com](https://arenasile.onrender.com/)

## Proje fikri ve hedef kitle

Şile Hikâyeleri, Işık Üniversitesi Şile kampüsünde geçen, tarayıcıdan oynanan bir 3B açık dünya oyunudur. Hocamın hazırladığı temel oyunda kampüste dolaşma ve araç kullanma, ana görevler ve penguen toplama bulunur. Bu özellikleri koruyup kampüse yeni etkinlikler ve arkadaşlarla oynama olanağı ekledim. Proje, kampüsü keşfetmek, arkadaşlarıyla buluşmak ve kısa oyun etkinliklerine katılmak isteyen öğrenciler içindir.

## İmza etkileşimi

Oyuncular altı karakterli oda koduyla aynı sanal kampüste buluşabilir, hazır olduklarında birlikte etkinlik başlatabilir ve bağımsız araçlar kullanabilir. Çevrimiçi oda sekiz oyuncuya kadar desteklenir; araç başına dört koltuk bulunur.

## Benim eklediğim özellikler ve öğrenci katkılarım

Hocamın hazırladığı temel kampüs, dolaşma-sürüş oynanışı, ana görevler ve penguen toplama korunmuştur. Öğrenci olarak eklediğim özellikler:

- Beş kampüs görevi: **Zamana Karşı Kampüs Parkuru**, **Kütüphaneye Kitap Teslimi**, **Sportif Hedef Vurma Yarışması**, **Öğretmen Bilgi Yarışması** ve **Kampüsteki Gizli Ödüller**.
- Başlangıçta 12 karakter arasından seçim ve oyun içinde `C` tuşuyla karakter değiştirme. Kayıtlı oyuna farklı karakterle devam edilebilir.
- **Dr. Öğr. Üyesi Habibe Aktay** ve **Arş. Gör. M. Emre Özkan** ile konuşma, görev ve bilgi yarışması etkileşimleri.
- Garajda seçilebilen dört araç modeli: `sedan`, `hatchback-sports`, `suv` ve `van`. Ayrıca market, envanter, XP/seviye ilerlemesi ve başarımlar.
- Fareyle serbest kamera ve `V` tuşuyla FPS/TPS geçişi.
- Kampüsten ayrı üç kurgusal Arena haritası: **Kum Vadisi**, **Liman Mahallesi** ve **Depo Sahası**. Botlar, PvP tarzı çevrimiçi karşılaşmalar, sportif hedef etkinliği ve parkur bulunur. Harita ve etkinliklerin eklenmesi hocamın önerisiyle geliştirildi.
- Sekiz oyuncuya kadar çevrimiçi lobi, oda kodu paylaşımı, hazır olma ve etkinlik başlatma; bağımsız araçlar ve araç başına dört koltuk.
- Katkıda bulunan Mert Cumhur Kelle yazılı `ornek-afis.png` ve beş yeni SVG etkinlik afişi.

## Görsel dil ve görseller

Hocamın hazırladığı temel oyunun low-poly görsel kimliğini korudum. Oyunun eğlenceli görünmesini ve tarayıcıda akıcı çalışmasını amaçladım; bu nedenle gerçekçi ve ağır grafikler yerine mevcut sade 3B tarzını geliştirdim. Arayüzün ana renkleri koyu `#1d1a16`, krem `#f7f0e1`, altın sarısı `#ffcc33` ve mercan `#e2553a` renkleridir. Ana arayüzde **Barlow Condensed**, bağımsız Arena arayüzünde **Arial** kullanılır.

Altı öğrenci afişi `public/ogrenci/` klasöründedir: `ornek-afis.png`, `garaj-afis.svg`, `sportif-arena.svg`, `parkur-yarismasi.svg`, `kampusu-kesfet.svg` ve `arkadaslarinla-oyna.svg`. İlk katkı afişi, oyunun ekran görüntüsü temel alınarak ChatGPT desteğiyle görsel olarak düzenlendi. Beş yeni afiş ise internetten hazır görsel alınmadan, yapay zekâ desteğiyle yazılan vektör kodu ve metinlerle SVG olarak üretildi. Dört özel araç modeli projedeki üretim betiğiyle, kullanıcı fotoğrafları yalnızca görsel referans olarak kullanılarak oluşturuldu.

**Gerçek görsel promptu örneği:** “Beş görsel birbirinden farklı ve özgün olsun. Oyunun mevcut low-poly görsel kimliğine uyumlu olsun. Ana renkler #1d1a16, #f7f0e1, #ffcc33 ve #e2553a olsun.”

## Teknolojiler ve yayın

- **React ve React DOM:** menüler ve oyun arayüzü.
- **Three.js:** 3B sahne ve çizim.
- **React Three Fiber ve Drei:** Three.js sahnesini React bileşenleriyle kurma ve 3B yardımcı bileşenler.
- **Zustand:** oyun ve arayüz durumu.
- **TypeScript:** kaynak kodun tür denetimi.
- **Vite:** geliştirme sunucusu ve üretim derlemesi.
- **Node.js:** çevrimiçi oda ve oyun eşitleme sunucusu.

GitHub Pages, derlenmiş statik oyunu sunar ve Node.js sunucusu çalıştırmaz. Bu yüzden çevrimiçi oda hizmeti ayrı olarak Render’da çalışır. Mevcut kaynakta yedi çalışma zamanı ve yedi geliştirme bağımlılığı bulunur. Kayıtlı paket karşılaştırmasında Arena 23.3 için yeni npm bağımlılığı eklenmediği görülür; ancak öğretmenin en eski sürümündeki paket listesi ayrı olarak doğrulanamadığından hangi paketlerin temel oyundan geldiğini kesin ayırmak ve üç kütüphane koşuluna uyulduğunu iddia etmek mümkün değildir.

## Yapay zekâ ile çalışma ve tasarım kararları

ChatGPT ve GitHub Copilot’tan fikirleri geliştirme, kodlama, hata ayıklama, test ve yayınlama aşamalarında destek aldım. ChatGPT, ilk katkı afişinin görsel düzenlemesine ve beş SVG afişin vektör kodu/metin çalışmalarına da destek verdi. Geliştirme notlarında Antigravity kaynak paketinin kullanıldığı da kayıtlıdır. Proje fikirlerini belirleme, özellik seçme, prompt hazırlama, oyun içinde deneme, hata bildirme ve son tasarım kararları bana aittir; yapay zekâ oyunun tamamını tek başına üretmedi.

En çok işe yarayan promptlarım:

1. “C tuşuna basıldığında 12 karakterli seçim ekranı açılsın; oyun ilerlemesi sıfırlanmadan karakter değiştirilebilsin.”
2. “Online lobi sistemi daha anlaşılır, kolay kullanılabilir ve stabil hale getirilsin.”
3. “Oyunun tamamı kapsamlı otomatik testlerden ve gerçek multiplayer kontrollerinden geçirilsin.”

İlk karakter değiştirme sisteminde `C` tuşu yalnızca Mert ve Zeynep arasında geçiş yapıyordu. Ayrıca kayıtlı oyuna farklı karakterle dönünce seçilen karakter uygulanmıyordu. Oyunda denedikten sonra 12 karakterli seçim ekranı açılmasını ve karakter değişirken konumun, görevlerin ve diğer ilerlemenin korunmasını istedim.

En önemli tasarım değişikliğim online lobi menüsünü yeniden düzenlemek oldu. İlk arayüzü karışık bulduğum için lobi kurma, katılma, oda kodu paylaşma ve birlikte etkinlik başlatma adımlarını daha anlaşılır hale getirdim. Kabul etmediğim önerilerden biri, low-poly dünyayla uyuşmayan gerçekçi afiş tasarımlarıydı; bunun yerine oyunun ekran görüntüsünden uyarlanan ve mevcut görsel kimliği koruyan katkı afişini tercih ettim.

## Zorluklar ve öğrendiklerim

Oyuncu hareketi, kayıt sistemi, kamera, araçlar ve ağ bağlantılarının birbiriyle uyumlu çalışması önemli bir zorluktu. Bu süreçte sürüm yönetimi, yedek alma ve otomatik testlerin değerini öğrendim. Ayrıca GitHub Pages’in statik dosyaları sunduğunu, çevrimiçi multiplayer için ayrı bir Node.js sunucusu gerektiğini deneyimledim.

## Testler ve yayın

Önceki Arena 23.3 FINAL sürümünde 107 otomatik testin ve üretim derlemesinin başarılı olduğu bildirilmişti. Arena 23.3.1’de `npm ci`, `npm run build` ve `TUM-TESTLER.cmd` çalıştırıldı; **11 test grubunun tamamı geçti**.

Arena 23.3’te iki bağımsız oyun oturumuyla 2/8 lobi, karakter eşitleme, araç seçimi, sürücü-yolcu senkronizasyonu, botlu Kum Vadisi karşılaşması ve kampüse dönüş kontrol edildi. Test sırasında araç göstergesi `2/4` koltuk gösterdi; dört koltuğun tamamı ve iki aracın aynı anda bağımsız sürülmesi bu testte doğrulanmadı. Bu tam iki oyunculu test 23.3.1 afiş güncellemesinden önce yapıldı.

Arena 23.3.1 GitHub Pages’te ve mevcut Render hizmetinde yayımlandı. İki canlı sitede oyun ekranı açıldı ve beş yeni afişin her biri HTTP 200 ile yüklendi. Render sağlık kontrolü de HTTP 200 döndürdü. Bu güncellemede yeni oyun mekaniği eklenmedi.

## Kaynaklar ve lisanslar

- **OpenStreetMap:** kampüs haritası; ODbL 1.0 lisansı ve kaynak gösterimi gerekir.
- **Mapzen / Terrain Tiles:** arazi yüksekliği; `CREDITS.md` dosyasındaki gerekli kaynak gösterimi korunur.
- **Kenney Mini Characters:** karakter modelleri; CC0 1.0.
- **Barlow Condensed:** SIL Open Font License 1.1.
- **Kod:** proje kodu MIT lisanslıdır (`LICENSE`). `CREDITS.md`, Three.js, React, React Three Fiber, Drei, Zustand ve Vite için MIT lisansı belirtir; diğer paketlerin lisansları kendi paket kayıtlarından doğrulanmalıdır.
- **Öğrenci görselleri:** beş yeni SVG bu proje için oluşturuldu; ayrı bir açık lisans beyanı yoktur. `ornek-afis.png` için proje sahibi yalnızca bu proje ve yayında kullanım iznini doğrulamıştır.
- **Fenerbahçe bayrağı:** proje sahibi bu projede ve yayında kullanım iznini doğrulamıştır. Bu, hak sahibinin izni veya açık lisans kanıtı değildir; izin başka kullanımlara genellenmez.
- **Araç modelleri:** kaynak kodla üretilmiştir; referans fotoğraflar ve logolar oyun dosyalarına eklenmemiştir.

Ayrıntılı kaynak ve izin kayıtları [`CREDITS.md`](CREDITS.md) dosyasındadır.
