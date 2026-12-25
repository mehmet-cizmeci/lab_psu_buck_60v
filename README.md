# Lab güç kaynağı buck modülü — 0,8–60 V / 0–10 A

TL494 denetleyicili, IR2101 üst kapı sürücülü, asenkron (diyotlu) **buck** dönüştürücü kartı.
Laboratuvar güç kaynağının güç katı olarak tasarlandı: ön paneldeki iki pot ile **gerilim (CV)** ve **akım (CC)** ayarlanır.
İki kanallı bir kaynak için aynı karttan iki adet kullanılabilir.

![Kart üst yüz](gorseller/kart_3d_top.png)

| | |
|---|---|
| Giriş | 12–70 V DC (60 V çıkış için giriş ≥ 68 V) |
| Çıkış | 0,8–60 V (CV), 0–10 A (CC); en fazla ≈ 300 W |
| Yardımcı besleme | harici +12 V (denetleyici, sürücü, fan) ve +5 V (panel ölçeri) |
| Anahtarlama | ≈ 80 kHz, IRF3710 üst anahtar, MBR20200CT serbest diyot |
| Akım ölçme | 10 mΩ şönt + LM2904, IMON çıkışı 0,2 V/A |
| Kart | 120 × 55 mm, **tek katman** (alt yüz bakır), 1,6 mm FR4 |
| Tasarım | KiCad 10 — şema, kart, kütüphaneler, Gerber ve BOM bu depoda |

## Devre
- **Kontrol:** TL494'ün iki hata yükselteci kullanılır: biri gerilim (CV), biri akım (CC) döngüsü. Tek uçlu mod (pin 13 = GND).
- **Kapı sürücü:** IR2101 yalnız üst çıkışıyla (HO) kullanılır; BCP56/BCP53 emitör izleyici tampon kapıyı ≈ 1 A tepe akımla sürer.
- **Bobin (L1):** iki adet KT130-26 toroid nüve üst üste, 26 tur, ≈ 1,5 mm² emaye tel (10 A altında ≈ 75 µH). Sarım ve montaj: [L1 bobini](#l1-bobini-sarım-ve-montaj).
- **Korumalar:**
  - giriş sigortası F1 (6,3 A gecikmeli) ve tek yönlü TVS D12: giriş ters bağlanırsa TVS iletir, F1 atar;
  - çıkış sigortası F2 (10 A) ve ters diyot D4: çıkışa ters akü bağlanırsa F2 atar;
  - hızlı aşırı akım kesmesi (≈ 12 A, karşılaştırıcı → DTC), yumuşak başlatma;
  - sürgü (orta) teli koparsa ayar 0'a düşer; GND tellerinden biri koparsa çıkış kapanır (Rev 0.6, hesapla; kart üzerinde henüz denenmedi);
  - soğutucuya NC termostat girişi (J9).
- Asenkron yapı çıkıştan girişe akım basmaz; akü veya kondansatör bağlı çıkışta güvenlidir.
- Çıkış eksisi (OUT−) şönt üzerinden geçtiği için **şaseye bağlanmaz**; kanallar seri bağlanmaz.

Şemanın PDF'i: [uretim/lab_psu_buck_60v_sema.pdf](uretim/lab_psu_buck_60v_sema.pdf)

## Bağlantılar
| Konnektör | Pinler |
|---|---|
| J3 GİRİŞ 12–70 V | **1 = GND (J1 tarafı), 2 = +** |
| J2 ÇIKIŞ 0–60 V | 1 = +, 2 = − |
| J1 yardımcı besleme | 1 = GND, 2 = +5 V, 3 = +12 V |
| J7 V POT, J8 I POT | 10 kΩ lineer pot; 3 ve 4 numaralı pinler pot GND ucuna **ayrı tellerle** (kopma algılama) |
| J9 TERMOSTAT | NC termostat (70 °C, ör. KSD9700); [hangisi ve nasıl takılır](#termostat-j9-ne-kullanılmalı). Kullanılmıyorsa köprüleyin |
| J10 IMON | 0,2 V/A akım çıkışı (panel ölçeri veya mikrodenetleyici) |
| J11 METRE | panel volt/ampermetresi: 1 = +5 V, 2 = ÇIKIŞ−, 3 = ÇIKIŞ+ |
| J12 FAN | 12 V fan |

## Kart ve montaj
![Kart alt yüz](gorseller/kart_3d_bottom.png)

- Bakır yalnız **alt yüzde**; evde (toner/lazer) veya tek katman sipariş olarak üretilebilir. SMD parçalar alt yüzde, THT parçalar üst yüzde.
- Üst yüzdeki (F.Cu) yollar ve vialar **tel atlamalarını** gösterir; Gerber'e F.Cu basılmaz:
  - 6 kalın GND teli (1,5 mm delik): ≈ 17, 22, 27, 26, 7 ve 26 mm. Sonuncusu giriş GND'sini (J3) doğrudan C2/C4'e taşır; giriş akımı buradan geçtiği için 1,2–1,5 mm çaplı yalıtkanlı tel kullanın,
  - 4 ince sinyal teli (0,5 mm delik): SW ≈ 10 mm, VPOT_K ≈ 12 mm, DTC ≈ 20 mm, FB ≈ 12 mm.
- 0 Ω köprüler (R1, R37–R39 1206; R20, R21, R41 2512) SMD bölgesindeki yol geçişleridir.
- Q1 (IRF3710) ve D2 (MBR20200CT) kartın **altında yatık** durur; bacaklar 90° bükülür, sekmeler silikon ped + plastik burçla
  kart boyutundaki alüminyum plakaya bağlanır (sekmeler farklı potansiyelde, mutlaka izole edin). Plakanın üstüne SMD bölgesi için yalıtkan levha koyun.
- Güç yollarının maskesi açıktır; lehim ve bakır telle takviye edilebilir.

## L1 bobini: sarım ve montaj
| | |
|---|---|
| Nüve | 2 × KT130-26 (sarı-beyaz demir tozu toroid) üst üste, AL ≈ 162 nH/tur² |
| Tur sayısı | 26, **tek katman** |
| Tel | toplam kesit ≈ 1,5 mm²: 2 × 1,0 mm **veya** 4 × 0,7 mm emaye tel paralel (en fazla 5–6 A için 3 × 0,7 mm yeterli) |
| Tel boyu | tel başına ≈ 2 m (26 tur × ≈ 65 mm + iki uçta 10–15 cm pay); 4 × 0,7 mm için toplam ≈ 8 m |
| Endüktans | boşta ≈ 95–120 µH, 10 A altında ≈ 75 µH |

**Sarım**
1. İki nüveyi delikleri hizalı olarak üst üste yapıştırın veya bantlayın. Keskin kenarlar emayeyi çizmesin diye üstünü ve altını bir kat kapton veya kâğıt bantla sarın (kartta 70 V var).
2. Paralel telleri hafifçe birbirine bükün (metrede 15–20 büküm). Yan yana düz şerit hâlinde sarılırsa 26 tur tek katmana sığmaz.
3. Demetin nüve deliğinden her geçişi bir turdur. 26 turu deliğin iç yüzeyinde yan yana dizerek çevreye eşit dağıtın, yaklaşık 300°'ye yayın; başlangıçla bitiş arasında 30–40° boşluk kalsın.

**Montaj (yatay)**
1. Bobin kartın üst yüzüne yatık oturur. Silkscreen'de **1 = SW**, **2 = VOUT**; her uç için üç adet 2 mm delik vardır.
2. Sarımdaki boşluğu (başlangıç ve bitiş uçları) **1 (SW)** deliklerine bakacak şekilde çevirin ve SW ucunu en kısa yoldan indirin.
3. Diğer ucu bobinin dış çevresi boyunca yarım tur dolaştırıp **2 (VOUT)** deliklerine götürün. Uzun yolu VOUT almalıdır; SW ucu uzarsa gürültü yayar. Bu ucu J9 tarafındaki FB/DTC tel atlamalarından uzak kenardan geçirin ve üstüne makaron ya da ısıyla daralan kılıf geçirin. Nüve deliğinden geçmediği için tur sayılmaz.
4. Uçlarda 8–10 mm emayeyi kazıyın ve **her teli ayrı ayrı kalaylayın**. Telleri 2 + 1 + 1 ya da 2 + 2 olarak deliklere dağıtın ve alttan bol lehimle lehimleyin.
5. Bobinin altına birkaç nokta silikon sürerek karta yapıştırın.

**Kontrol:** iki uç arası ≈ 0 Ω (≈ 20 mΩ); LCR ölçerle kartta boşta ≈ 95–120 µH. Kalaylanmamış bir tel akım taşımaz, lehimden sonra bütün tellerin lehime gömüldüğüne bakın.

**Başka bir nüve kullanılacaksa:** sarı-beyaz (-26) veya yeşil-mavi (-52) demir tozu nüveler uygundur. Kırmızı (-2) nüvenin geçirgenliği çok düşüktür; boyasız siyah/gri ferrit nüve hava aralığı yoksa 10 A'de doyar, kullanmayın. Nüveye 10 tur deneme sargısı sarıp ölçün: AL (nH/tur²) = L (nH) / 100, tur sayısı N = √(110 000 / AL).

## Termostat (J9): ne kullanılmalı?

![Termostat modelleri, soğutucuya montaj ve J9 bağlantısı](gorseller/termostat.png)

**70 °C, NC (normalde kapalı), kendiliğinden geri kapanan bimetal termostat** kullanın. NTC veya PTC sensör **olmaz**; J9 ölçüm girişi değil, anahtar girişidir.

| | KSD9700 (önerilen) | KSD301 (vidalı seçenek) |
|---|---|---|
| Sipariş ederken | KSD9700, 70 °C, NC, 250 V 5 A | KSD301, 70 °C, NC, 250 V 10 A |
| Biçim | yassı, ≈ 20 × 7 × 3 mm, telleri hazır | yuvarlak, flanşlı, fiş uçlu |
| Açılma / geri kapanma | ≈ 70 ± 5 °C / ≈ 50 °C | ≈ 70 °C / üreticiye göre değişir |
| Montaj | termal macun ve kelepçeyle | flanşından vidayla |

- **NO (normalde açık) olanı almayın.** İlan başlığında "NC", "N.C." ya da "normally closed" yazmalı.
- **Yeri:** alüminyum soğutucuda, Q1 ile D2’nin arasında. Metal gövdeliyse ince silikon ped veya kapton bantla yalıtın.
- **Bağlantı:** iki ucu J9’a; yönü yoktur. Termostat kullanılmıyorsa J9’u köprüleyin.
- **Takmadan önce:** soğukken iki uç arası ≈ 0 Ω olmalı; sıcak hava veya havya yakınında ≈ 70 °C’de açılmalıdır.
- **Taktıktan sonra:** küçük bir yükle çalışırken termostatı J9’dan ayırın; çıkış kapanmalıdır. Kapanmıyorsa R29 ve R30’un 15 kΩ olduğunu kontrol edin (Rev 0.5 ve öncesinde 47 kΩ’dur, koruma güvenilir değildir).
- **Dikkat:** soğutucu ≈ 50 °C’ye soğuyunca termostat kapanır ve **çıkış kendiliğinden geri gelir**.

## Üretim dosyaları (`uretim/`)
| Dosya | İçerik |
|---|---|
| `lab_psu_buck_60v_gerber.zip` | Gerber (B.Cu, B.Mask, B.Paste, F/B.Silkscreen, Edge.Cuts) + delik dosyası |
| `gerber/` | aynı dosyalar açık hâlde |
| `BOM.csv` | malzeme listesi: üretici parça numarası, **Özdisan** ve **LCSC** stok kodları (`;` ayraçlı) |
| `BOM_JLCPCB.csv`, `CPL_JLCPCB.csv` | montajlı sipariş için LCSC kodlu BOM ve parça konum dosyası |
| `konum_alt_kicad.csv` | KiCad konum dosyası (alt yüz SMD) |
| `lab_psu_buck_60v_sema.pdf` | şema |

Stok kodları örnek olarak verilmiştir (Kasım 2026); sipariş öncesi stok ve fiyatı tedarikçiden kontrol edin.
Bazı Özdisan kodları stok durumuna göre seçilmiş **eşdeğer/muadil** parçalardır, `BOM.csv` "Not" sütununda belirtilmiştir:
- 1 µF 100 V kondansatörler (C5, C6, C7, C12, C13, C14, C33) için 0805 kılıf muadil: 1206 pedine ortalanarak lehimlenir.
- D12 için SMCJ100A (tek yönlü, aynı SMC kılıf). SMCJ85A bulunabiliyorsa o tercih edilir.
- 5×20 cam sigortaların **DC** anma değerini (≥ 80 V DC) veri sayfasından kontrol edin.

**Örnek maliyet (Kasım 2026, KDV ve kargo hariç):** kart üzerindeki malzemeler 1 kart için ≈ 12 USD,
10 kartlık alımda kart başına ≈ 8 USD. PCB, soğutucu, pot, panel ölçeri ve kasa hariçtir.

## KiCad
- KiCad 10 ile `lab_psu_buck_60v.kicad_pro` dosyasını açın.
- Karta özel semboller, footprint'ler ve 3D modeller `kutuphane/` altındadır (`lab_buck`); proje kütüphane tablosu bunları otomatik bulur.
  Diğer parçalar KiCad'in standart kütüphanelerindendir.
- Tasarım kuralları `lab_psu_buck_60v.kicad_dru` içindedir (hat ≥ 0,5 mm, dolgu–yol 1 mm, üst yüzde dolgu yok).
- DRC 0, ERC 0, şema–kart uyumu tam (Rev 0.6). DRC yalnız D4 ve D7 yazı çizgilerinin deliğe değdiğini bildiren 3 uyarı verir; Gerber’de bu çizgiler kırpılır.

## Test durumu
✅ **Test edildi, onaylandı** (25 Aralık 2026)

Rev 0.4 kartından iki adet kuruldu ve çalıştı:

| Denendi | Sonuç |
|---|---|
| Gerilim (CV) ve akım (CC) ayarı | Çalışıyor |
| 6 V 0,5 A DC motor, kalkış dâhil | Çalışıyor |
| 31 V giriş | Çalışıyor |
| 60 V çıkış | Çalışıyor |
| 10 A sürekli akım | Çalışıyor |
| Tam yükte ısınma | Uygun |
| Termostat koruması (J9) | Çalışıyor |
| Panel volt/ampermetresi (HW808-813 V3.0) | Çalışıyor |

**Henüz denenmedi:** yük basamağı (ani yük değişimi). Rev 0.5 ve 0.6 değişiklikleri (R40, ek GND teli, 15 kΩ koruma dirençleri, maske açıklıkları) hesap ve ERC/DRC ile denetlendi; bu sürümlerden kart henüz üretilmedi.

## İlk çalıştırma ve uyarılar
- **Adım adım devreye alma, entegre uçlarındaki referans gerilimler ve arıza arama: [ARIZA_ARAMA.md](ARIZA_ARAMA.md)**
- Kartta **70 V DC'ye kadar** gerilim ve yüksek akım vardır. İlk denemeyi akım sınırlı bir kaynakla, düşük giriş geriliminde yapın.
- Önce yardımcı beslemeyi (+12 V) verip TL494 osilatörünü ve kapı sinyalini kontrol edin, sonra ana girişi yavaşça yükseltin.
- Kompanzasyon değerleri başlangıç değerleridir; tezgâhta yük basamağı ile doğrulanmalıdır. L1 endüktansını DC öngerilim altında ölçün.
- Q1 ve D2 soğutucusuz çalıştırılmamalıdır.

## Sürüm
**Rev 0.6** (Aralık 2026)

## Lisans
Bu donanım tasarımı **CERN Open Hardware Licence Version 2 – Permissive (CERN-OHL-P v2)** ile lisanslanmıştır, bkz. [LICENSE](LICENSE).

İzan Mekatronik — https://www.izanmekatronik.com.tr

## Rev 0.6 değişiklikleri (25.12.2026)

| Değişiklik | Rev 0.4 / 0.5 kartı olanlar ne yapmalı |
|---|---|
| **Kopma ve termostat koruması güçlendirildi:** R29 ve R30 47 kΩ yerine **15 kΩ**. Tel koptuğunda koruma girişi hesapla ≈ 3,8–4,8 V olur, eşik ≈ 2,4 V'tur. Aşırı akım eşiği (≈ 12 A) değişmedi | R29 ve R30'u 15 kΩ ile değiştirin ya da her birinin **üstüne paralel 22 kΩ** lehimleyin (47 ∥ 22 ≈ 15 kΩ) |
| **Lehim maskesi açıklıkları eklendi:** bütün delikli pedler ve tel atlama delikleri | Evde maskesiz üretilen kartta gerek yok. Fabrikaya sipariş verecekseniz Rev 0.6 Gerber'lerini kullanın |

## Rev 0.5 değişiklikleri (25.12.2026)
| Değişiklik | Rev 0.4 kartı olanlar ne yapmalı |
|---|---|
| **D8 (kırmızı HATA LED'i) yönü düzeltildi** | LED'i baskının tersine, 180° çevirerek takın |
| **J3 yönü belgelerde düzeltildi: pin 1 = GND, pin 2 = +.** Kart ve üzerindeki yazı doğruydu, eski README tersini yazıyordu | Kart üzerindeki GND / +70V yazısına uyun |
| **R40 (2,2 kΩ 5 W taş direnç)** eklendi: boşta kaçak gerilimi düşürür | Direnci J2'nin 1 ve 2 numaralı uçları arasına bağlayın |
| **Giriş GND teli** eklendi: J3 GND'sinden C2/C4 eksisine 1,5 mm tel | J3 pin 1 ile C4'ün eksi bacağı arasına alttan yalıtkanlı kalın tel lehimleyin |

Devreye alma ve arıza arama: [ARIZA_ARAMA.md](ARIZA_ARAMA.md)
