# GT-003 — PCB Tasarım Notu · usbc-3v3-psu (Rev A)

**Hazırlayan:** Umut Zeren · **Tarih:** 26–28.11.2026 · **Araç:** KiCad 9
**Girdi:** GT-002 şematiği (ERC temiz) · **Çıktı:** DRC temiz PCB, Gerber + drill paketi, 3D görseller

---

## 1. Kart özeti
| Özellik | Değer |
|---|---|
| Boyut | ≈ 33 × 24 mm |
| Katman | 2 katman, 1.6 mm FR-4, 1 oz (35 µm) bakır |
| Montaj | Üst yüz SMD (elle lehim) + J1 THT gövde bacakları; J2 alt yüzde |
| Kullanım | Breadboard'a yatık takılan güç modülü (J2 pinleri aşağı) |
| Çalışma ortamı | 0 … +50 °C |

## 2. Footprint doğrulama
- **Yöntem:** Standart kılıflarda (0805, 1206, SMA, SOT-223, EIA tantal) yalnızca pin/polarite kontrolü yapıldı. Standart dışı ya da üreticiye göre değişen parçalarda (J1, F1) pad ölçüleri datasheet ile karşılaştırıldı.
- **J1 (GCT USB4125-GF-A-0190):** Oval gövde deliği 0.6 × 1.2 mm, pad 1.1 × 1.7 mm. GCT'nin önerdiği PCB yerleşimiyle birebir aynı. ✅
- **F1 (KLM3S075RY):** Pad 1.25 × 1.75 mm, pad merkezleri arası 2.80 mm. Uç dolgusu yeterli. Yan dolgu 0.05 mm eksik, ama elle lehim ve düşük akım nedeniyle **kabul edildi**.
- **Polarite:** U1 (1 GND, 2/tab +3V3, 3 +5V), D1 katodu +5V'ta, C1/C2'nin `+` ucu, D2/D3 katodu GND'de. ✅

## 3. Yerleşim
- **Güç akışı soldan sağa:** J1 → F1 → TP1 → D1 → C1/U1 → C2 → J2.
- **J1:** Sol kenarda; footprint'teki "PCB Edge" çizgisi Edge.Cuts ile hizalı. R4/R5 CC pad'lerinin yanında.
- **F1:** U1'den uzakta, kartın soğuk köşesinde (PTC'nin tutma akımı sıcaklıkla düşer).
- **C1** U1'in giriş pininin (3) yanında, **C2** çıkış pininin (2) yanında.
- **J2 alt yüzde (B.Cu):** Kart breadboard'a yatık oturuyor. Header breadboard'un uzun eksenine paralel takıldığı için her pin ayrı bir 5'li satıra düşüyor.
- **Mekanik risk:** Kart breadboard'a yalnızca J2 ile tutunuyor (konsol yapı). USB kablosu kaldıraç etkisi yapabilir. Rev A'da kabul edildi.

## 4. Yol genişliği ve net class'lar
- **IPC-2221 (KiCad Calculator):** 0.5 A ve ΔT 10 °C için dış katmanda W_min = 0.115 mm.
- **Belirleyici kriter ısınma değil, gerilim düşümü.** 4.75 V girişte U1'in regülasyon payı ≈ 61 mV. 0.115 mm genişlikte 25 mm'lik bir yol bu payın 54 mV'unu yerdi.

| Class | Netler | Genişlik | Clearance |
|---|---|---|---|
| Power | /VBUS, /VBUS_F, +5V, +3V3, GND | 0.8 mm | 0.2 mm |
| Default | CC1/CC2, LED hatları (< 3 mA) | 0.25 mm | 0.2 mm |

- Pad girişlerinde yol pad genişliğine kadar daraltıldı (neck-down; örneğin J1 A9/B9).
- **KiCad notu:** Label ile adlandırılan netler `/VBUS` biçiminde, `/` önekiyle görünür. Pattern'ler "Nets matching" panelinden doğrulandı.

## 5. Routing
- **Topoloji:** J2'de +5V (pin 3), iki +3V3 pininin (2 ve 4) arasında kalıyor. Bu yüzden tek katmanda bir kesişme kaçınılmaz.
- **Çözüm (via'sız):** D1'den gelen +5V önce J2 pin 3'e gidiyor, oradan alttan dolaşarak C1 ve U1 pin 3'e iniyor. J2'nin pin 2–4 bağlantısını alt yüzdeki +3V3 bakır alanı sağlıyor.
- **+5V güzergâhı ≈ 42 mm** → ≈ 26 mΩ → **≈ 13 mV** düşüm. 61 mV'luk payın içinde, kabul edildi.
- **U1 pin 2 ile tab:** Kılıfın içinde bağlılar, ama KiCad bunları ayrı pad olarak görüyor. Bu yüzden pin 2'den zone'a kısa bir yol çekildi.
- **GND via'ları:** Her SMD GND pad'inin yanında 1 via (0.6/0.3 mm). **Via-in-pad yok**, çünkü elle lehimde lehim deliğe akar.

## 6. Termal tasarım (U1, P ≈ 0.69 W)
- **Hedef:** θJA ≈ 65 °C/W → 50 °C ortamda Tj ≈ 95 °C (125 °C sınırına 30 °C pay).
- **AMS1117'de tab = VOUT**, bu yüzden termal bakır **+3V3** netinde (GND olsaydı çıkış kısa devre olurdu).
- **Üst yüz:** Tab çevresinde +3V3 alanı, pad bağlantısı **Solid** (thermal relief ısı yolunu daraltırdı).
- **6 termal via:** 3'ü tab'ın solunda gövdenin altında (maskeli, tented), 3'ü tab'ın üstünde.
- **Alt yüz:** U1'in altından J2'ye uzanan +3V3 alanı. Hem soğutucu hem J2 pin 2–4 köprüsü olarak çalışıyor. Kenarları yatay/dikey olacak şekilde düzenlendi.

## 7. Bakır dökümü ve öncelik
| Öncelik | Zone | Katman | Pad bağlantısı |
|---|---|---|---|
| 1 | +3V3 (tab) | F.Cu | Solid |
| 2 | GND (kart boyu) | F.Cu | Thermal relief |
| 3 | +3V3 (U1 → J2) | B.Cu | Thermal relief (J2 elle lehim) |
| 4 | GND (kart boyu) | B.Cu | Thermal relief |
- Clearance 0.3 mm, minimum genişlik 0.25 mm, adacıklar kaldırıldı (remove islands).
- **Ders:** KiCad 9'da zone önceliği Zone Manager'dan ayarlanıyor. +3V3 ile GND başta aynı önceliği almıştı, +3V3 alanı ikiye bölündü (DRC: "Zone ↔ Zone missing connection"). +3V3 zone'ları listenin üstüne alınınca düzeldi.

## 8. DRC
- **Sonuç:** 0 hata · 0 uyarı · 0 bağlantısız · **1 gerekçeli istisna**.
- **Düzeltilen:** "Thermal relief incomplete" — J2 pin 2 zone'un kenarında kalmıştı, zone genişletildi.
- **İstisna:** J1 SH pad'i (GND, F.Cu, 1 spoke). Pad THT ve B.Cu GND'ye tam bağlı. Üst yüzde CC/VBUS yolları spoke'ları kısıtlıyor. Mekanik ayak, elektriksel sorun yok.

## 9. Serigrafi
- Value yazıları gizlendi (değerler BOM'da). Referanslar pad dışında ve parçaların yanında.
- J2 pin etiketleri **üst yüzde** (`GND 3V3 5V 3V3 GND`), çünkü kart takılıyken alt yüz görünmüyor.
- Alt yüzde: "usbc-3v3-psu · Umut Zeren · 2026-11". Kart üzerinde revizyon işareti yok (tercih).

## 10. Üretim çıktıları
- **Gerber (JLCPCB KiCad 9 rehberi):** F/B.Cu, F/B.Mask, F/B.Silkscreen, Edge.Cuts. Protel uzantıları, X2 formatı, netlist özellikleri, 4.6 mm koordinat. "Subtract soldermask from silkscreen" açık. Paste katmanları yok (elle lehim).
- **Drill:** Excellon, mm, decimal, mutlak orijin, PTH/NPTH ayrı dosyalarda, oval delikler için alternate drill mode (J1).
- **Üretici önizlemesi (JLCPCB Gerber Viewer):** Ölçüler, 2 katman, oval delikler, serigrafi ve maske açıklıkları kontrol edildi. ✅
- **Paket:** `hardware/usbc-3v3-psu/production/usbc-3v3-psu_gerber.zip`

## 11. Açık noktalar (prototipte doğrulanacak)
- **Dropout payı:** 4.75 V giriş + tam yük + atmış F1 aynı anda gerçekleşirse +3V3 regülasyon dışına çıkar. TP1'de ölçülecek. Rev B: düşük dropout'lu LDO.
- **U1 sıcaklığı:** 500 mA yükte ölçülecek (hedef Tj ≈ 95 °C @ 50 °C).
- **Lehim:** U1 tab'ı solid bağlı olduğu için daha fazla ısı ister (sıcak havya veya ön ısıtma).
- **Mekanik:** Konsol yapı, USB kablosu kaldıraç etkisi.

## 12. Dosyalar
- `hardware/usbc-3v3-psu/usbc-3v3-psu.kicad_pcb`
- `hardware/usbc-3v3-psu/gerber/`, `production/usbc-3v3-psu_gerber.zip`
- `docs/DRC.rpt`, `docs/img/3d_top.png`, `docs/img/3d_bottom.png`
