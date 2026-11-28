# GT-001 Tasarım Notu — usbc-3v3-psu (Rev A)

| | |
|---|---|
| **Proje** | usbc-3v3-psu — USB-C girişli 5 V / 3.3 V breadboard güç modülü |
| **Görev** | GT-001 — LTspice ile elektriksel doğrulama |
| **Hazırlayan** | Umut |
| **Tarih** | 25.11.2026 |
| **Durum** | Tamamlandı |

---

## 1. Kapsam

| Parametre | Değer |
|---|---|
| Giriş | USB-C VBUS, 4.75–5.25 V (USB 2.0 spesifikasyonu) |
| Çıkış 1 | +5V (ters akım diyotu sonrası, ham hat) |
| Çıkış 2 | +3V3, en fazla 500 mA |
| Göstergeler | +5V var (kırmızı), +3V3 var (sarı-yeşil) |
| Çalışma ortamı | **0 … +50 °C** (masa üstü / laboratuvar) |

**Kapsam dışı:** −40 … +85 °C çalışma. Gerekçe için bkz. §5. Bu sınıf termal tasarım müfredattaki Kart 2'de (28 V → 5 V buck) ele alınacaktır.

**Blok diyagram**

```
USB-C ─► F1 ─► D1 ─► +5V ──► U1 (AMS1117-3.3) ──► +3V3 ──► J2
                      │  C1                    C2  │
                      └─ R2 + D2 (kırmızı)         └─ R3 + D3 (sarı-yeşil)
```

---

## 2. Parça seçimleri

| Ref | Değer / Parça | Üretici P/N | Kılıf | Gerekçe | Kaynak |
|---|---|---|---|---|---|
| D1 | Schottky, 40 V / 1 A | 1N5819 eşdeğeri (SMD: B5819W / SS14) | — | Düşük Vf → LDO dropout payı. Sim: 0.37 V @ 509 mA | 1N5819 DS (onsemi) |
| U1 | LDO 3.3 V | AMS1117-3.3 | SOT-223 | Görev spesifikasyonu. Pin: 1 = GND, 2 = VOUT (tab), 3 = VIN | AMS1117 DS |
| C1 | 10 µF | — | — | LDO giriş kapasitörü + 5 V bulk | AMS1117 DS |
| C2 | 22 µF / 25 V tantal, ESR 200 mΩ | KEMET T495D226K025ATE200 | Case D (7343) | ESR kararlılık penceresi içinde (§4.3) | AMS1117 DS, KEMET T495 |
| D2 | Kırmızı LED, AlGaInP | FORYARD SAVLS-0805URC | 0805 | Vf ≈ 1.9 V @ 2 mA | D2 DS (Vf–I grafiği) |
| R2 | 1.3 kΩ | — | 0805 | (4.55 − 1.9) / 2 mA = 1325 Ω → E24 | Hesap |
| D3 | Sarı-yeşil LED, AlGaInP, 570–574.5 nm | EVERLIGHT 17-21/G6C-FM1N2B/4T | 0805 | Vf ≈ 1.9 V @ 2 mA, −40/+85 °C | D3 DS |
| R3 | 680 Ω | — | 0805 | (3.3 − 1.9) / 2 mA = 700 Ω → E24 | Hesap |

### LED akımı
Hedef **2–3 mA**. Datasheet'lerdeki 20 mA bir *test koşuludur*, sürüş hedefi değildir. Işık şiddeti akımla yaklaşık doğrusaldır; 2 mA bir gösterge için yeterli görünürlük sağlar ve güç bütçesine (özellikle LDO yüküne) yük olmaz.

| LED | R | Vf aralığı (2 mA) | Akım aralığı | Değişim |
|---|---|---|---|---|
| D2 (+5V) | 1.3 kΩ | 1.8–2.0 V | 2.12–1.96 mA | ~%8 |
| D3 (+3V3) | 680 Ω | 1.8–2.0 V | 2.21–1.91 mA | ~%15 |

---

## 3. Reddedilen alternatifler

| Konu | Alternatif | Neden reddedildi |
|---|---|---|
| D1 | Silisyum diyot (1N4007) | Vf ≈ 0.83 V. Çıkış nominal 5.00 V girişte bile %3 sınırının dışına düşüyor (§4.2) |
| C2 | Seramik MLCC (Samsung CL31B226KPHNNNE) | ESR ≈ birkaç mΩ → LDO sürekli osilasyona giriyor (§4.3, ESR = 0). Ayrıca X7R DC bias kapasitans kaybı |
| C2 | Standart tantal (AVX TAJA226K006RNJ) | ESR 3 Ω @ 100 kHz → yük basamağında çıkış 2.97 V sınırının altına iniyor. 6.3 V rating %50 derating sınırında |
| C2 | Low-ESR tantal 380 mΩ (KEMET T495C226K010ATE380) | Kabul edilebilirdi; soğukta ESR artışıyla üst sınıra pay az olduğu için 200 mΩ'luk parça tercih edildi |
| D3 | InGaN yeşil (Vf ≈ 2.8 V) | 3.3 V hattında dirençte yalnızca ~0.5 V kalıyor; Vf toleransı akımı ~%40 değiştiriyor |
| D3 | InGaN yeşili +5V'tan beslemek | LED +3V3'ün varlığını göstermez hâle gelir: LDO arızalı olsa da yanar. **Yanlış bilgi veren gösterge, hiç olmayandan kötüdür** |
| R3 | 750 Ω | Akım 2.00–1.73 mA, hedefin altına kayıyor |
| Termal | Bakır alanıyla 85 °C'de tam yük | Datasheet'e göre en iyi θJA 55 °C/W ve 2500 mm² (50×50 mm) iki yüzlü bakır gerektiriyor → breadboard modülü için aşırı tasarım (§5) |

---

## 4. Simülasyon sonuçları

**Araç:** LTspice 26.0.1 · **Dosya:** `sim/usbc-3v3-psu.asc` (temel durum = A1; A2/A3 komutları dosyada comment olarak)

**Model notları**
- U1: AMS1117 modeli yok → pin ve mimari olarak uyumlu **LT1117-3.3** kullanıldı.
- LED'ler: Kütüphanede uygun düşük akım LED modeli olmadığı için datasheet'e uydurulmuş model yazıldı:
  `.model LED_1V9 D(Is=1e-20 N=1.85 Rs=5)` → 2 mA'de 1.91 V, 20 mA'de 2.12 V.

### 4.1 A1 — DC çalışma noktası (`.op`)
Koşul: VBUS = 5.00 V, yük 500 mA (R1 = 6.6 Ω), C2 ESR = 0.2 Ω · Görsel: `sim/A1_op.png`

| Büyüklük | Değer |
|---|---|
| D1 düşümü | 0.370 V |
| V(+5V) — LDO girişi | 4.630 V |
| V(+3V3) | 3.298 V (−%0.06) ✅ |
| Yük akımı | 499.7 mA |
| D2 / D3 akımı | 2.09 mA / 2.03 mA ✅ |
| U1 GND (quiescent) akımı | 5.09 mA (DS: 5 tip / 11 maks) |
| Toplam giriş akımı | 508.9 mA — KCL kontrolü tutarlı |
| U1 kaybı | ≈ 0.69 W |
| D1 kaybı | ≈ 0.19 W |

### 4.2 A2 — Dropout taraması (`.dc V1 4.0 5.25 0.01`)
Koşul: yük 500 mA · Görseller: `sim/A2_dropout_schottky.png`, `sim/A2_dropout_silisyum.png`

| D1 | Çıkış −%1 (3.267 V) | Çıkış −%3 (3.201 V) | 4.75 V'ta (USB min) |
|---|---|---|---|
| 1N5819 (Schottky) | 4.680 V | 4.611 V | ✅ Regüle |
| 1N4007 (silisyum) | 5.143 V | 5.075 V | ❌ 5.00 V'ta bile sınır dışı |

İki diyot arasındaki ≈ 0.46 V fark, Vf farkına karşılık gelir. **Schottky seçimi simülasyonla doğrulanmıştır.**

### 4.3 A3 — Yük basamağı ve çıkış kapasitörü ESR taraması (`.tran`)
Koşul: yük 10 mA → 500 mA (1 µs), 2 ms sonra geri · Görseller: `sim/A3_esr_genis.png`, `sim/A3_esr_secilen.png`

**Geniş tarama**

| ESR (Ω) | Durum | vmin (V) | Undershoot (mV) |
|---|---|---|---|
| 0 | ❌ Sürekli osilasyon | 3.179* | 121* |
| 0.1 | ✅ | 3.237 | 63 |
| 0.5 | ✅ | 3.096 | 204 |
| 1 | ⚠️ Kararlı, 2.97 V altı | 2.956 | 344 |
| 2 | ⚠️ Kararlı, 2.97 V altı | 2.701 | 599 |

\* ESR = 0'da `.meas` değeri iyi görünüyor ama devre osilasyonda. **Otomatik ölçüm tek başına kararsızlığı göstermez; dalga şekliyle doğrulanmalıdır.**

**Seçilen parça etrafında tarama** (C2 = 200 mΩ maks.)

| ESR (Ω) | Senaryo | Durum | vmin (V) | Undershoot (mV) |
|---|---|---|---|---|
| 0.03 | Alt sınır testi | ✅ uzun sönümlü salınım | 3.244 | 56 |
| 0.05 | | ✅ | 3.244 | 56 |
| 0.1 | Sıcakta en kötü | ✅ | 3.237 | 63 |
| **0.2** | **Datasheet maks.** | ✅ | **3.201** | **99** |
| 0.4 | Soğukta en kötü | ✅ | 3.127 | 173 |

- Kabul kriteri: 3.3 V ± %10 → 2.97–3.63 V. En kötü durumda 2.97 V'a **157 mV** pay.
- Yük kalkışında overshoot ≈ 3.43 V (< 3.63 V) ✅
- Kararlı ESR penceresi ≈ 0.03 … 0.5 Ω. Seçilen parça sıcaklık aralığı boyunca pencere içinde kalıyor.

---

## 5. Termal hesap — U1 (SOT-223)

`Tj = T_ortam + P × θJA`, P = 0.69 W, Tj maks = 125 °C (termal kapanma 165 °C)

| Montaj | θJA | Tj @ 50 °C | Tj @ 85 °C |
|---|---|---|---|
| Datasheet standart | 90 °C/W | 112 °C ✅ | 147 °C ❌ |
| **Seçilen: tab altı + alt yüz bakır, termal via** | **≈ 65 °C/W** | **≈ 95 °C ✅** | 130 °C ❌ |
| 1000 mm² iki yüz (≈ 32×32 mm) | 60 °C/W | 91 °C | 126 °C ❌ |
| 2500 mm² iki yüz (≈ 50×50 mm) | 55 °C/W | 88 °C | 123 °C (pay yok) |

θJA değerleri AMS1117 datasheet Tablo 1'den (1.6 mm FR-4, 1 oz bakır).

**Karar ve gerekçe:** İlk hedef 85 °C'de tam yükte çalışmaktı. Datasheet verisi bunun yalnızca 50×50 mm iki yüzlü bakır alanla ve hiç güvenlik payı olmadan mümkün olduğunu gösterdi. Kart bir masa üstü modülü olduğu için çalışma ortamı **0 … +50 °C** olarak tanımlandı. Seçilen montajla Tj ≈ 95 °C, yani 30 °C pay var. Bakır alanı hiç büyütülmese bile Tj 125 °C'nin altında kalır.

**PCB'ye aktarılacak:** U1 tab'ı **VOUT'a** bağlıdır → tab altındaki bakır alan **+3V3 netinde** olacak, GND'ye bağlanmayacak.

---

## 6. Datasheet kontrolleri

| Parça | Kontrol | Sonuç |
|---|---|---|
| AMS1117 | Tj maks, θJA test koşulu | −40…125 °C; 90 °C/W (arka yüz düzlemli), bakıra göre 46…90+ °C/W; θJC 15 °C/W |
| AMS1117 | Dropout | 1.1 V tip / 1.3 V maks @ 0.8 A |
| AMS1117 | Çıkış kapasitörü | 22 µF katı tantal tüm koşullarda kararlı; **ESR aralığı verilmiyor** |
| D3 | Çalışma sıcaklığı | −40…+85 °C ✅ |
| 1N5819 | Ters kaçak akım | 1.0 mA @ 25 °C → 10 mA @ 100 °C (nominal 40 V'ta). Bu kartta ters gerilim ≤ 5 V → µA mertebesi, önemsiz |

---

## 7. Açık noktalar ve riskler

| # | Risk | Etki | Durum / Plan |
|---|---|---|---|
| R1 | **Dropout payı dar.** 5.00 V'ta U1 giriş–çıkış farkı 1.33 V; AMS1117 dropout maks 1.3 V. USB 4.75 V'ta sim payı ~70 mV. Kablo düşümü (50–100 mV), D1 maks Vf (0.5 A'de ~0.45–0.5 V) ve LT1117/AMS1117 model farkı bu payı tüketebilir | Düşük USB geriliminde 3V3 regülasyon kaybı | Rev A'da kabul. Rev B: düşük dropout'lu LDO veya PMOS ile ters akım koruması (Kart 3) |
| R2 | AMS1117 datasheet ESR aralığı vermiyor | Kararlılık belirsizliği | ESR taramasıyla simülasyonda doğrulandı (§4.3) |
| R3 | D2 çalışma sıcaklığı +80 °C ile sınırlı | 0…50 °C kapsamında yok | Geniş aralık gerekirse Everlight 17-21 kırmızı |
| R4 | D2 datasheet tutarsızlığı: tabloda 2.10 V, grafikte ≈ 2.25 V @ 20 mA | Akım hesabında belirsizlik | Hesap aralık olarak yapıldı |
| R5 | D3 Vf dağılımı geniş (1.75–2.35 V @ 20 mA) | Akım ≈ 1.8–2.4 mA | Gösterge için yeterli, kabul |
| R6 | Simülasyon LT1117 ile yapıldı | AMS1117 davranışı farklı olabilir | Prototipte ölçümle doğrulanacak |

---

## 8. Sonuç

Devre, tanımlanan kapsamda (0…50 °C, 500 mA, USB 4.75–5.25 V) elektriksel olarak doğrulanmıştır. Tüm parça seçimleri gerekçelendirilmiş ve alternatifleri kayda geçirilmiştir. Bir sonraki adım **GT-002: KiCad şematiği**dir.
