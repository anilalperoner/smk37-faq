# SMK-37 Pro: sorular ve cevaplar

**[English](FAQ.md)** · [README](README.tr.md) · [Sorun giderme](TROUBLESHOOTING.tr.md) · [DAW kurulumu](DAW-SETUP.tr.md) · [Kaynaklar](SOURCES.tr.md)

Soru aksini söylemiyorsa cevaplar **stok firmware V016** için. Her **Kaynak** satırındaki anahtarlar
[SOURCES.tr.md](SOURCES.tr.md) dosyasında açıklanıyor.

## İçindekiler

1. [Temeller](#1-temeller)
2. [Güç ve pil](#2-güç-ve-pil)
3. [USB](#3-usb)
4. [Bluetooth](#4-bluetooth)
5. [MIDI çıkışı ve pedal](#5-midi-çıkışı-ve-pedal)
6. [Kontroller: bankalar, Globe, velocity](#6-kontroller-bankalar-globe-velocity)
7. [Arpej, Note Repeat, Scale, Chord](#7-arpej-note-repeat-scale-chord)
8. [Dahili FM synth](#8-dahili-fm-synth)
9. [Sequencer](#9-sequencer)
10. [Stok firmware, güncelleme, fabrika ayarları](#10-stok-firmware-güncelleme-fabrika-ayarları)
11. [Özel firmware](#11-özel-firmware)

---

## 1. Temeller

### SMK-37 Pro nedir?
Yamaha DX7 uyumlu dahili FM synth'i olan 37 tuşlu bir MIDI klavye kontrolcüsü. Velocity ve aftertouch'lı 16 RGB
pad, sekiz sonsuz encoder, dört fader, pitch ve mod tekerleri, 1.54" ekran, step sequencer, arpej, Note Repeat,
Scale ve Chord modları, Bluetooth MIDI, 2000 mAh pil, USB-C (MIDI ve ses), 3.5 mm ses çıkışı, 3.5 mm MIDI çıkışı
ve 1/4" pedal girişi var.
**Kaynak:** UM -01- (Function Overview), -12- (özellikler); DOCS (Specifications). *Kılavuz.*

### Elite, MKE-P37 ve Starrykey 37 Play aynı klavye mi?
Yakın akrabalar ama firmware dosyaları farklı. Kendi modelin için yapılmış paketi kullan. Firmware kataloğuna göre
Donner Starrykey 37 Play, Pro'nun özel firmware paketlerini kabul ediyor.
**Kaynak:** DOCS ("ATTENTION: There are some variations…"); AW (modeller satırı). *Kılavuz / Anlatım.*

### Synth aynı anda kaç nota çalar?
12.
**Kaynak:** DOCS (Internal Synthesis Engine: "Polyphony: 12 notes"). *Anlatım (topluluk dokümantasyonu).*

### M-VAVE hangi yazılımları veriyor?
- **MidiSuite** (Windows, macOS, iOS, Android): knob, fader ve padlerin ne göndereceğini ayarlar, 1–8 arası
  presetleri saklar, synth presetlerini içeri aktarır.
- **M-Upgrade** (Windows, macOS): resmî firmware güncellemelerini kurar.
- **BT MIDI Connector / Sinco Connector** (Windows 10 ve sonrası): Windows'ta Bluetooth MIDI.

İndirme bağlantıları smk-37-pro-docs'ta listeli.
**Kaynak:** UM -04-, -07-, -12-; DOCS (Software and Apps). *Kılavuz.*

### Sürücü gerekiyor mu?
USB üzerinden MIDI için hayır: class compliant. Windows'ta sesini USB'den kaydetmek için ASIO sürücüsü gerekir
([USB](#3-usb) bölümüne bak). Windows'ta Bluetooth MIDI için BT MIDI Connector gerekir.
**Kaynak:** UM -01-, -12-. *Kılavuz.*

---

## 2. Güç ve pil

### Nasıl şarj ederim, ışıklar ne anlama geliyor?
USB-C'ye tak. Bağlıyken şarj olur. **Kırmızı** şarj oluyor, **yeşil** dolu demek.
**Kaynak:** UM -01-. *Kılavuz.*

### Pil ne kadar dayanır?
Yaklaşık 10 saate kadar; 2000 mAh, 3.7 V hücre (tip 704060).
**Kaynak:** UM -12-. *Kılavuz.*

### Sadece USB gücüyle çalışır mı?
Evet. Kılavuz "battery supplied or USB-bus-powered" diyor.
**Kaynak:** UM -12-. *Kılavuz.*

### Daha büyük pil takabilir miyim?
Bir kullanıcı 3600 mAh'lik bir hücre taktı. Soketler farklı olduğu için lehim gerekti. M-VAVE'in belgelediği bir
şey değil; kasayı açmak senin sorumluluğunda.
**Kaynak:** ELK. *Anlatım (tek kullanıcı).*

---

## 3. USB

### Bilgisayar USB'de ne görür?
Sürücüsüz bir MIDI aygıtı ve bir ses aygıtı. Klavye aynı anda şarj olur.
**Kaynak:** UM -01-. *Kılavuz.*

### Neden iki üç MIDI portu görüyorum?
Klavyenin birden fazla portu var. İkincisi tuşlar ve kontroller için, üçüncüsü DAW kontrolü (Mackie Control) için.
Windows'ta `MIDIIN2 (SMK-37 PRO)` ve `MIDIIN3 (SMK-37 PRO)`, çıkışta `MIDIOUT2` / `MIDIOUT3` olarak görünürler.
macOS'ta Logic bunları `SMK-37 PRO-Master` ve `SMK-37 PRO-MCP` diye gösterir. [DAW-SETUP.tr.md](DAW-SETUP.tr.md)
dosyasına bak.
**Kaynak:** DAW P3–P7. *Kılavuz.*

### Bilgisayarın sesini klavyenin ses çıkışından nasıl çalarım?
Bilgisayarın ses çıkış aygıtını **SMK-37 Pro** yap. Ses 3.5 mm çıkıştan gelir ve üstüne dahili synth'i de
çalabilirsin.
**Kaynak:** UM -01-. *Kılavuz.*

### Dahili synth'i USB'den bilgisayara nasıl kaydederim?
- **macOS:** Core Audio, sürücü gerekmez. Giriş aygıtını SMK-37 Pro yap.
- **Windows:** sanal bir ASIO sürücüsü kur, kayıt programında giriş aygıtını SMK-37 Pro yap. (DAW kılavuzundaki
  Cubase görsellerinde ASIO4ALL v2 kullanılıyor.)
- **Ya da kabloyla:** 3.5 mm ses çıkışından bir ses kartına.

**Kaynak:** UM -02-; DAW P4 (ekran görüntüsü). *Kılavuz.*

### Globe menüsündeki "USB Rec" nedir?
V016'da eklendi. Ses girişini ses çıkışına karıştırma seçeneği olarak tanımlanıyor.
**Kaynak:** FW (Firmware 16: "Globe - Added USB Rec function…"). *Kılavuz (değişiklik notu).* Her ayarın tam olarak
ne yaptığı **belgelenmemiş**.

### Telefon ya da tabletle USB'den çalışır mı?
V012, bazı cihazların OTG (telefon ya da tablet) USB bağlantısında gösterdiği yanlış port adını düzeltti; yani bu
kullanım var. Kılavuzun kendisi iOS ve Android için yalnızca Bluetooth'u anlatıyor.
**Kaynak:** FW (Firmware 12: OTG port adı düzeltmesi); UM -02-, -12-. *Kılavuz.* Denenmiş telefon listesi
**belgelenmemiş**.

---

## 4. Bluetooth

### Neden iki Bluetooth girişi var?
**SMK-37 Pro** ses aygıtı (bilgisayar ya da telefon sesi klavyeden çalar). **SMK-37 Pro_BLE** Bluetooth MIDI.
**Kaynak:** UM -02-. *Kılavuz.*

### Bluetooth'u nasıl açarım, ışık ne demek?
Bluetooth varsayılan olarak açık. **BT** tuşunu basılı tut: ışık **yanıp sönüyorsa** bekliyor, **sabitse** bağlı.
**Kaynak:** UM -02-. *Kılavuz.*

### Her sistemde Bluetooth MIDI nasıl bağlanır?
- **macOS:** Audio MIDI Setup → MIDI Studio → Bluetooth simgesi → klavyeyi bul → Connect.
- **Windows:** Bluetooth 5.0 ve M-VAVE'in **BT MIDI Connector**'ı (Sinco Connector) gerekir, Windows 10 ve
  sonrası. Sadece Windows Bluetooth ayarları MIDI için yetmez.
- **iOS / Android:** sistemin Bluetooth ayarlarından değil, BLE MIDI destekleyen bir uygulamanın içinden bağlan
  (GarageBand, FL Studio Mobile …). iOS GarageBand'de: Ayarlar → Gelişmiş → Bluetooth MIDI Aygıtları.

**Kaynak:** UM -02-, -12-; DAW P8. *Kılavuz.*

### Hep eski bilgisayarıma bağlanıyor. Başka cihaza nasıl geçerim?
Son bağlandığı cihaza kendiliğinden yeniden bağlanır. Başka birine bağlamadan önce şu anki cihazın Bluetooth
ayarlarından klavyeyi **unut** (kaldır).
**Kaynak:** UM -02-. *Kılavuz.*

### iOS'ta GarageBand transport'u kontrol eder mi?
Evet. Bağlandıktan sonra Play, Stop, Record, Rewind ve Fast Forward padleri GarageBand'in transport'una kendiliğinden
eşlenir.
**Kaynak:** DAW P8. *Kılavuz.*

### Bluetooth MIDI cihazımın ekranı yok (Woovebox, bir ESP32 cihazı …), eşleşmiyor ya da kopuyor.
Stok V016 üzerine yapılmış üçüncü taraf bir yama bunun arkasında beş Bluetooth kusuru anlatıyor; ekranda şifre
göstermeyi gerektiren eşleşme ve çok kısa bağlantı zaman aşımı da bunlardan. V016 üzerine kurulu, USB MIDI'yi
bozmuyor ve kendi yükleyicisiyle kuruluyor. Bu depoda denenmedi.
**Kaynak:** BLE. *Anlatım.*

---

## 5. MIDI çıkışı ve pedal

### Donanım bir synth'i nasıl bağlarım?
3.5 mm MIDI çıkışından, **Type A** TRS–DIN adaptörüyle. Kılavuz M-VAVE'in kablosuz MIDI adaptörlerinden de söz
ediyor.
**Kaynak:** UM -02-, -03-; DOCS ("MIDI TRS Out Type A"). *Kılavuz.*

### Hangi pedalı kullanabilirim?
1/4" sustain pedalı. **Globe**'u basılı tutup **K7**'yi çevirerek girişi **Sustain** ile **Expression** arasında
değiştirirsin. Expression modunda pedal, MidiSuite'te ayarladığın sürekli bir mesaj gönderir.
**Kaynak:** UM -03-, -07-. *Kılavuz.*

---

## 6. Kontroller: bankalar, Globe, velocity

### 9–16. knoblara, 5–8. faderlara ve 17–32. padlere nasıl ulaşırım?
- **KNOB BANK**: knob 9–16.
- **FADER BANK**: fader 5–8.
- **KNOB BANK + FADER BANK birlikte**: pad 17–32.

**Kaynak:** UM -04-; DAW P1. *Kılavuz.*

### Bir knob, fader ya da padin ne göndereceğini nasıl değiştiririm?
MidiSuite ile. Knoblar CC, aftertouch ya da pitch gönderebilir. Ayarını 1–8 presetlerinden birine kaydet, sonra
**Globe + K1** ile o preseti seç.
**Kaynak:** UM -04-, -07-. *Kılavuz.*

### Mod tekerini DAW'da atayabilir miyim?
Evet. Sürekli bir CC gönderiyor, DAW'ın MIDI Learn'ü yakalar.
**Kaynak:** UM -03-. *Kılavuz.* V016'da her kontrolün hangi CC'yi gönderdiği
[smk37-midi-map](https://github.com/anilalperoner/smk37-midi-map)'te ölçülüyor.

### Globe menüsünde ne var?
**Globe**'u basılı tut ve bir knobu çevir:

| Knob | Ayar |
|---|---|
| K1 | Preset 1–8 (MidiSuite'ten kontrol ayarları) |
| K2 | Tuşların MIDI kanalı 1–16 (ya da Globe + tuşların üstünde yazan kanal numarası) |
| K3 | Padlerin MIDI kanalı 1–16 (ya da Globe + pad 1–16) |
| K4 | Tuş velocity eğrisi; **4 = sabit tam velocity** |
| K5 | Pad velocity eğrisi |
| K6 | Pad aftertouch açık / kapalı |
| K7 | Pedal: Sustain ya da Expression |

**Globe + Right** bir sonraki sayfayı açar, orada **fabrika ayarları** (K8) var.
**Kaynak:** UM -07-. *Kılavuz.*

### Her tuş tam sesle çalıyor.
Tuş velocity eğrisi **4**'te (sabit tam velocity). **Globe**'u basılı tutup **K4**'ü başka bir değere çevir.
Padlerin kendi eğrisi **K5**'te.
**Kaynak:** UM -07-. *Kılavuz.*

### Varsayılan MIDI kanalları ne?
Kılavuzdaki Globe sayfasında: tuşlar kanal **1**, padler kanal **10**. DAW kılavuzundaki Preset 1 de aynısını
gösteriyor.
**Kaynak:** UM -07-; DAW P1. *Kılavuz.*

---

## 7. Arpej, Note Repeat, Scale, Chord

### Arpej nasıl ayarlanır?
**ARP**'a bas. ARP'ı basılı tutup bir knobu çevir: K1 Mod (Up, Down, Incl, Excl, Random, Order, Repeat), K2 Oktav,
K3 Gate, K4 Swing, K5 Tempo, K6 Rate, K7 Latch.
**Kaynak:** UM -04-, -05-. *Kılavuz.*

### Arpej (ya da Note Repeat) kapanmıyor.
**Latch** açık. Latch açıkken ARP (ya da NOTE REPEAT) tuşu işlevi kapatmaz. Önce Latch'i kapat (ARP + K7,
NOTE REPEAT + K5), sonra tuşa bas.
**Kaynak:** UM -05-, -06-. *Kılavuz.*

### Note Repeat ne yapar?
Bir padi basılı tutunca tekrar tekrar çalar. NOTE REPEAT'i basılı tutup çevir: K1 Gate, K2 Swing, K3 Tempo, K4 Rate
(1/4'ten 1/32T'ye), K5 Latch.
**Kaynak:** UM -06-. *Kılavuz.*

### Scale ne yapar?
Bir kök nota (K1) ve bir dizi (K2) seçer: Major, Minor, Dorian, Lydian, Major ve Minor Pentatonik, World 1–5. Dizi
dışındaki bir nota dizinin içindekine kaydırılır: dizinin notaları ekranda mavi, düzeltilen nota gri görünür.
**Kaynak:** UM -06-. *Kılavuz.* World II dizisinde küçük bir hata bildirildi (DOCS, Known bugs).

### Chord ne yapar?
Tek tuş bir akor çalar. K1 akorun niteliğini (Major, Minor, Diminished, Augmented), K2 türünü (Triad, 7th, 9th,
11th, 13th) seçer. V016 akor tanımayı genişletti.
**Kaynak:** UM -07-; FW (Firmware 16). *Kılavuz.*

---

## 8. Dahili FM synth

### Ses çıkışından ses gelmiyor.
1. **Patch** açık olmalı. Kılavuz, Patch tuşu basılı değilken ses çıkışının ses vermediğini söylüyor.
2. Sesi kontrol et: **PARA**'yı basılı tutup **K4**'ü (Volume) çevir.
3. V016'da Patch sayfasındaki **Local Control**'e bak: kapalıysa tuşlar dahili synth'i çalmaz.
4. Kulaklığı doğrudan 3.5 mm ses çıkışına takıp dene.

**Kaynak:** UM -08-; FW (Firmware 16: Local Control). *Kılavuz.*

### Ses nasıl seçilir?
**PATCH**'i basılı tutup K1–K4'ü çevirerek A–D bankalarından ses seç. K5 Latch, sen çalarken sayfayı ekranda tutar.
**Kaynak:** UM -08-. *Kılavuz.*

### Klavyenin üstünden neleri değiştirebilirim?
- **PARA**: K1 Algoritma (32), K2 Feedback, K3 Mono/Poly, K4 Volume.
- **FX**: K1 Cutoff (low-pass), K2 Distortion, K3 Reverb, K4 Delay.

İkisi de o anki presete kaydedilebilir. Diğer DX7 parametrelerine USB MIDI (SysEx) üzerinden, MidiSuite'ten ya da
başka bir editörden ulaşılır.
**Kaynak:** UM -01-, -08-, -09-. *Kılavuz.*

### Bir sesi nasıl kaydederim?
Patch sayfasında slotu seç ve **K8 SAVE**'i kullan.
**Kaynak:** UM -08-. *Kılavuz.*

### DX7 patch'leri (.syx) yükleyebilir miyim?
Evet. MidiSuite ile içeri aktar, ya da preset dosyalarını başka bir programla USB MIDI portundan gönder, sonra
K1–K4 ile kaydedileceği slotu seç. Stok bankalar ve MidiSuite'in bankaları smk-37-pro-docs'ta toplu (patch
isimleri listesiyle). Kullanıcılar **patches.fm** kütüphanesini ve Dexed kartuşlarını da anıyor. DX7 uyumluluğu
"with some issues and glitches" diye tanımlanıyor.
**Kaynak:** UM -08-; DOCS (SYSEX, Internal Synthesis Engine); ELK. *Kılavuz / Anlatım.*

### Local Control (V016) nedir?
Tuşların dahili FM synth'i doğrudan çalmasını durduran bir Patch sayfası ayarı. Bilgisayar notaları klavyeye geri
gönderiyor ve her notayı iki kez duyuyorsan işe yarar.
**Kaynak:** FW (Firmware 16: "Patch - Added Local Control feature"). *Kılavuz (değişiklik notu).* "İki kez duyma"
kullanımı her synth'te Local Control'ün olağan nedeni.

### Synth sesinde gecikme ya da küçük tıklamalar var.
- V013 güç tasarrufuyla ilgili bir gecikmeyi, V016 tuşlardan nota gönderme gecikmesini düzeltti. V016'ya güncelle.
- Kullanıcılar kayıtlarda tıklamalar ve bazı seslerde rahatsız eden bir gecikme bildirdi.

**Kaynak:** FW (Firmware 13 ve 16); DOCS (Known bugs); ELK. *Kılavuz / Anlatım.*

---

## 9. Sequencer

### Sequencer nasıl çalışır?
**SEQ**'e bas. 8 pattern, her biri 64 adıma kadar, üç mod var. Ayarlar için SEQ'i basılı tut: K1 Pattern, K2 Mod,
K3 Adım sayısı, K4 Gate, K5 Swing, K6 Tempo, K7 Rate.
- **Key modu:** 16 pad 16 adım olur. Bir padi basılı tutup tuşlara bas, ya da **SEQ REC**'e basıp çal (her tuş bir
  sonraki adıma yazılır). Left ve Right adım sayfasını değiştirir.
- **Drum modu:** 16 pad 16 davul kanalı olur. Seçmek için bir pade bas, adımlarını düzenlemek için tekrar bas.
- **Live modu:** sen çaldıkça gerçek zamanlı kaydeder.

**Kaynak:** UM -09-, -10-, -11-. *Kılavuz.*

### Sequencer başlamıyor.
**Arpej** ya da **Note Repeat** açıkken çalışmaz. İkisini de kapat (Latch'leriyle birlikte).
**Kaynak:** UM -09-. *Kılavuz.*

### Bir pattern'i nasıl silerim?
**SEQ**'i basılı tutup **Right**'a bas, Clean Pattern'e git, knobu çevir ve **Reset** tuşuna bas (en sondaki C'nin
üstünde yazıyor).
**Kaynak:** UM -11-. *Kılavuz.*

### Pattern'ler kaydediliyor mu?
Kılavuz, düzenlemelerin o anki slota kendiliğinden kaydedildiğini söylüyor. V013 elle **SAVE** ekledi (Clean
Pattern'in olduğu sayfada K7). Kapatmadan önce SAVE'i kullan.
**Kaynak:** UM -09-, -11-; FW (Firmware 13). *Kılavuz.*

### Drum modu yanlış MIDI kanalından gönderiyor.
Drum modunda MIDI kanalıyla ilgili bir hata bildirildi. Her davul kanalının notasını MidiSuite'te seç.
**Kaynak:** DOCS (Known bugs); UM -11-. *Anlatım.*

---

## 10. Stok firmware, güncelleme, fabrika ayarları

### Hangi stok sürümler var?
V011, V012, V013, V014, V015, **V016** (sürüm 1.16, Ağustos 2026). V016; USB Rec, Local Control, pitch tekeri merkezini
64'e almayı ve tuş gecikmesi düzeltmesini getirdi.
**Kaynak:** FW. *Kılavuz (değişiklik notu).*

### Hangi firmware'in yüklü olduğunu nasıl görürüm?
- Python'lu bir bilgisayarda `fm1_install.py --info` (Skiff ya da fm1-base'ten) kimliği yazar, örneğin
  `SMK-37 Pro_016`. [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup) betiği bunu senin için
  çalıştırır: `bash smk37-backup.sh --info`. Sadece okur.

**Kaynak:** BK. *Denendi (V016).*

### Resmî firmware'i nasıl güncellerim?
M-VAVE'in **M-Upgrade** programıyla (Windows ya da macOS), **veri taşıyan bir USB kablosuyla**; önce klavyenin MIDI
portunu kullanan her programı (DAW, Web MIDI açık tarayıcı sekmeleri) kapat. Firmware dosyaları (`.fwsc`) M-VAVE'in
sitesinde; smk-37-pro-docs geçmişi saklıyor.
**Kaynak:** DOCS (Firmware Upgrade); BK (kablo ve açık portlar). *Kılavuz / Denendi.* Programın ekranları burada
**belgelenmemiş**.

### Fabrika ayarlarına nasıl dönerim?
**Globe**'u basılı tut, **Right**'a basıp sonraki sayfaya geç ve **Rest Factory**'yi (K8) kullan.
**Kaynak:** UM -07-. *Kılavuz.*

### Fabrika ayarlarından sonra pitch ya da mod tekeri çalışmıyor.
Birkaç kullanıcı bunu bildirdi. V012, düzgün çalışmayan tekerler için bir kalibrasyon modu ekledi; V016 da pitch
merkezini 64'e aldı. Önce V016'ya güncelle. **Kalibrasyon moduna nasıl girildiği kılavuzda yok**: biliyorsan lütfen
[issue aç](https://github.com/anilalperoner/smk37-faq/issues/new/choose).
**Kaynak:** DOCS (Known bugs); FW (Firmware 12, 16). *Anlatım / Kılavuz.*

### SMK37 OPEN nedir?
M-VAVE'in Pro ve Elite için kendi açık firmware'i; tarayıcıda ya da çevrimdışı çalışan bir çalışma ortamıyla
geliyor. Ortamda çalabilir, proje düzenleyebilir ve cihazı güncelleyebilirsin. Kaynak kodu ve SDK yayımlandı.
**Kaynak:** OPEN; AW (From M-VAVE). *Kılavuz.*

---

## 11. Özel firmware

### Hangi özel firmware'ler var?
Synth'ler, groovebox'lar, davul makineleri, ambient üreteçleri, orglar, bir piyano, bir tracker ve daha fazlası;
kırk kadar. [awesome-smk37](https://github.com/anilalperoner/awesome-smk37) ve
[The Firmware Hub](https://thefirmwarehub.com/smk37/)'a bak.
**Kaynak:** AW. *Anlatım (katalog).*

### Klavyeye zarar verebilir mi?
Her kurulum flash'ın uygulama alanını yeniden yazar. Flash'ta **yalnızca senin cihazında** olan veriler de var:
Bluetooth eşleşmesi, tuşların, padlerin ve faderların fabrika kalibrasyonu ve cihaza özel bir anahtar. Doğru yazılmış
bir firmware bu alanlara asla yazmaz; resmî paket de geri kalanı geri getirir. **Önce tam yedek al.**
**Kaynak:** BK (Why). *Denendi.*

### Klavyeyi nasıl yedeklerim?
Linux'ta [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup) ile tek komut. 1 MiB'ın tamamını
iki kez okur, hiçbir şey yazmaz. Yedeği iki ayrı yerde sakla, kimseyle paylaşma, başka bir klavyeye yazma.
**Kaynak:** BK. *Denendi (V016).*

### Özel firmware nasıl kurulur?
Projenin kendi yükleyicisiyle (çoğu bir tarayıcı sayfası, bazıları `fm1_install.py`). Çoğu firmware klavyenin önce
**V016**'da olmasını bekler. Kendi modelinin paketini kullan: FM-1 paketi her yolda reddedilir.
**Kaynak:** HUB; AW (Installing and switching); PG (Installing). *Kılavuz / Denendi.*

### Stoka nasıl dönerim?
M-VAVE'in V016 paketini (`SMK-37 Pro_016.fwsc`) özel firmware'in yükleyicisiyle ya da M-VAVE'in güncelleme
programıyla kur. Bunun için yedek gerekmez.
**Kaynak:** BK (Using the backup later). *Denendi.*

### İki özel firmware arasında nasıl geçerim?
Arada V016'dan geç, ya da her paketin SHA-256'sını kontrol eden ve V016'dan senin yerine geçen
[smk37-switch](https://github.com/anilalperoner/smk37-switch)'i kullan.
**Kaynak:** AW (Installing and switching). *Denendi.*

### Kendi firmware'imi yazabilir miyim?
Evet: [smk37-porting-guide](https://github.com/anilalperoner/smk37-porting-guide) ve başlangıç uygulaması
[hello-smk37](https://github.com/anilalperoner/hello-smk37) ile, ya da M-VAVE'in SMK37 OPEN SDK'sıyla başla.
**Kaynak:** AW (Building your own). *Denendi.*

Kurulum sırasında ya da sonrasında sorun: [TROUBLESHOOTING.tr.md, özel firmware](TROUBLESHOOTING.tr.md#özel-firmware).
