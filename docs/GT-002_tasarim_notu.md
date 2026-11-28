# GT-002 Tasarım Notu — usbc-3v3-psu (Rev A)

| | |
|---|---|
| **Proje** | usbc-3v3-psu — USB-C girişli 5 V / 3.3 V breadboard güç modülü |
| **Görev** | GT-002 — KiCad şematik |
| **Hazırlayan** | Umut Zeren |
| **Tarih** | 26.11.2026 |
| **Araç** | KiCad 10.0 |
| **Durum** | Tamamlandı |
| **Çıktılar** | `docs/usbc-3v3-psu.pdf` (şematik, A5), `docs/ERC.rpt` |
| **Önceki görev** | GT-001 — LTspice doğrulama (`docs/GT-001_tasarim_notu.md`) |

---

## 1. GT-001'e göre eklenenler

GT-001'de simüle edilen çekirdek devreye (D1 → U1 → LED'ler) şu bloklar eklendi:

```
J1 (USB-C) ─► F1 (PTC) ─► TP1 ─► D1 ─► +5V ─► U1 ─► +3V3 ─► J2 (header)
   │ CC1/CC2                         C1 │         │ C2
   └ R4, R5 → GND                       D2/R2     D3/R3
```

| Blok | Parçalar | Amaç |
|---|---|---|
| USB-C giriş | J1, R4, R5 | Kaynağın VBUS'u açması için sink tanıtımı |
| Aşırı akım koruması | F1 | Kısa devrede kart ve kablo koruması |
| Çıkış | J2 | Breadboard'a 5 V ve 3.3 V |
| Test | TP1, TP2 | Prototip ölçümü |

Ayrıca çalışma koşulları netleştirildi: **toplam çıkış yükü ≤ 500 mA** (+5V ve +3V3 birlikte), **VBUS kapasitansı ≤ 10 µF**.

---

## 2. Malzeme listesi (BOM)

| Ref | Değer | Üretici | MPN | Footprint |
|---|---|---|---|---|
| J1 | USB-C power-only 6P | GCT | USB4125-GF-A-0190 | USB_C_Receptacle_GCT_USB4125-xx-x_6P_TopMnt_Horizontal |
| R4, R5 | 5k1 | Generic | 0805 %1 | R_0805_2012Metric |
| F1 | 750 mA PTC | Thinking | KLM3S075RY | Fuse_1206_3216Metric |
| D1 | SS14 | onsemi | SS14 | D_SMA |
| C1 | 10 µF / 25 V tantal | KEMET | T495C106K025ATE300 | CP_EIA-6032-28_Kemet-C |
| U1 | AMS1117-3.3 | Advanced Monolithic Systems | AMS1117-3.3 | SOT-223-3_TabPin2 |
| C2 | 22 µF / 25 V tantal | KEMET | T495D226K025ATE200 | CP_EIA-7343-31_Kemet-D |
| D2 | Kırmızı LED | FORYARD | SAVLS-0805URC | LED_0805_2012Metric |
| R2 | 1k3 | Generic | 0805 %1 | R_0805_2012Metric |
| D3 | Sarı-yeşil LED | Everlight | 17-21/G6C-FM1N2B/4T | LED_0805_2012Metric |
| R3 | 680 | Generic | 0805 %1 | R_0805_2012Metric |
| J2 | 1×5 header | Generic | 2.54 mm pin header | PinHeader_1x05_P2.54mm_Vertical |
| TP1, TP2 | Test noktası | — | BOM dışı | TestPoint_Pad_D1.5mm |

---

## 3. Tasarım kararları

### 3.1 J1 — Power-only 6 pinli USB-C soket
- **Seçim:** GCT USB4125-GF-A-0190. Yatay montaj, 3 A, 20 000 takma döngüsü, SMD sinyal pinleri + THT gövde bacakları.
- **Neden 6P, 16P değil:** Kart yalnızca güç modülü; D+/D− kullanılmıyor. Gereksinimi karşılayan en basit parça seçildi. Bedeli: ileride USB veri hattı eklenemez.
- **Neden `-0190` sürümü:** GCT çiziminde gövde bacağı uzunluğu "S" iki seçenekli: 1.00 mm (1.0 mm PCB için) ve 1.90 mm. Standart 1.6 mm PCB kullanıldığından 1.90 mm seçildi; bacak alttan çıkar, sağlam lehimlenir. Breadboard modülü sürekli takılıp çıkarılacağı için mekanik dayanım önemli.
- **Pin eşleşmesi:** A5 = CC1, B5 = CC2, A9/B9 = VBUS, A12/B12 = GND, SHELL = GND (üretici tablosu). KiCad sembolüyle uyumlu.
- **SHIELD → GND:** Üretici pin tablosuna göre.
- **Yan fayda:** D+/D− bulunmadığı ve CC'de yalnızca Rd olduğu için QC/PD adaptörler gerilimi 5 V'un üzerine çıkaramaz (pazarlık kanalı yok).
- **Reddedilenler:** USB4125-GF-A (1.00 mm bacak, 1.6 mm PCB için kısa); CONNFLY DS1144-11-6FV8BNR0 (muhtemelen dikey montaj; KiCad footprint'i yok).

### 3.2 R4, R5 — CC dirençleri (Rd = 5.1 kΩ)
- **Gerekçe:** USB-C kaynakları VBUS'u ancak CC hattında bir sink gördüklerinde açar. Kaynak CC'ye bir pull-up (Rp), sink bir pull-down (Rd) bağlar; ikisi bir gerilim bölücü oluşturur.
- **Neden 5.1 kΩ:** Kaynak tarafında Rp değeri, kaynağın verebileceği akımı kodlar. 5 V'a bağlı Rp ile CC gerilimi:

  | Kaynak bildirimi | Rp | V_CC |
  |---|---|---|
  | Default USB | 56 kΩ | 0.42 V |
  | 1.5 A | 22 kΩ | 0.94 V |
  | 3.0 A | 10 kΩ | 1.69 V |

  Rd = 5.1 kΩ, bu üç seviyenin birbirinden, açık hattan (sink yok, ~5 V) ve e-marker'lı kablonun Ra direncinden (~1 kΩ) ayırt edilebilmesini sağlar. Bu kart CC gerilimini okumadığı için Default USB Power varsayar.
- **CC1 ve CC2 ayrı dirençlerle bağlandı:** Ortak tek direnç kullanılırsa, e-marker'lı kablolarda kaynak Rd ∥ Ra görür, cihazı ses aksesuarı sanar ve VBUS'u açmaz (bilinen örnek: Raspberry Pi 4 Rev 1.1).
- **Kaynaklar:** SparkFun USB-C Breakout şematiği; Infineon "Termination Resistors Required for the USB Type-C Connector"; Nordic nPM1300 datasheet.

### 3.3 F1 — PTC sigorta, I_hold = 750 mA
- **Seçim:** Thinking KLM3S075RY (1206, I_hold 0.75 A, I_trip 1.5 A, 6 V).
- **Neden 500 mA değil:** Tam yükte giriş akımı ≈ 509 mA. PTC'nin tutma akımı sıcaklıkla düşer; 500 mA'lik bir sigorta normal çalışmada atabilir. Sigortanın görevi kısa devreyi kesmek, normal yükü kesmek değil.
- **Sıcaklık doğrulaması (datasheet):** I_hold 40 °C'de 0.64 A, 60 °C'de 0.53 A → 50 °C'de ≈ 0.585 A. 509 mA'e karşı ~%15 pay.
- **Seri düşüm:** Yeni parça (Ri = 0.017 Ω) ≈ 9 mV; bir kez attıktan sonra (R1max = 0.180 Ω) ≈ 92 mV. Dropout riskine eklendi (§5).
- **PCB notu:** Derating sigortanın **yerel** sıcaklığına göre geçerli; F1 sıcak çalışan U1'den uzağa yerleştirilecek.
- **ERC notu:** Polyfuse sembolünün footprint filtresi `*polyfuse*`/`*PTC*` arıyor; genel `Fuse_1206_3216Metric` atandı ve uyarı bilinçli olarak exclude edildi.

### 3.4 D1 — SS14 (SMA), B5819W (SOD-123) yerine
- Kayıp P ≈ 0.19 W, ortam 50 °C, Tj maks. 125 °C:

  | Parça | RθJA | Tj @ 50 °C |
  |---|---|---|
  | SS14 (onsemi / Vishay) | 88 °C/W | ≈ 67 °C ✅ |
  | B5819W (iyi üretici) | 200 °C/W | 88 °C |
  | B5819W (kötü üretici) | 625 °C/W | ≈ 169 °C ❌ |

- **Ders:** "B5819W" ve "SS14" jenerik parça numaralarıdır; onlarca üretici farklı termal değerlerle üretir. BOM'da yalnızca MPN değil, **üretici** de belirtilmeli ve o üreticinin datasheet'i esas alınmalı.

### 3.5 C1 — 10 µF tantal (giriş)
- **Değer:** USB 2.0, takma anında VBUS'ta en fazla 10 µF kapasitansa izin verir (ani akım sınırı). "C1 ile C2 aynı parça (22 µF) olsun" önerisi bu nedenle reddedildi.
- **Tip:** Girişte ESR kararlılık için kritik değil (LDO döngüsü çıkışta). Seramik kullanılabilirdi, ancak seramik + kablo endüktansı takma anında LC rezonansıyla VBUS'u ~2 katına kadar zıplatabilir; tantalın ESR'si bu salınımı sönümler.
- **Seri:** C2 ile aynı seri (KEMET T495), 25 V → 5 kat gerilim payı.

### 3.6 J2 — Ters takmaya dayanıklı 1×5 header
- **Sorun:** İlk pin sırası (+5V, +3V3, GND, GND) ters takılırsa kullanıcının devresi ters polariteyle beslenir.
- **Değerlendirilen seçenekler:**

  | Seçenek | Pinler | Ters takılınca |
  |---|---|---|
  | A (4 pin) | GND, +3V3, +5V, GND | GND yerinde (ters polarite yok), ama 3V3 ↔ 5V yer değiştirir |
  | **B (5 pin)** | **GND, +3V3, +5V, +3V3, GND** | **Pinout birebir aynı** |

- **Karar:** B. Bir pin fazla, kart biraz uzun; karşılığında ters takma tamamen zararsız. Hata önleyici tasarım (poka-yoke) örneği.

### 3.7 Test noktaları — TP1 = VBUS_F, TP2 = GND
- +5V, +3V3 ve GND J2 üzerinden zaten erişilebilir; bu netlere ayrı test noktası konmadı.
- **VBUS_F** (F1 ile D1 arası) başka türlü erişilemeyen tek ara net. Buradan:
  - VBUS − VBUS_F → F1 düşümü
  - VBUS_F − +5V → D1'in gerçek Vf'si
  
  ölçülerek §5'teki dropout riski prototipte doğrulanacak.
- Test noktaları bakır pad; BOM dışında (Exclude from BOM).

---

## 4. Elektriksel kural kontrolü (ERC)

**Sonuç:** 0 hata, 0 uyarı, 1 gerekçeli istisna (`docs/ERC.rpt`).

| Bulgu | Neden | Çözüm |
|---|---|---|
| "Input Power pin not driven" (+5V) | +5V, D1'in pasif katodundan besleniyor | PWR_FLAG |
| "Input Power pin not driven" (GND) | GND, J1'in pasif pininden geliyor | PWR_FLAG |
| TP1/TP2 footprint yok | Atama unutulmuş | `TestPoint_Pad_D1.5mm` atandı |
| F1 footprint filtresi | Genel 1206 fuse footprint'i | Exclude (gerekçeli) |
| 4 yollu bağlantı (+5V, +3V3) | Güç sembolü T-bağlantı üstünde | Sembol kaydırıldı |

**Notlar:**
- +3V3 hata vermedi, çünkü U1'in VO pini "power output" tanımlı.
- PWR_FLAG yalnızca gerçekten dışarıdan veya pasif bir eleman üzerinden beslenen hatlara konuldu; hata susturmak için kullanılmadı.
- Varsayılan olarak kapalı "footprint filtresi" ve "dört bağlantı noktası" kontrolleri açıldı. Footprint kontrolü, test noktalarındaki **gerçek bir eksiği** yakaladı.

### BOM review (ERC'nin yakalayamadığı)
C2'nin MPN'i **T495D** (Case D, 7.3 × 4.3 mm) iken footprint olarak **Case C** (6.0 × 3.2 mm) atanmıştı. İki footprint de tantal filtresine uyduğu için ERC bu hatayı görmez. MPN ve footprint sütunları yan yana karşılaştırılarak bulundu ve düzeltildi.

---

## 5. Açık noktalar ve riskler

| # | Risk | Durum / Plan |
|---|---|---|
| R1 | **Dropout payı dar.** USB 4.75 V'ta %1 regülasyon noktasına sim'de ~70 mV pay; F1 (atma sonrası 92 mV), kablo düşümü (50–100 mV), D1 maks. Vf ve model farkı aynı anda gerçekleşirse 3V3 regülasyon dışına düşer | Rev A'da kabul. Prototipte TP1 ile ölçülecek. Rev B: düşük dropout'lu LDO veya PMOS ters akım koruması (Kart 3) |
| R2 | **USB akım bütçesi.** Tam yükte ≈ 509 mA; Default USB 500 mA sınırını ~%2 aşıyor | Kabul edilen sapma. Tam uyum gerekirse çıkış ≤ 490 mA olarak tanımlanır |
| R3 | J1 Özdisan'da yok; JLCPCB montaj kütüphanesinde yok | LCSC'den tedarik, elle lehim |
| R4 | F1 için genel 1206 footprint kullanıldı | PCB öncesi footprint doğrulamasında pad ölçüleri kontrol edilecek |

---

## 6. PCB'ye (GT-003) aktarılacaklar
- U1 tab altında ve alt yüzde **+3V3** bakır alanı + termal via (hedef θJA ≈ 65 °C/W). Tab = VOUT, **GND'ye bağlanmaz**.
- F1, U1'den uzakta.
- C1 ve C2, U1'in VI ve VO pinlerine yakın.
- LED katotları doğrudan GND via'sı.
- J2'nin her pininin yanına serigrafi etiketi.
- TP1 ve TP2 prob erişimine uygun konumda.
- **Footprint doğrulama** (PCB öncesi): J1, F1, D1, U1, C1, C2, D2/D3, J2.

---

## 7. Sonuç
Şematik, GT-001'de doğrulanan devreyi USB-C giriş katı, aşırı akım koruması, ters takmaya dayanıklı çıkış ve test noktalarıyla tamamlamaktadır. Tüm parçalar üretici ve MPN düzeyinde belirlenmiş, ERC temiz geçmiş, BOM–footprint tutarlılığı kontrol edilmiştir. Bir sonraki adım **GT-003: PCB tasarımı**dır.
