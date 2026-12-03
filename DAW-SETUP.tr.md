# SMK-37 Pro: DAW kurulumu

**[English](DAW-SETUP.md)** · [README](README.tr.md) · [SSS](FAQ.tr.md) · [Sorun giderme](TROUBLESHOOTING.tr.md) · [Kaynaklar](SOURCES.tr.md)

M-VAVE'in **DAW kurulum kılavuzundan** (kaynak anahtarı **DAW**, sayfa numaraları P1–P8); aslı sadece
görsellerden oluştuğu için yazıya döküldü. M-VAVE kılavuzda SMK25'in ekran görüntülerini kullanmış; bilgisayarında
`SMK-37 PRO` yazan yerde görsellerde `SMK25` yazıyor.

## İki port

| Windows'taki adı | Ne taşır | Ne olarak kullan |
|---|---|---|
| `MIDIIN2` / `MIDIOUT2 (SMK-37 PRO)` | tuşlar, padler, knoblar, faderlar | normal MIDI klavye / generic controller |
| `MIDIIN3` / `MIDIOUT3 (SMK-37 PRO)` | DAW kontrolü | **Mackie Control** |

macOS'ta Logic bunlara `SMK-37 PRO-Master` ve `SMK-37 PRO-MCP` diyor.
**Kaynak:** DAW P3–P7. *Kılavuz.*

## DAW presetleri ne yapar

**1–6** numaralı presetler Ableton Live, FL Studio, Cubase, Logic Pro X, Bitwig ve Studio One için. Kılavuzdaki
Preset 1: Scale kapalı, Chord kapalı, Arpej kapalı, Note Repeat kapalı, tuşlar kanal 1, padler kanal 10.

Pad 17–32 için **KNOB BANK + FADER BANK**'a birlikte bas:

| Kontrol | Yaptığı |
|---|---|
| Pad 17–24 | 1–8. kanallarda kaydı hazırlar (record arm) |
| Pad 25 | Play |
| Pad 26 | Stop |
| Pad 27 | Record |
| Pad 28 | Geri sar |
| Pad 29 | İleri sar |
| Pad 30 | önceki kanal bankası (ses seviyesi ve record arm) |
| Pad 31 | sonraki kanal bankası |
| Pad 32 | Undo |
| Knob 9–16 (**KNOB BANK**) | 1–8. kanalların ses seviyesi |

**Kaynak:** DAW P1–P2. *Kılavuz.*

## Ableton Live

1. Options → Preferences → **Link Tempo MIDI**.
2. MIDI Ports altında `SMK-37 PRO (Port 2)` ve `SMK-37 PRO (Port 3)` için giriş ve çıkışta **Track**, **Sync** ve
   **Remote**'u aç.
3. Control Surface, 1. satır: **MackieControl**, giriş ve çıkış `SMK-37 PRO (Port 3)`.
4. Control Surface, 2. satır: **None**, giriş ve çıkış `SMK-37 PRO (Port 2)`.

**Kaynak:** DAW P3. *Kılavuz.*

## FL Studio

1. Options → **MIDI Settings**.
2. Giriş `MIDIIN3 (SMK-37 PRO)`: controller type **Mackie Control Universal**; çıkışı da aynı port numarasına ayarla.
3. Giriş `MIDIIN2 (SMK-37 PRO)`: controller type **generic controller**.

Bu klavye için yapılmış bir kontrolcü script'i: [fl-studio-smk37](https://github.com/anilalperoner/fl-studio-smk37).
**Kaynak:** DAW P3. *Kılavuz.*

## Cubase

1. Studio → **Studio Setup**.
2. MIDI Port Setup'ta `MIDIIN2` ve `MIDIIN3`'ün etkin olduğundan emin ol. **Add Device → Mackie Control**.
3. Mackie Control'de: MIDI Input `MIDIIN3`, MIDI Output `MIDIOUT3`.

**Kaynak:** DAW P4. *Kılavuz.*

## Logic Pro X

1. Control Surfaces → Setup → New → Install: **Mackie Control** ve **Recording Light** ekle.
2. Recording Light: çıkış ve giriş portu `SMK-37 PRO-Master`.
3. Mackie Control: çıkış ve giriş portu `SMK-37 PRO-MCP`.

**Kaynak:** DAW P5. *Kılavuz.*

## Bitwig Studio

1. Settings → Controllers → **Add Controller**.
2. Hardware Vendor **Mackie**, ürün **MCU PRO**. Giriş `MIDIIN3`, çıkış `MIDIOUT3`.
3. İkinci bir kontrolcü ekle: Vendor **Generic**, ürün **MIDI Keyboard**, giriş `MIDIIN2`.

**Kaynak:** DAW P6. *Kılavuz.*

## Studio One

1. Options → **External Devices** → Add.
2. Mackie → Control: Receive From `MIDIIN3`, Send To `MIDIOUT3`.
3. **New Keyboard** ekle: Receive From `MIDIIN2`, Send To `MIDIOUT2`.

**Kaynak:** DAW P7. *Kılavuz.*

## GarageBand (iOS)

1. GarageBand'de: Ayarlar → **Gelişmiş** → **Bluetooth MIDI Aygıtları**, klavyeyi bağla.
2. Play, Stop, Record, Rewind ve Fast Forward, GarageBand'in transport'una kendiliğinden eşlenir.

**Kaynak:** DAW P8. *Kılavuz.*

## Diğer DAW'lar

MIDI klavye kabul eden her DAW'da notalar için port 2, Mackie Control destekleyen her DAW'da port 3 kullanılabilir.
Reaper, Ardour ve diğerleri M-VAVE'in kılavuzunda yok. Birini kurduysan
[nasıl yaptığını paylaş](https://github.com/anilalperoner/smk37-faq/issues/new/choose).

Stok firmware'de her kontrolün ne gönderdiği [smk37-midi-map](https://github.com/anilalperoner/smk37-midi-map)'te
ölçülüyor.
