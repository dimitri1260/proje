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

GitHub Pages, derlenmiş statik oyunu sunar ve Node.js sunucusu çalıştırmaz. Bu yüzden çevrimiçi oda hizmeti ayrı olarak Render’da çalışır. Mevcut kaynakta yedi çalışma zamanı ve yedi geliştirme bağımlılığı bulunur; doğrudan bağımlılıkların tam lisans listesi ve kilitli geçişli lisans özeti `CREDITS.md` dosyasındadır. Depodaki ilk izlenen paket tanımı bu sürümle aynı doğrudan bağımlılıkları içerir, ancak öğretmenin en eski sürümünü doğrulamaz. Hangi paketlerin temel oyundan geldiği ve öğrenci tarafından eklenen paket sayısı bu nedenle kesin belirlenemiyor. Koşul tüm doğrudan paketleri kapsıyorsa 14 bağımlılık üçü aşar; koşula uyulduğu iddia edilmemektedir.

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

Oyun öncelikli olarak bilgisayarda klavye ve fareyle oynanmak üzere geliştirilmiştir. Küçük ekranlarda ana menü
butonlarının üst üste binmesini engelleyen düzenleme ve GitHub Pages'te çevrimiçi lobi oluşturulurken Render
adresine yönlendirme düzeltmesi tamamlanmıştır.

GitHub Pages için doğrulanmış Lighthouse emülasyon sonuçları: masaüstünde Performance 59, Accessibility 100,
Best Practices 100 ve SEO 90; mobilde Performance 31, Accessibility 100, Best Practices 100 ve SEO 90.
Masaüstü 1350×940 ve mobil 412×823 emülasyonunda sırasıyla FCP 0,9 s / 3,9 s, LCP 1,6 s / 8,7 s,
TBT 1,19 s / 4,91 s ve CLS 0 / 0 ölçülmüş, bunlar gerçek telefon performansı değildir.

Düşük grafik 111–132 FPS örneği gerçek Chrome raporunda bulunmuştur. 144 FPS örnekleri eski otomatik/özel
raporlarda geçmektedir; cihaz modeli, CPU/GPU ve gerçek masaüstü konfigürasyonu belirtilmediği için 23.3.1
cihaz performansı olarak sunulmaz.

Arena 23.3’te iki bağımsız oyun oturumuyla 2/8 lobi, karakter eşitleme, araç seçimi, sürücü-yolcu senkronizasyonu, botlu Kum Vadisi karşılaşması ve kampüse dönüş kontrol edildi. Test sırasında araç göstergesi `2/4` koltuk gösterdi; dört koltuğun tamamı ve iki aracın aynı anda bağımsız sürülmesi bu testte doğrulanmadı. Bu tam iki oyunculu test 23.3.1 afiş güncellemesinden önce yapıldı.

Arena 23.3.1 GitHub Pages’te ve mevcut Render hizmetinde yayımlandı. İki canlı sitede oyun ekranı açıldı ve beş yeni afişin her biri HTTP 200 ile yüklendi. Render sağlık kontrolü de HTTP 200 döndürdü. Bu güncellemede yeni oyun mekaniği eklenmedi.

## Kaynaklar ve lisanslar

- **OpenStreetMap:** kampüs haritası; ODbL 1.0 lisansı ve kaynak gösterimi gerekir.
- **Mapzen / Terrain Tiles:** arazi yüksekliği; `CREDITS.md` dosyasındaki gerekli kaynak gösterimi korunur.
- **Kenney Mini Characters:** karakter modelleri; CC0 1.0.
- **Barlow Condensed:** SIL Open Font License 1.1.
- **Kod ve bağımlılıklar:** proje kaynak kodu MIT lisanslıdır (`LICENSE`). `CREDITS.md`, tüm doğrudan çalışma zamanı ve geliştirme paketlerinin lisanslarını, ayrıca kilitli geçişli lisans türlerini listeler; burada MIT, Apache 2.0, MPL 2.0, OFL 1.1, BSD-3-Clause ve ISC bulunur.
- **Öğrenci görselleri:** beş yeni SVG bu proje için oluşturuldu; ayrı bir açık lisans beyanı yoktur. `ornek-afis.png` için proje sahibinin bu proje ve yayındaki kullanım onayı, hak sahibi izni veya açık lisans değildir.
- **Fenerbahçe bayrağı:** mevcut oyunda korunur. Proje sahibinin bu projede ve yayında kullanım onayı vardır; bu, hak sahibinin izni veya açık lisans kanıtı değildir. Hak sahibinden ayrıca izin doğrulanmamıştır.
- **Araçlar:** dört özel GLB model öğrenci tarafından `scripts/arac-uret.mjs` ile üretildi; Kenney Car Kit modelleri değildir. Kenney CC0 bildirimi yalnızca `Textures/colormap.png` dokusuna uygulanır. Üretim betiğinin kodu MIT kapsamındadır; GLB çıktıları için CREDITS’te ayrıca belirtilmeyen bir lisans veya hak varsayılmaz.
- **Arazi:** Mapzen / Terrain Tiles kaynak gösterimleri korunur. Veriler birden fazla kaynaktan türetildiği için her karonun alt kaynak lisansı ayrı doğrulanmamış, tek bir genel lisans iddia edilmemiştir.

Ayrıntılı kaynak ve izin kayıtları [`CREDITS.md`](CREDITS.md) dosyasındadır.
