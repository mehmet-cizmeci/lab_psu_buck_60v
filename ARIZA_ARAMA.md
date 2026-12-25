# Devreye alma ve arıza arama kılavuzu

Lab güç kaynağı buck modülü (TL494 + IR2101) için ölçüm referansı. Değerler şemadan hesaplanmış, işaretli olanlar (✔) gerçek kartlarda ölçülmüştür.

**İçindekiler:** [Güvenlik](#güvenlik) · [İlk enerji](#ilk-enerji-sırası) · [Referans gerilimler](#referans-gerilimler) · [Belirtiye göre arama](#belirtiye-göre-arama) · [Koruma kilidi](#koruma-kilidi-nasıl-çözülür) · [Gerçek arızalar](#gerçek-kartlarda-çıkan-arızalar) · [Panel ölçeri](#panel-voltampermetresi) · [Bilinen sınırlar](#bilinen-sınırlar)

## Güvenlik
- Kartta 70 V DC'ye kadar gerilim bulunur. Parça sökerken enerjiyi kesin ve kondansatörlerin boşalmasını bekleyin.
- İlk denemeleri **akım sınırlı kaynakla** (0,2–0,5 A) ve 12–24 V girişle yapın. Kaynak sınıra giriyorsa sınırı yükseltmeyin, nedeni bulun.
- D2 veya C26 takılı değilken **ana girişe enerji vermeyin**.
- Osiloskobun toprak klipsini yalnız GND'ye bağlayın, SW'ye bağlamayın.
- **J3 yönü: pin 1 = GND (J1 tarafı), pin 2 = +.**

## İlk enerji sırası
Bu kontrolleri yapmadan ana girişi bağlamayın.

**1. Enerjisiz kontrol (multimetre)**

| Nereden – nereye | Beklenen | Değilse |
|---|---|---|
| +12 V – GND, +5 V – GND | Kısa devre yok | Lehim köprüsü, C19, C20, C27, C29 / C28 |
| J3 pin 2 – pin 1 | Kısa devre yok (önce şarj olur) | C1–C4 yönü, C5, C6, C7, C33, D12 |
| J2 pin 1 – pin 2 | Kısa devre yok | D4 yönü, C14 |
| C26'nın iki ucu | Kısa devre yok | C26 bozuk |
| U3 pin 2 – GND | ≈ 2,2 kΩ (R12) | U1 pin 9–10 veya U3 pin 2–3 lehim köprüsü |
| R2'nin iki ucu | ≈ 10 Ω | R2 |
| Q1 pin 1 – pin 3 | ≈ 10 kΩ (R3) | Q1 veya lehim köprüsü |
| U3 pin 6 – Q1 pin 3 | Bip | **SW teli** takılı değil |
| U1 pin 1 – R14'ün FB ucu | Bip | **FB teli** takılı değil |

**2. Yalnız J1'den 12 V** (pin 1 = GND, pin 3 = +12 V), ana giriş boş, iki pot sonuna kadar açık, çıkışta 1 kΩ yük. Aşağıdaki referans tablosunu sırayla ölçün.

**3. Ana giriş** 12–24 V, akım sınırlı. V potunu sıfırdan yavaşça açın. Çıkış, pot gerilimini izlemelidir (çıkış ≈ 24,5 × J7 pin 2).

**4. Yük:** önce küçük direnç, sonra 1, 2, 5, 10 A diye kademeli. Her kademede Q1, D2 ve L1 sıcaklığına bakın.

## Referans gerilimler
Siyah uç GND'de, DC kademesinde. 12 V girişte D11 yaklaşık 0,3–0,5 V düşürür.

### U1 – TL494
| Uç | Görev | Normal | Yanlışsa |
|---|---|---|---|
| 1 | Gerilim geri beslemesi (FB) | Çıkış ÷ 24,5 (12 V'ta ≈ 0,49 V) | FB teli, R13 (47 kΩ), R14 (2 kΩ), C22 |
| 2 | Gerilim ayarı | J7 pin 2 ile aynı ✔ | C30, R24, R15 |
| 3 | Hata yükselteci çıkışı | Tam güçte ≈ 0 V; ayar tutarken ≈ 0,5–3 V | Sürekli yüksekse gerilim veya akım devresi kısıyor |
| 4 | DTC (kilit) | ≈ 0 V | **≈ 9 V ise koruma kilitli** ✔ |
| 5 | Osilatör | ≈ 0–3 V testere dişi, ≈ 80 kHz | C17 (1 nF) |
| 6 | RT | ≈ 3,5 V | R10 (13,7 kΩ) |
| 7, 13 | GND | 0 V | Lehim |
| 8, 11, 12 | Besleme | ≈ 11,5 V | D11, R1, R41 |
| 9, 10 | PWM çıkışı | Tam güçte ≈ 8–10 V ortalama | R12, kısa devre, U1 |
| 14 | 5 V referans | 5 V | C21, C18, U1 |
| 15 | Akım ayarı | 0–2 V (2 V = 10 A) | J8, R26, R27, R21, R18, C31 |
| 16 | Akım ölçümü (IMON) | 0,2 V/A, yüksüz ≈ 0 V | U2, RS1, R7, R8 |

### U2 – LM2904
| Uç | Görev | Normal | Yanlışsa |
|---|---|---|---|
| 1 | IMON | 0,2 V/A, yüksüz ≈ 0 V | RS1 (`R010`), R6, R7 (1 kΩ), R8 (19,1 kΩ) |
| 5 | Koruma girişi | ≈ 0–0,1 V ✔ (yük varken IMON'u izler) | J7 pin 4, J8 pin 4, J9, R31, R20 |
| 6 | Koruma eşiği | **≈ 2,4 V** ✔ | **C32**, R33 (1,1 kΩ), R34 (1 kΩ) |
| 7 | Koruma çıkışı | ≈ 0 V | ≈ 10 V ise kilitli: pin 5, pin 6'dan yüksek |
| 8 / 4 | Besleme / GND | ≈ 11,5 V / 0 V | Lehim, parça yönü |

### U3 – IR2101 ve kapı
| Nokta | Normal | Yanlışsa |
|---|---|---|
| Pin 1 | ≈ 11,5 V | 12 V yolu |
| Pin 2 (PWM) | Tam güçte ≈ 8–10 V ortalama | Arıza U1 tarafında |
| Pin 8 – pin 6 arası | ≈ 10–11 V | **C26**, D10 yönü, U3 |
| Pin 7 (HO) | Yalnız 12 V testinde ≈ 8–10 V ortalama | U3; HO hattında kısa devre |
| Q1 kapı – source arası | Tam güçte ≈ 8–10 V ortalama | Q4 (BCP56) ile Q5 (BCP53) karışmış olabilir, R2 |

Pin 8–6 ölçümünde multimetrenin iki ucunu doğrudan bacaklara koyun. Çıkışta yük yokken bu gerilim ≈ 5–6 V'ta kalabilir.

### Konnektörler
| Nokta | Normal |
|---|---|
| J7 pin 1 | ≈ 2,4–2,5 V ✔ |
| J7 pin 2 | 0–2,5 V; **çıkış ≈ 24,5 × bu değer** |
| J7 pin 4, J8 pin 4 | 0 V |
| J8 pin 1 | ≈ 2 V |
| J8 pin 2 | 0–2 V; **akım sınırı ≈ 5 A × bu değer** |
| J9'un iki ucu | 0 V (termostat kapalı veya köprülü) |
| J10 | 0,2 V = 1 A |

## Belirtiye göre arama

| Belirti | Önce bakılacak yer |
|---|---|
| Çıkış yok, U3 pin 2 = 0 V | U1 pin 12, 14, 4, 3 sırasıyla. Pin 4 yüksekse [koruma kilidi](#koruma-kilidi-nasıl-çözülür) |
| Çıkış yok, U3 pin 2'de PWM var | U3 pin 8–6 gerilimi (C26, D10), SW teli, Q4/Q5 |
| Pot çevrilince çıkış değişmiyor | **Önce J3'te giriş gerilimini kartın üzerinde ölçün.** Çıkış girişten yüksek olamaz. Sonra I potunu ortaya alın ve J7 pin 2 ile U1 pin 2'yi karşılaştırın |
| Çıkış hep giriş gerilimine yakın | Geri besleme yok: FB teli, R13, R14 |
| Çıkış hep ≈ 0 V, pot ucu değişiyor | U1 pin 2 düşükse C30, R24, R15 |
| Kaynakta 31 V var, kartta 8 V | Kaynağın gerilimi de düşmüşse kart fazla akım çekiyor; düşmemişse jak, kablo veya klemens temassız |
| Yük bağlanınca kapanıyor, LED yanıp sönüyor | U2 pin 6 ve pin 5. **Atma akımı ≈ (pin 6 − pin 5) ÷ 0,2.** 2,4 V ve 0 V için 12 A |
| Kırmızı LED sürekli yanıyor | J7 pin 4, J8 pin 4, J9 bağlantısı; U2 pin 6 düşük |
| Motor yalnız yavaş açınca çalışıyor | Koruma erken atıyor: U2 pin 6 ≈ 2,4 V mu? |
| Ana giriş kapalı, çıkışta 7–8 V görünüyor | Arıza değil. 12 V'tan R3 üzerinden ≈ 1 mA sızar. R40 (2,2 kΩ 5 W) bunu hesapla ≈ 2 V'a indirir; pot sıfırlanınca da düşer |

## Koruma kilidi nasıl çözülür
U2'nin ikinci yarısı bir karşılaştırıcıdır: **pin 5, pin 6'dan yüksekse** pin 7 ≈ 10 V olur, R35 ve D7 üzerinden U1 pin 4'ü yükseltir ve PWM durur.

1. **Pin 6 ≈ 2,4 V mu?** Değilse C32'yi söküp yeniden ölçün. Düzelirse C32 bozuktur. Düzelmezse R33 ve R34.
2. **Pin 5 ≈ 0 V mu?** Değilse:
   - J7 pin 4'te gerilim varsa V potunun kontrol teli yok. Denemek için J7'de 3–4'ü köprüleyin.
   - J9'un iki ucunda da gerilim varsa I potunun kontrol teli yok (J8'de 3–4).
   - J9'un yalnız bir ucunda gerilim varsa termostat açık ya da takılı değil (J9'u köprüleyin).
   - Üçü de 0 V ise pin 1'i ölçün; yüksekse akım ölçümü hatalıdır (RS1, R7, R8).
   - Tel koptuğunda veya termostat açıldığında pin 5 ≈ 4–5 V olmalıdır (Rev 0.6, R29 ve R30 15 kΩ). Bağlantı tamamlanınca kart kendiliğinden yeniden çalışır.
3. İkisi de doğruysa ve pin 7 hâlâ ≈ 10 V ise U2 arızalıdır.

**Ayırma testi:** D7'nin bir ucunu kaldırın. PWM geliyorsa U1 sağlamdır. Bu hâlde koruma çalışmaz; yalnız 12 V ile deneyin ve D7'yi geri lehimleyin.

## Gerçek kartlarda çıkan arızalar
| Arıza | Belirti | Nasıl bulundu |
|---|---|---|
| **C26** (470 nF) kısa devre, iki kartta | Kapı sürülemez | Söküp kart dışında ölçerek |
| **C32** (100 nF) gerilim altında kaçak | Koruma 12 A yerine ≈ 0,7 A'de atıyor; motor kalkışında kapanma | U2 pin 6 = 0,14 V; sökünce 2,4 V. **Multimetrede sağlam görünüyordu** |
| **D8** ters (Rev 0.4 çizim hatası) | Kilit varken LED yanmıyor | U1 pin 4 = 9 V |
| Giriş jakında temassızlık | Pot çevrilince çıkış 8 V'ta sabit | Kaynak 31 V, kart girişi 7,94 V |
| Panel ölçerinin kalın kabloları ters | Gerilim var, akım 0 | Kabloları yer değiştirince |

**Seramik kondansatörler:** Havyayı gövdeye değdirmeyin, parçayı bastırmayın, lehimden sonra kartı bükmeyin. Şüpheli kondansatörü enerjisiz ölçüme güvenmeden, bağlı olduğu noktanın **gerilimine** bakarak değerlendirin.

## Panel volt/ampermetresi
DSN-VC288 tipi (denenen kart: HW808-813 V3.0) akımı **eksi hattan** ve **tek yönde** ölçer.

| Kablo | Nereye |
|---|---|
| İnce kırmızı | J11 pin 1 (+5 V) |
| İnce siyah | J11 pin 2 (çıkış −) |
| Sarı | J11 pin 3 (çıkış +) |
| Kalın siyah | J2 pin 2 (çıkış −) |
| Kalın kırmızı | Yükün eksisi |

- Kalın kırmızıyı artıya bağlamayın, çıkış kısa devre olur.
- İnce siyahı kartın GND'sine bağlamayın; kartın akım ölçümü (RS1) devre dışı kalır.
- Farklı bir modelde önce ince siyah ile kalın siyah arasında bip olduğunu doğrulayın.

## Bilinen sınırlar
- **Rev 0.5 ve öncesinde kopma ve termostat koruması zayıftır:** R29 ve R30 47 kΩ iken koruma girişi hesapla ≈ 1,7–2,1 V'ta kalır, eşik ≈ 2,4 V'tur; kart kapanmayabilir. Rev 0.6'da ikisi de 15 kΩ'dur. Eski kartta 15 kΩ ile değiştirin veya üstlerine paralel 22 kΩ lehimleyin. Düzeltme hesapla doğrulandı, kart üzerinde henüz denenmedi. Termostat seçimi: [README](README.md#termostat-j9-ne-kullanılmalı).
- **Rev 0.5 ve öncesinin Gerber'lerinde lehim maskesi:** Delikli pedlerin çoğunda açıklık yoktur. Fabrika üretimi için Rev 0.6 dosyalarını kullanın.
- Kompanzasyon değerleri başlangıç değerleridir, yük basamağıyla doğrulanmamıştır.
