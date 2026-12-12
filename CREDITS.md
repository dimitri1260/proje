# Katkılar ve lisanslar

| Ne | Kaynak | Lisans |
| --- | --- | --- |
| Kampüs haritası (binalar, yollar, kapılar, alanlar) | © OpenStreetMap katkıda bulunanlar, Overpass API ile indirildi (`data/osm-raw.json`) | ODbL 1.0, https://www.openstreetmap.org/copyright |
| Arazi yüksekliği (`data/terrarium-14-*.png`, 9 karo; oyunda `src/veri/arazi.json`) | Mapzen / Tilezen "Terrain Tiles" (Terrarium biçimi), AWS Open Data: `https://s3.amazonaws.com/elevation-tiles-prod/terrarium/14/{9536..9538}/{6131..6133}.png` | Gerekli kaynak gösterimi aşağıda. Terrain Tiles birden fazla kaynaktan türetilir; her kaynak ve karonun lisansı ayrı ayrı doğrulanmadığından tek bir genel lisans beyanı yapılmıyor. |
| İnsan modelleri ve animasyonları (`public/varliklar/karakter/`) | Kenney, "Mini Characters" 2.0, https://kenney.nl/assets/mini-characters | CC0 1.0 |
| Araç dokusu (`public/varliklar/araba/Textures/colormap.png`) | Kenney, "Car Kit" 3.1, https://kenney.nl/assets/car-kit | CC0 1.0; yalnızca bu Kenney paketinden gelen doku için |
| Katkı/tanıtım afişi (`public/ogrenci/ornek-afis.png`) | Kullanıcı onaylı, oyun ekran görüntüsü referanslı ve ChatGPT ile düzenlenmiş tasarım | Proje sahibi bu proje ve yayında kullanım iznini doğruladı. Bu, hak sahibi izni veya açık lisans değildir; hak sahibinden ayrıca izin doğrulanmadı. |
| Yazı tipi: Barlow Condensed | Jeremy Tribby, Google Fonts; `@fontsource/barlow-condensed` paketi ile | SIL Open Font License 1.1 |
| NPM bağımlılıkları | Çalışma zamanı ve geliştirme paketlerinin eksiksiz doğrudan listesi aşağıdadır; kilitli geçişli paketler ayrıca özetlenmiştir | Paket bazında aşağıda |

Oyunun kodu MIT lisanslıdır (`LICENSE`); varlıklar ve veri yukarıdaki kendi lisanslarıyla gelir.

## NPM bağımlılıkları ve lisansları

Sürümler `package-lock.json` dosyasındaki kilitli sürümlerdir. Node.js, Render'da çevrimiçi sunucuyu çalıştıran ortamdır; `package.json` içinde bir NPM bağımlılığı değildir.

### Çalışma zamanı bağımlılıkları

| Paket | Sürüm | Kullanım | Lisans |
| --- | --- | --- | --- |
| `@fontsource/barlow-condensed` | 5.3.0 | Barlow Condensed yazı tipi dosyaları | SIL OFL 1.1 |
| `@react-three/drei` | 10.7.9 | React Three Fiber için 3B yardımcı bileşenler | MIT |
| `@react-three/fiber` | 9.8.2 | Three.js sahnesini React ile kurma | MIT |
| `react` | 19.3.1 | Arayüz bileşenleri | MIT |
| `react-dom` | 19.3.1 | React arayüzünü tarayıcıya bağlama | MIT |
| `three` | 0.187.0 | 3B sahne ve çizim | MIT |
| `zustand` | 5.1.0 | Oyun ve arayüz durumu | MIT |

### Geliştirme bağımlılıkları

| Paket | Sürüm | Kullanım | Lisans |
| --- | --- | --- | --- |
| `@resvg/resvg-js` | 2.6.2 | Betiklerde SVG'yi PNG görsele dönüştürme | MPL 2.0 |
| `@types/react` | 19.3.3 | React tür tanımları | MIT |
| `@types/react-dom` | 19.3.0 | React DOM tür tanımları | MIT |
| `@types/three` | 0.187.0 | Three.js tür tanımları | MIT |
| `@vitejs/plugin-react` | 6.3.1 | Vite için React eklentisi | MIT |
| `typescript` | 5.9.3 | Tür denetimi ve derleme | Apache 2.0 |
| `vite` | 8.4.1 | Geliştirme sunucusu ve üretim derlemesi | MIT |

`package-lock.json` 125 paket kaydı içerir; buna işletim sistemine özgü isteğe bağlı paketler de dahildir. Kayıtlardaki lisans metaverisi 85 MIT, 7 Apache-2.0, 25 MPL-2.0, 2 BSD-3-Clause, 4 ISC ve 1 OFL-1.1 bildirimi içerir. `webgl-constants@1.1.1` kaydında kilit dosyasının `license` alanı yoktur; kurulu paketin `LICENSE` dosyası ve README'si MIT lisansını belirtir.

**Üç kütüphane sınırı:** Mevcut kaynakta 7 çalışma zamanı ve 7 geliştirme bağımlılığı vardır. Depodaki ilk izlenen `package.json` bu bağımlılık listeleriyle aynıdır; ancak ilk kayıt öğretmenin en eski oyun sürümünü doğrulamaz. Bu nedenle hangi paketlerin öğretmen sürümünden geldiği ve öğrenci tarafından eklenen paket sayısı kesin belirlenemiyor. Koşul tüm doğrudan bağımlılıkları kapsıyorsa sayı üçü aşar; koşulun kapsamı doğrulanmış gibi sunulmamalıdır.

Oyunda kodla üretilenler (indirilmiş dosya yok): binalar ve pencere dokusu, yollar, çamlar, nizamiye,
gökyüzü, deniz, penguenler, radar, sesler, Türk bayrağı.

Referans görüntüleri: `fotograflar/` klasöründeki sokak görünümü ekran görüntüleri ve tanıtım fotoğrafları
yalnızca bakılarak (bina renkleri, kat sayıları, nizamiye) kullanıldı. Özgür lisanslı olmadıkları ve bazılarında
tanınabilir kişiler bulunduğu için oyuna, depoya ve yayına girmezler. Oyunda görünen fotoğraf kartları yalnızca
`kendi-fotograflar/` klasörüne konan, hakkı size ait fotoğraflardan oluşur (klasör yoksa kart yoktur).

Bilerek kullanılmayanlar: üniversitenin logosu, izinsiz marka adları/logoları, gerçek kişilerin yüzleri,
başka oyunlara ait ad, logo, yazı tipi, müzik ya da ses. Fenerbahçe bayrağı ve katkı afişi oyunda korunur.
Proje sahibinin bu proje ve yayına ilişkin onayı hak sahibinin izni değildir; bu varlıklar için açık lisans veya
hak sahibinden ayrıca doğrulanmış izin beyanı yapılmıyor. Bu onay başka marka veya varlıklara genellenmez.

## Öğrencilerin eklediği varlıklar

Projeyi geliştiren öğrenci, eklediği her görseli, modeli ya da sesi bu dosyaya bir satır olarak yazar: ne olduğu,
kaynağı ve lisansı. Kendi ürettiği görseller `public/ogrenci/` klasöründe durur ve ona aittir.

| Ne | Kaynak | Lisans |
| --- | --- | --- |
| Fenerbahçe bayrağı (`public/ogrenci/fenerbahce-bayrak.png`) | Kullanıcının paylaştığı bayrak ekran görüntüsünden kırpılıp düzleştirildi | Proje sahibi bu proje ve yayında kullanımını onayladı. Bu, hak sahibinin izni değildir; hak sahibinden ayrıca izin veya açık lisans doğrulanmadı. Bayrak mevcut oyunda korunur. |
| ArenaSile Garaj afişi (`public/ogrenci/garaj-afis.svg`) | Özgün SVG vektör tasarımı; garaj etkileşim alanı. Kompozisyon ve metin ChatGPT desteğiyle hazırlandı; dış görsel yok | Bu teslim için oluşturuldu; ayrı bir açık lisans beyanı yapılmıyor |
| Sportif Arena afişi (`public/ogrenci/sportif-arena.svg`) | Özgün SVG vektör tasarımı; Spor Salonu yanındaki etkinlik alanı. Kompozisyon ve metin ChatGPT desteğiyle hazırlandı; dış görsel yok | Bu teslim için oluşturuldu; ayrı bir açık lisans beyanı yapılmıyor |
| Parkur Yarışması afişi (`public/ogrenci/parkur-yarismasi.svg`) | Özgün SVG vektör tasarımı; parkur başlangıç alanı. Kompozisyon ve metin ChatGPT desteğiyle hazırlandı; dış görsel yok | Bu teslim için oluşturuldu; ayrı bir açık lisans beyanı yapılmıyor |
| Kampüsü Keşfet afişi (`public/ogrenci/kampusu-kesfet.svg`) | Özgün SVG vektör tasarımı; kampüs içi keşif güzergâhı. Kompozisyon ve metin ChatGPT desteğiyle hazırlandı; dış görsel yok | Bu teslim için oluşturuldu; ayrı bir açık lisans beyanı yapılmıyor |
| Arkadaşlarınla Oyna afişi (`public/ogrenci/arkadaslarinla-oyna.svg`) | Özgün SVG vektör tasarımı; Sosyal Merkez yakınındaki çevrimiçi buluşma alanı. Kompozisyon ve metin ChatGPT desteğiyle hazırlandı; dış görsel yok | Bu teslim için oluşturuldu; ayrı bir açık lisans beyanı yapılmıyor |

## Yükseklik verisi için zorunlu kaynak gösterimi

Arazi karoları Mapzen'in barındırdığı Terrain Tiles hizmetinden alınmıştır (Mapzen). Hizmetin istediği kaynak
gösterimi, olduğu gibi:

* ArcticDEM terrain data DEM(s) were created from DigitalGlobe, Inc., imagery and funded under National Science Foundation awards 1043681, 1559691, and 1542736;
* Australia terrain data © Commonwealth of Australia (Geoscience Australia) 2017;
* Austria terrain data © offene Daten Österreichs – Digitales Geländemodell (DGM) Österreich;
* Canada terrain data contains information licensed under the Open Government Licence – Canada;
* Europe terrain data produced using Copernicus data and information funded by the European Union - EU-DEM layers;
* Global ETOPO1 terrain data U.S. National Oceanic and Atmospheric Administration
* Mexico terrain data source: INEGI, Continental relief, 2016;
* New Zealand terrain data Copyright 2011 Crown copyright (c) Land Information New Zealand and the New Zealand Government (All rights reserved);
* Norway terrain data © Kartverket;
* United Kingdom terrain data © Environment Agency copyright and/or database right 2015. All rights reserved;
* United States 3DEP (formerly NED) and global GMTED2010 and SRTM terrain data courtesy of the U.S. Geological Survey.

Şile için karolar bu listedeki küresel kaynaklardan (SRTM / GMTED2010, kıyıda ETOPO1) ve Avrupa için EU-DEM'den türetilir.
Oyunda veri yumuşatılmış, yolların, binaların ve meydanların altında düzlenmiştir (`scripts/arazi-uret.mjs`).

Arena 08: Kum Vadisi geometrileri, kurgusal robotlar, enerji blaster modeli, arayüz ve sentezlenmiş sesler bu proje için kodla üretildi; harici oyun varlığı, haritası veya ses dosyası eklenmedi (MIT kod lisansı).

## Arena 10 varlıkları
- Özgün çöl şehri mimarisi ve prosedürel duvar/zemin dokuları: `src/fps/dekor.ts`, proje koduyla üretilir (MIT). Başka oyunlardan harita, model veya doku alınmadı.
- Arena avatarları: daha önce listelenen Kenney Mini Characters (CC0 1.0) modellerinin yeniden kullanımı.

Arena 22.5 • Dört araç modeli (`public/varliklar/araba/sedan.glb`, `hatchback-sports.glb`, `suv.glb`, `van.glb`) öğrenci tarafından `scripts/arac-uret.mjs` ile üretildi; Kenney Car Kit'ten alınmış modeller değildir. Referans fotoğraflar ve logolar GLB'lere eklenmedi. Üretim betiğinin kaynak kodu proje MIT lisansı kapsamındadır; bu kayıt ayrı bir lisans grant'i oluşturmaz ve Kenney CC0 bildirimi bu dört GLB'yi kapsamaz.

- `public/ogrenci/ornek-afis.png`: ArenaSile tanıtım/katkı afişi; kullanıcı tarafından onaylanan, oyun ekran görüntüsünden uyarlanan tasarım. Proje sahibi bu projede/yayında kullanımını onayladı; bu, hak sahibi izni veya açık lisans değildir ve başka kullanımlara izin vermez.

Arena 23.3.1: `public/ogrenci/ornek-afis.png` son onaylanan katkı afişiyle değiştirildi (Katkıda bulunan: Mert Cumhur Kelle; oyun ekran görüntüsü referanslı, ChatGPT ile düzenlendi).
