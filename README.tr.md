# SMK-37 SSS

**[English](README.md)**

**M-VAVE SMK-37 Pro** için sorular ve cevaplar, sık karşılaşılan sorunların çözümleri: stok firmware, USB,
Bluetooth, MIDI, DAW'lar, dahili FM synth, sequencer, güncellemeler ve özel firmware.

Her cevap nereden geldiğini söylüyor: M-VAVE'in kılavuzları, topluluğun dokümantasyonu ya da gerçek bir cihazda
yapılmış bir deneme. Bir şey hiçbir yerde belgelenmemişse cevap tahmin yürütmek yerine bunu yazıyor.

Resmî değil; M-VAVE ile bağlantısı yok.

## Buradan başla

| | |
|---|---|
| **[SSS](FAQ.tr.md)** | Konulara göre sorular ve cevaplar: temeller, güç, USB, Bluetooth, MIDI çıkışı, kontroller, arpej, synth, sequencer, firmware, özel firmware. |
| **[Sorun giderme](TROUBLESHOOTING.tr.md)** | "Bunu görüyorum → şunu dene" tabloları. |
| **[DAW kurulumu](DAW-SETUP.tr.md)** | Ableton Live, FL Studio, Cubase, Logic, Bitwig, Studio One, GarageBand: M-VAVE'in sadece görsellerden oluşan kılavuzu yazıya dökülmüş hâlde. |
| **[Kaynaklar](SOURCES.tr.md)** | Her kaynak anahtarının anlamı ve bir cevaba ne kadar güvenilebileceği. |

## En sık on sorun

| Sorun | Hızlı çözüm | Devamı |
|---|---|---|
| Bilgisayar klavyeyi görmüyor | **Veri taşıyan USB kablosu** (birçoğu sadece şarj eder), başka port, hub olmadan. | [Sorun giderme](TROUBLESHOOTING.tr.md#usb-ve-bilgisayar) |
| Ses çıkışından ses gelmiyor | **PATCH**'e bas; ses seviyesi **PARA + K4**; V016'da Local Control'e bak. | [SSS](FAQ.tr.md#ses-çıkışından-ses-gelmiyor) |
| Windows'ta Bluetooth MIDI çalışmıyor | Bluetooth 5.0 ve M-VAVE'in **BT MIDI Connector**'ı gerekir. | [SSS](FAQ.tr.md#her-sistemde-bluetooth-midi-nasıl-bağlanır) |
| Telefon ya da tablette Bluetooth MIDI | Uygulamanın içinden bağlan (GarageBand: Ayarlar → Gelişmiş → Bluetooth MIDI Aygıtları), **SMK-37 Pro_BLE**'yi seç. | [SSS](FAQ.tr.md#neden-iki-bluetooth-girişi-var) |
| Yeni bilgisayara bağlanmıyor | Önce eski cihazda unut. | [SSS](FAQ.tr.md#hep-eski-bilgisayarıma-bağlanıyor-başka-cihaza-nasıl-geçerim) |
| Arpej ya da Note Repeat kapanmıyor | **Latch** açık: ARP + K7 / NOTE REPEAT + K5. | [SSS](FAQ.tr.md#arpej-ya-da-note-repeat-kapanmıyor) |
| Sequencer başlamıyor | ARP ve Note Repeat'i kapat. | [SSS](FAQ.tr.md#sequencer-başlamıyor) |
| Her tuş tam sesle çalıyor | **Globe + K4**: velocity eğrisi 4 sabit. | [SSS](FAQ.tr.md#her-tuş-tam-sesle-çalıyor) |
| Fabrika ayarlarından sonra tekerler durdu | V016'ya güncelle (teker kalibrasyonu V012'de eklendi). | [SSS](FAQ.tr.md#fabrika-ayarlarından-sonra-pitch-ya-da-mod-tekeri-çalışmıyor) |
| DAW transport padleri çalışmıyor | **KNOB BANK + FADER BANK** ile pad 25–32, port 3'te Mackie Control. | [DAW kurulumu](DAW-SETUP.tr.md) |

## Hızlı başvuru

| Ne | Nasıl |
|---|---|
| Knob 9–16 / fader 5–8 / pad 17–32 | KNOB BANK / FADER BANK / ikisi birlikte |
| Tuş / pad MIDI kanalı | Globe + K2 / Globe + K3 |
| Velocity eğrisi tuşlar / padler | Globe + K4 / Globe + K5 |
| Pad aftertouch | Globe + K6 |
| Pedal sustain ya da expression | Globe + K7 |
| Kontrol presetleri 1–8 | Globe + K1 |
| Fabrika ayarları | Globe + Right → K8 |
| Ses seçmek | PATCH + K1–K4 (A–D bankaları), K8 ile kaydet |
| Sequencer pattern'ini silmek | SEQ + Right → Clean Pattern → Reset tuşu (son C) |

Kaynak: M-VAVE kullanım kılavuzu, sayfa -04- ile -11- arası ([SOURCES.tr.md](SOURCES.tr.md)).

## Sor ya da çözüm ekle

- **[Soru sor](https://github.com/anilalperoner/smk37-faq/issues/new?template=question.yml)**: firmware sürümü,
  bilgisayar ya da telefon, USB ya da Bluetooth, ne yaptığın ve ne gördüğün.
- **[Çözüm paylaş](https://github.com/anilalperoner/smk37-faq/issues/new?template=fix.yml)**: neyin bozuk olduğu,
  neyin düzelttiği, hangi firmware'de. Kaynağı ya da denemesi varsa SSS'ye eklenir.

Cevaplar yalnızca bir kaynakla ya da gerçek bir cihazdaki denemeyle eklenir. Burada M-VAVE dosyası ve flash dökümü
yok.

## SMK-37 çevresinde daha fazlası

- [awesome-smk37](https://github.com/anilalperoner/awesome-smk37): her özel firmware, araç ve rehber.
- [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup): özel firmware'den önce klavyeyi yedekle.
- [smk37-switch](https://github.com/anilalperoner/smk37-switch): firmware'ler arasında güvenle geç.
- [smk37-midi-map](https://github.com/anilalperoner/smk37-midi-map) ve
  [fl-studio-smk37](https://github.com/anilalperoner/fl-studio-smk37): klavye MIDI kontrolcüsü olarak.
- [smk-37-pro-docs](https://github.com/jonathaslacerda/smk-37-pro-docs): kılavuzlar, donanım, firmware geçmişi.

[Anıl Öner](https://aniloner.com) tarafından. Lisans: [CC0-1.0](LICENSE).
