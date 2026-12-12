# AGENTS.md — Şile Hikâyeleri – ArenaSile

Bu yönerge, teslim deposunda çalışan geliştirici ve yapay zekâ araçları içindir. Değişiklikten önce okuyun.

## Proje

Şile kampüsünde geçen, tarayıcıda oynanan düşük poligonlu 3B açık dünya oyunudur; oyuncu yürür, araç kullanır, görev yapar ve kampüsü keşfeder. Öğrencinin geliştirmeleri temel tek oyunculu oyunu korur; ayrıca kampüsten ayrı kurgusal Arena, botlar ve çevrimiçi etkinlikler içerir.

## Tarz

- Mevcut low-poly kampüs, kamera, arayüz düzeni, kontroller ve görsel kimliği koruyun; istenmedikçe tasarımı veya oyun mekaniklerini değiştirmeyin.
- Kampüs ilerlemesi ile bağımsız kurgusal Arena modunu ayrı tutun. Çatışma, botlar ve çok oyunculu sistem mevcut özelliklerdir; kaldırmayın.
- Oyun metinleri Türkçedir. Yeni arayüz metinlerini kısa, anlaşılır ve mevcut üslupla tutun.

## Renkler

Ana arayüzün `src/stil.css` dosyasındaki doğrulanmış renk değişkenleri:

- Koyu zemin: `#1d1a16`
- Krem metin: `#f7f0e1`
- Altın sarısı vurgu: `#ffcc33`
- Mercan vurgu: `#e2553a`

Bağımsız Arena arayüzünün farklı renkleri olabilir; bu paleti tüm ekranlara zorla uygulamayın.

## Yazı tipleri

- Ana oyun arayüzü: **Barlow Condensed** (`@fontsource/barlow-condensed`, SIL Open Font License 1.1).
- Bağımsız FPS/Arena arayüzü: **Arial**, sistemde yoksa `sans-serif` yedeği.

Yeni bir font eklemeden önce lisansını doğrulayın ve `CREDITS.md` dosyasına yazın.

## Teknolojiler

Kaynakta kullanılan çalışma zamanı bağımlılıkları ve amaçları:

- **React 19 / React DOM:** arayüz ve uygulama bileşenleri.
- **Three.js:** 3B sahne ve grafik altyapısı.
- **React Three Fiber:** Three.js sahnesini React bileşenleriyle kurma.
- **Drei:** React Three Fiber için 3B yardımcı bileşenler.
- **Zustand:** oyun ve arayüz durumu.
- **`@fontsource/barlow-condensed`:** yerel Barlow Condensed font dosyaları.
- **Node.js:** Render üzerinde çalışan çevrimiçi oda ve oyun sunucusu.

Geliştirme/derleme araçları: **Vite** geliştirme sunucusu ve paketleme; **TypeScript** tür denetimi; **`@vitejs/plugin-react`** React dönüşümü; **`@types/react`**, **`@types/react-dom`** ve **`@types/three`** ilgili kütüphanelerin TypeScript türleri; **`@resvg/resvg-js`** üretim betiklerinde SVG'yi görsele dönüştürme.

**En fazla üç kütüphane koşulu:** İlk izlenen kaynak paket tanımı ile Arena 23.3 sürümünün `package.json` dosyası karşılaştırıldığında bağımlılık listeleri aynıdır; Arena 23.3 yeni npm paketi eklememiştir. Depodaki ilk paket tanımı öğretmenin en erken kaynak sürümünü göstermediğinden, bu karşılaştırma mevcut paketlerin hangilerinin öğretmen sürümünden geldiğini tek başına kanıtlamaz. Şu an kaynakta 7 çalışma zamanı ve 7 geliştirme bağımlılığı bulunur. Sınır tüm paketleri kapsıyorsa proje mevcut haliyle üçü aşar; öğrenci tarafından eklenen yeni paket sayısı kısıtıysa bu sürümde yeni ekleme yoktur. Çalışan bağımlılıkları kaldırmayın; koşulun kapsamını öğretmenle netleştirin.

## Görseller ve izinler

- Temel oyunun kampüs, arazi ve çeşitli çevre öğeleri kodla üretilir. Kampüs verisi OpenStreetMap (ODbL 1.0), yükseklik verisi Mapzen/Terrain Tiles kaynaklıdır ve gerekli atıflar korunmalıdır. Kenney Mini Characters modelleri CC0 1.0'dır.
- Öğrenci katkıları arasında betikle üretilen dört araç modeli, kullanıcı görüntüsünden hazırlanan `public/ogrenci/fenerbahce-bayrak.png` ve oyun ekran görüntüsünden uyarlanıp ChatGPT desteğiyle düzenlenen `public/ogrenci/ornek-afis.png` bulunur.
- Bayrak ve afiş için proje sahibi yalnızca bu projede ve yayında kullanım iznini doğrulamıştır; bunlar açık lisanslı değildir ve izin başka kullanımlara genellenmez. Yeni görsel, model, ses veya yazı tipi eklenirse kaynağını ve lisans/izin kapsamını `CREDITS.md` dosyasına yazın; belirsiz hakla eklemeyin.
- Katkı afişindeki ChatGPT desteği, görselin bütünüyle yapay zekâ tarafından üretildiği anlamına gelmez. Oyunun bütününü yapay zekâ üretmiş gibi tanımlamayın.

## Yasaklar ve korunacaklar

- Lisansı veya kullanım izni doğrulanmamış varlık eklemeyin; gizli anahtar, parola, `.env` veya kişisel erişim bilgisi yayımlamayın.
- Kullanıcı istemedikçe oyunun tasarımını, tek oyunculu özelliklerini, çatışma/Arena modunu, botları, multiplayer sistemini, oyun parolasını, yayın adreslerini veya Render güvenlik ayarlarını değiştirmeyin.
- Kaynak gösterimlerini ve `CREDITS.md` kayıtlarını silmeyin ya da gizlemeyin. Gerçek kişi görüntüsü veya izinsiz marka/oyun varlığı eklemeyin.

## Her değişiklikte

- Mevcut oynanışı ve modlar arası ayrımı koruyun; mobil ekranlarda arayüzün kullanılabilir kalmasını sağlayın.
- Klavye ile gezinme, görünür odak, anlaşılır etiketler ve yeterli metin/zemin kontrastını gözetin.
- Düşük grafik ayarında performansı koruyun; hedef en az 50 FPS'tir. Her karede gereksiz nesne oluşturmayın ve gölge maliyetini artırmayın.
- Üretilmiş kampüs/arazi verisini elle değiştirmeyin; kaynak projede veri üretim betiklerini kullanın.
- Kaynak projede `npm ci` ve `npm run build` çalıştırın. Çevrimiçi sunucu değişikliklerinde `npm run online:test` ve mevcut ilgili otomatik testleri de çalıştırın. Tarayıcıda oyunu açıp konsol ve varlık yükleme hatalarını kontrol edin; yapılmamış testleri başarılı diye bildirmeyin.

## Yayın

- **GitHub Pages:** statik yayındır. Vite derlemesinin `dist` içeriği depo köküne alınır; `index.html` kökte bulunur ve göreli yollar kullanılır. Pages üzerinde Node.js sunucusu çalışmaz. Statik oyundaki çevrimiçi giriş mevcut Render adresine yönelir.
- **Render:** çevrimiçi oda ve eşitleme için Node.js sunucusunu ayrı çalıştırır. Pages dosyalarını yayımlamak Render sunucusunu güncellemez; Render dağıtımı da Pages derlemesini yayımlamaz. Var olan servis, adres, parola ve ortam değişkenleri korunmalı; gizli değerler Pages deposuna konmamalıdır.
