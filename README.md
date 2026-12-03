# SMK-37 FAQ

**[Türkçe](README.tr.md)**

Questions and answers, and fixes for common problems, for the **M-VAVE SMK-37 Pro**: the stock firmware, USB,
Bluetooth, MIDI, DAWs, the built-in FM synth, the sequencer, updates and custom firmware.

Every answer says where it comes from: M-VAVE's manuals, the community's documentation, or a test on a real unit.
When something is not documented anywhere, the answer says that instead of guessing.

Unofficial; not affiliated with M-VAVE.

## Start here

| | |
|---|---|
| **[FAQ](FAQ.md)** | Questions and answers, by topic: basics, power, USB, Bluetooth, MIDI out, controls, arpeggiator, synth, sequencer, firmware, custom firmware. |
| **[Troubleshooting](TROUBLESHOOTING.md)** | "I see this → try that" tables. |
| **[DAW setup](DAW-SETUP.md)** | Ableton Live, FL Studio, Cubase, Logic, Bitwig, Studio One, GarageBand: M-VAVE's picture-only manual written out. |
| **[Sources](SOURCES.md)** | What each source key means and how sure an answer is. |

## The ten most common problems

| Problem | Quick fix | More |
|---|---|---|
| The computer doesn't see the keyboard | Use a **USB data cable** (many only charge), another port, no hub. | [Troubleshooting](TROUBLESHOOTING.md#usb-and-the-computer) |
| No sound from the audio jack | Press **PATCH**; volume is **PARA + K4**; on V016 check Local Control. | [FAQ](FAQ.md#no-sound-comes-out-of-the-audio-jack) |
| Bluetooth MIDI doesn't work on Windows | Needs Bluetooth 5.0 and M-VAVE's **BT MIDI Connector**. | [FAQ](FAQ.md#how-do-i-connect-bluetooth-midi-on-each-system) |
| Bluetooth MIDI on a phone or tablet | Connect inside the app (GarageBand: Settings → Advanced → Bluetooth MIDI Devices), choose **SMK-37 Pro_BLE**. | [FAQ](FAQ.md#why-are-there-two-bluetooth-entries) |
| It won't connect to a new computer | Forget it on the old host first. | [FAQ](FAQ.md#it-keeps-reconnecting-to-my-old-computer-how-do-i-move-it-to-another-device) |
| Arpeggiator or Note Repeat won't turn off | **Latch** is on: ARP + K7 / NOTE REPEAT + K5. | [FAQ](FAQ.md#the-arpeggiator-or-note-repeat-will-not-turn-off) |
| The sequencer won't start | Turn ARP and Note Repeat off. | [FAQ](FAQ.md#the-sequencer-does-not-start) |
| Every key plays at full volume | **Globe + K4**: velocity curve 4 is fixed. | [FAQ](FAQ.md#every-key-plays-at-full-volume) |
| Wheels stopped after a factory reset | Update to V016 (wheel calibration added in V012). | [FAQ](FAQ.md#the-pitch-or-mod-wheel-stopped-working-after-a-factory-reset) |
| DAW transport pads do nothing | Pads 25–32 with **KNOB BANK + FADER BANK**, Mackie Control on port 3. | [DAW setup](DAW-SETUP.md) |

## Quick reference

| Do | How |
|---|---|
| Knobs 9–16 / faders 5–8 / pads 17–32 | KNOB BANK / FADER BANK / both together |
| Key / pad MIDI channel | Globe + K2 / Globe + K3 |
| Velocity curve keys / pads | Globe + K4 / Globe + K5 |
| Pad aftertouch | Globe + K6 |
| Pedal sustain or expression | Globe + K7 |
| Control presets 1–8 | Globe + K1 |
| Factory reset | Globe + Right → K8 |
| Choose a sound | PATCH + K1–K4 (banks A–D), save with K8 |
| Clear a sequencer pattern | SEQ + Right → Clean Pattern → the Reset key (last C) |

Source: the M-VAVE user manual, pages -04- to -11- ([SOURCES.md](SOURCES.md)).

## Ask, or add a fix

- **[Ask a question](https://github.com/anilalperoner/smk37-faq/issues/new?template=question.yml)**: firmware
  version, computer or phone, USB or Bluetooth, what you did and what you see.
- **[Share a fix](https://github.com/anilalperoner/smk37-faq/issues/new?template=fix.yml)**: what was wrong, what
  fixed it, on which firmware. With a source or a test, it goes into the FAQ.

Answers are added only with a source or a test on a real unit. No M-VAVE files and no flash dumps here.

## More around the SMK-37

- [awesome-smk37](https://github.com/anilalperoner/awesome-smk37): every custom firmware, tool and guide.
- [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup): back up the keyboard before any custom
  firmware.
- [smk37-switch](https://github.com/anilalperoner/smk37-switch): move between firmwares safely.
- [smk37-midi-map](https://github.com/anilalperoner/smk37-midi-map) and
  [fl-studio-smk37](https://github.com/anilalperoner/fl-studio-smk37): the keyboard as a MIDI controller.
- [smk-37-pro-docs](https://github.com/jonathaslacerda/smk-37-pro-docs): manuals, hardware, firmware history.

By [Anıl Öner](https://aniloner.com). Licence: [CC0-1.0](LICENSE).
