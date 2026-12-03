# SMK-37 Pro: sorun giderme

**[English](TROUBLESHOOTING.md)** · [README](README.tr.md) · [SSS](FAQ.tr.md) · [DAW kurulumu](DAW-SETUP.tr.md) · [Kaynaklar](SOURCES.tr.md)

Gördüğün şeyi sol sütunda bul, adımları sırayla dene. **Kaynak** sütunundaki anahtarlar
[SOURCES.tr.md](SOURCES.tr.md) dosyasında açıklanıyor. *Anlatım* yazan şeyler kullanıcıların yazdığı, doğrulanmış
çözüm değil.

**Her zaman önce:** **veri taşıyan bir USB kablosu** (birçok USB-C kablosu sadece şarj eder), başka bir USB portu
ve klavyede en yeni resmî firmware, **V016**.

## İçindekiler

- [Güç ve şarj](#güç-ve-şarj)
- [USB ve bilgisayar](#usb-ve-bilgisayar)
- [Bluetooth](#bluetooth)
- [Ses ve dahili synth](#ses-ve-dahili-synth)
- [Tuşlar, padler, tekerler ve knoblar](#tuşlar-padler-tekerler-ve-knoblar)
- [Arpej, Note Repeat, sequencer](#arpej-note-repeat-sequencer)
- [DAW'da](#dawda)
- [Firmware güncellemeleri](#firmware-güncellemeleri)
- [Özel firmware](#özel-firmware)
- [Hâlâ olmadı mı?](#hâlâ-olmadı-mı)

## Güç ve şarj

| Görülen | Dene | Kaynak |
|---|---|---|
| Açılmıyor | Bir süre USB-C'den şarj et (kırmızı ışık = şarj oluyor), sonra arkadaki güç düğmesini kullan. Sadece USB gücüyle de çalışır. | UM -01-, -03-, -12- |
| Işık kırmızıda kalıyor | Hâlâ şarj oluyor. Yeşil dolu demek. | UM -01- |
| Pil çabuk bitiyor | Beyan edilen süre yaklaşık 10 saat (2000 mAh). Tam şarjla bundan çok daha kısaysa hücre yıpranmış olabilir: satıcıyla ya da M-VAVE ile görüş. | UM -12- |

## USB ve bilgisayar

| Görülen | Dene | Kaynak |
|---|---|---|
| Bilgisayar hiçbir şey görmüyor | Sadece şarj eden değil, veri taşıyan kablo. Başka USB portu, hub olmadan. Klavyeyi kapatıp aç. | BK (Troubleshooting) |
| Şarj oluyor ama MIDI aygıtı çıkmıyor | Aynısı: neredeyse her zaman sadece şarj eden kablo. | BK |
| Bir program MIDI portunun meşgul olduğunu söylüyor | Portu başka bir program tutuyor: DAW, MidiSuite, güncelleme programı, Web MIDI açık bir tarayıcı sekmesi. Kapat. Windows'ta bir MIDI portunu genellikle aynı anda tek program açabilir. | BK; PG (Installing) |
| Üç MIDI portu var, hangisini kullanacağımı bilmiyorum | Notalar ve kontroller: port 2 (`MIDIIN2`). DAW kontrolü (Mackie): port 3 (`MIDIIN3`). [DAW-SETUP.tr.md](DAW-SETUP.tr.md)'ye bak. | DAW P3–P7 |
| Windows 11: birkaç M-VAVE aygıtı takılıyken biri kayboluyor ya da karışıyor | Yeni Windows MIDI yapısında SMK25 Mini, SMC-Pad Pocket ve SMC-Mixer için bildirildi, çünkü bu cihazların hepsi aynı seri numarasını taşıyor. Her birini her seferinde aynı USB portuna tak. **SMK-37 Pro için doğrulanmadı.** | IL (*anlatım*) |
| Çalma için "SMK-37 Pro" ses aygıtı yok | Sistem ses ayarlarında çıkış aygıtı olarak seç. USB'de MIDI aygıtıyla birlikte görünür. | UM -01- |
| Windows'ta klavyenin sesini kaydedemiyorum | Windows'ta USB ses girişi sanal bir ASIO sürücüsü ister (DAW kılavuzunda ASIO4ALL görünüyor). Ya da 3.5 mm çıkışı bir ses kartından kaydet. | UM -02-; DAW P4 |

## Bluetooth

| Görülen | Dene | Kaynak |
|---|---|---|
| Klavye Bluetooth listesinde yok | **BT**'yi ışık yanıp sönene kadar basılı tut. Bluetooth varsayılan olarak açık. | UM -02- |
| Yeni bilgisayara değil eskisine bağlanıyor | Önce eski cihazda unut (kaldır). Son cihaza kendiliğinden yeniden bağlanır. | UM -02- |
| Windows eşleştiriyor ama MIDI çıkmıyor | Windows'ta Bluetooth 5.0 ve M-VAVE'in **BT MIDI Connector**'ı gerekir (Windows 10 ve sonrası). Sadece sistem ayarlarında eşleştirmek MIDI vermez. | UM -02-, -12- |
| Mac: Bluetooth MIDI yok | Audio MIDI Setup → MIDI Studio → Bluetooth simgesi → Connect. | UM -12- |
| iPhone / iPad / Android: MIDI yok | Sistem ayarlarından değil, müzik uygulamasının içinden bağlan (GarageBand: Ayarlar → Gelişmiş → Bluetooth MIDI Aygıtları). **SMK-37 Pro_BLE**'yi seç. | UM -12-; DAW P8 |
| Ses klavyeye gidiyor ama MIDI yok (ya da tersi) | İki giriş var: **SMK-37 Pro** ses, **SMK-37 Pro_BLE** MIDI. Hangisi lazımsa ona bağlan. | UM -02- |
| Notalar düşüyor ya da bağlantı kopuyor | Yaklaş, başka kablosuz cihazlardan uzaklaş, klavyeyi şarj et. V016'ya güncelle. Gecikmemesi gereken işlerde (kayıt) USB kullan. | genel öneri; FW |
| Ekranı olmayan bir cihaz (ESP32, Woovebox …) eşleşmiyor ya da sürekli kopuyor | Tam olarak bunun için üçüncü taraf bir V016 yaması var. Burada denenmedi. | BLE (*anlatım*) |

## Ses ve dahili synth

| Görülen | Dene | Kaynak |
|---|---|---|
| Ses çıkışından ses yok | **PATCH**'e bas (basılı değilken ses yok). Sesi aç: **PARA + K4**. V016'da Patch sayfasındaki **Local Control**'e bak. | UM -08-; FW |
| Her nota iki kez çalıyor | Tuşlar synth'i çalarken DAW da notaları klavyeye geri gönderiyor. DAW'da klavyeye giden MIDI thru'yu kapat ya da **Local Control**'ü kapat (V016). | FW (Local Control) |
| Ses ya da efekt değiştirirken tıklama, patlama | V013'te birkaç patlama düzeltmesi var. V016'ya güncelle. | FW (Firmware 13) |
| Notalar geç çalıyor | V013 güç tasarrufuyla ilgili gecikmeyi, V016 tuşlardan nota gönderme gecikmesini düzeltti. V016'ya güncelle. Kullanıcılar bazı sesleri yine yavaş buldu; özel firmware'lerin motorları farklı. | FW; ELK (*anlatım*) |
| Kayıtta kısa tıklamalar | Buffer taşması olarak bildirildi. Yeniden kaydet ya da 3.5 mm çıkışı bir ses kartından kaydet. | ELK (*anlatım*) |
| Mod tekerini oynatınca nota susmuyor | V012'de düzeltildi. Güncelle. | FW (Firmware 12) |
| Yüklenen bir DX7 patch'i yanlış çalıyor | Motor DX7 uyumlu ama "with some issues and glitches". Aynı bankadan başka bir patch dene. | DOCS |
| Reverb eskisinden kısa | Bir kullanıcı V013'ten itibaren reverb'ün kısaldığını buldu. | FW (resmî olmayan not) |

## Tuşlar, padler, tekerler ve knoblar

| Görülen | Dene | Kaynak |
|---|---|---|
| Her tuş tam velocity'yle çalıyor | **Globe + K4**: velocity eğrisi 4'te (sabit). Başka bir değer seç. Padler: **Globe + K5**. | UM -07- |
| Yanlış notalar ya da notalar başka notaya atlıyor | **Scale** açık: dizi dışındaki notaları içine kaydırıyor. Scale'i kapat. **Chord**'a ve oktav tuşlarına da bak. | UM -06-, -07- |
| Padler notayı tutuyor ve basınç gönderiyor | Pad aftertouch açık: **Globe + K6** ile kapat. | UM -07- |
| DAW notaları yanlış kanaldan alıyor | **Globe + K2** (tuşlar) ve **Globe + K3** (padler). Varsayılan: tuşlar 1, padler 10. | UM -07- |
| Fabrika ayarlarından sonra pitch ya da mod tekeri durdu | Bilinen bir bildirim. V012 tekerler için kalibrasyon modu ekledi; V016'ya güncelle. O moda nasıl girildiği **belgelenmemiş**: biliyorsan lütfen [bize yaz](https://github.com/anilalperoner/smk37-faq/issues/new/choose). | DOCS; FW |
| Pitch tekerinin merkezi ortada değil | V016 merkezi 64'e aldı. Güncelle. | FW (Firmware 16) |
| Tekerler akıcı değil, basamak basamak | V012'de düzeltildi. Güncelle. | FW (Firmware 12) |
| Sustain pedalı yanlış mesaj gönderiyor | V012'de düzeltildi. **Globe + K7**'ye de bak: Expression değil Sustain olmalı. | FW; UM -07- |
| Bir knob DAW'da hiçbir şey yapmıyor | Bankaya (**KNOB BANK** 9–16'ya geçirir) ve presete (**Globe + K1**) bak. Ne göndereceğini MidiSuite'te ayarla. | UM -04-, -07- |
| Knoblar sadece synth'in sesini değiştiriyor | PATCH, PARA ya da FX sayfasında **Latch** açıksa knoblar synth'i düzenler. O sayfada Latch'i kapat. | UM -08-, -09-; FW (Firmware 12) |

## Arpej, Note Repeat, sequencer

| Görülen | Dene | Kaynak |
|---|---|---|
| Arpej kapanmıyor | Latch açık: **ARP + K7** kapat, sonra ARP'a bas. | UM -05- |
| Note Repeat kapanmıyor | Latch açık: **NOTE REPEAT + K5** kapat, sonra NOTE REPEAT'e bas. | UM -06- |
| Sequencer başlamıyor | ARP ya da Note Repeat açıkken çalışmaz. İkisini de kapat. | UM -09- |
| Kapatınca pattern gitti | Kapatmadan önce **SAVE**'i kullan (V013 ve sonrası). | FW (Firmware 13); UM -11- |
| Drum modu yanlış kanaldan gönderiyor | Bilinen bir bildirim. Her kanalın notasını MidiSuite'te ayarla; pad kanalına bak (**Globe + K3**). | DOCS; UM -11- |
| Tempo kayıyor | V016 kararsız tempoyu düzeltti. Güncelle. | FW (Firmware 16) |

## DAW'da

| Görülen | Dene | Kaynak |
|---|---|---|
| Transport padleri (play, stop, record) çalışmıyor | DAW presetleri 1–6, pad 25–32 (**KNOB BANK + FADER BANK**). Mackie Control yüzeyini port 3'e kur, [DAW-SETUP.tr.md](DAW-SETUP.tr.md)'ye bak. | DAW P1–P2 |
| Faderlar yanlış kanalları kontrol ediyor | Pad 30 ve 31 önceki / sonraki kanal bankasına geçer. | DAW P2 |
| FL Studio: sadece notalar çalışıyor | `MIDIIN3`'ü Mackie Control Universal, `MIDIIN2`'yi generic controller yap. Bu klavyeye özel bir script: [fl-studio-smk37](https://github.com/anilalperoner/fl-studio-smk37). | DAW P3 |

## Firmware güncellemeleri

| Görülen | Dene | Kaynak |
|---|---|---|
| Güncelleme programı klavyeyi bulmuyor | Veri kablosu; DAW'ları, MidiSuite'i ve Web MIDI açık sekmeleri kapat. | BK |
| Güncelleme yarıda kaldı / ekranda UPDATE MODE yazıyor | Kapatıp aç, aynı güncellemeyi yeniden çalıştır: yükleyici kaldığı yerden devam eder. | BK; PG |
| Özel firmware yükleyicisi klavyenin eski olduğunu söylüyor | Çoğu **V016** ister. Önce M-VAVE'in programıyla güncelle. | BK |

## Özel firmware

| Görülen | Dene | Kaynak |
|---|---|---|
| Yükleyici klavyeyi bulmuyor | Veri kablosu; MIDI portunu kullanan her programı kapat. | PG; BK |
| `needs mido and python-rtmidi` | Kurulu oldukları Python ortamını etkinleştir ya da `pip install mido python-rtmidi`. | PG |
| %3'te takıldı, `USB LOST` | Hızlı kurulum SMK'de çalışmaz: klasik kurulumu kullan (`--classic`; yeni yükleyiciler kendisi geçer). | PG |
| Yükleyici paketi reddediyor | Başka bir modelin paketi (FM-1, Elite ya da MKE). SMK-37 Pro'nun paketini kullan. | PG |
| Bir kesintiden sonra ekranda UPDATE MODE yazıyor | Aynı kurulumu yeniden çalıştır, kaldığı yerden devam eder. Geçmezse stok V016 paketini kur. | PG; BK |
| Bilgisayar `WL82 UBOOT1.00` adlı bir diski biçimlendirmeyi öneriyor | **İptal et.** Bu çipin boot modu, disk değil. Çıkmak için klavyeyi kapatıp aç. | BK |
| Kurulumdan sonra yanlış sürüm çalışıyor | Eski bir kopya kurulmuş. Dosyanın SHA-256'sını, sonra `--info`'yu kontrol et. | PG |
| Güncellemeden sonra ayarlar sıfırlandı | Firmware'in ayar kaydı değişmiş. Ayarları yeniden yap. | PG |
| Stok klavyemi geri istiyorum | M-VAVE'in V016 paketini firmware'in yükleyicisiyle ya da M-VAVE'in programıyla kur. | BK |
| Bir kurulumdan sonra Bluetooth eşleşmesi ya da kalibrasyon bozuldu | Nadir. Bu alanlar sadece senin cihazında var: **kendi** yedeğinden yalnızca `0xC0000–0xC1FFF`'i geri yaz. [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup/blob/main/README.tr.md)'a bak. | BK |
| Hiçbir şey tepki vermiyor (ekran yok, USB yok) | Port kitinin hafiften ağıra kurtarma adımlarına bak: [fm1-to-smk37 docs/02](https://github.com/genkigenki/fm1-to-smk37/blob/main/docs/02-update-and-recovery.md). | KIT |

## Hâlâ olmadı mı?

[Bir soru aç](https://github.com/anilalperoner/smk37-faq/issues/new/choose). Firmware sürümünü, bilgisayarı ya da
telefonu, bağlantıyı (USB ya da Bluetooth), ne yaptığını ve ne gördüğünü yaz. Bir çözüm bulduysan aynı formda yeri
var: istersen adınla birlikte buraya eklenir.
