# SMK-37 Pro: troubleshooting

**[Türkçe](TROUBLESHOOTING.tr.md)** · [README](README.md) · [FAQ](FAQ.md) · [DAW setup](DAW-SETUP.md) · [Sources](SOURCES.md)

Find what you see in the left column. Try the steps in order. The keys in the **Source** column are explained in
[SOURCES.md](SOURCES.md). Anything marked *report* is what users wrote, not a confirmed fix.

**First, always:** a **USB data cable** (many USB-C cables only charge), a different USB port, and the keyboard
on the newest official firmware, **V016**.

## Contents

- [Power and charging](#power-and-charging)
- [USB and the computer](#usb-and-the-computer)
- [Bluetooth](#bluetooth)
- [Sound and the built-in synth](#sound-and-the-built-in-synth)
- [Keys, pads, wheels and knobs](#keys-pads-wheels-and-knobs)
- [Arpeggiator, Note Repeat, sequencer](#arpeggiator-note-repeat-sequencer)
- [In the DAW](#in-the-daw)
- [Firmware updates](#firmware-updates)
- [Custom firmware](#custom-firmware)
- [Still stuck?](#still-stuck)

## Power and charging

| You see | Try | Source |
|---|---|---|
| Does not turn on | Charge it over USB-C for a while (red light = charging), then use the power switch on the back. It also runs on USB power alone. | UM -01-, -03-, -12- |
| The light stays red | Still charging. Green means full. | UM -01- |
| The battery runs out quickly | The rated time is about 10 hours (2000 mAh). Much shorter than that, with a full charge, can mean a worn cell: contact the seller or M-VAVE. | UM -12- |

## USB and the computer

| You see | Try | Source |
|---|---|---|
| The computer sees nothing | A data cable, not a charge-only one. Another USB port, no hub. Power the keyboard off and on. | BK (Troubleshooting) |
| It charges but no MIDI device appears | Same: almost always a charge-only cable. | BK |
| A program says the MIDI port is busy | Another program holds the port: a DAW, MidiSuite, an updater, a browser tab with Web MIDI. Close them. On Windows, only one program at a time can usually open a MIDI port. | BK; PG (Installing) |
| Three MIDI ports appear and I don't know which to use | Notes and controls: port 2 (`MIDIIN2`). DAW control (Mackie): port 3 (`MIDIIN3`). See [DAW-SETUP.md](DAW-SETUP.md). | DAW P3–P7 |
| Windows 11: an M-VAVE device disappears or mixes up when several are plugged in | Reported for the SMK25 Mini, SMC-Pad Pocket and SMC-Mixer on the new Windows MIDI stack, because those units share one serial number. Plug each one into the same USB port every time. **Not confirmed for the SMK-37 Pro.** | IL (*report*) |
| No audio device "SMK-37 Pro" for playback | Choose it as the output device in the system sound settings. It appears together with the MIDI device over USB. | UM -01- |
| I can't record the keyboard's sound on Windows | USB audio input on Windows needs a virtual ASIO driver (the DAW manual shows ASIO4ALL). Or record the 3.5 mm audio out through an audio interface. | UM -02-; DAW P4 |

## Bluetooth

| You see | Try | Source |
|---|---|---|
| The keyboard is not in the Bluetooth list | Hold **BT** until the light flashes. Bluetooth is on by default. | UM -02- |
| It connects to the old computer, not the new one | Forget (remove) it on the old host first. It reconnects automatically to the last host. | UM -02- |
| Windows pairs it but no MIDI appears | Windows needs Bluetooth 5.0 and M-VAVE's **BT MIDI Connector** (Windows 10 or later). Pairing in the system settings alone does not give MIDI. | UM -02-, -12- |
| Mac: no Bluetooth MIDI | Audio MIDI Setup → MIDI Studio → Bluetooth icon → Connect. | UM -12- |
| iPhone / iPad / Android: no MIDI | Connect from inside the music app (GarageBand: Settings → Advanced → Bluetooth MIDI Devices), not from the system settings. Choose **SMK-37 Pro_BLE**. | UM -12-; DAW P8 |
| Sound goes to the keyboard but there's no MIDI (or the other way round) | Two entries: **SMK-37 Pro** is audio, **SMK-37 Pro_BLE** is MIDI. Connect the one you need. | UM -02- |
| Notes drop or the connection breaks | Move closer, away from other wireless devices, charge the keyboard. Update to V016. For notes that must not be late (recording), use USB. | general advice; FW |
| A host without a screen (ESP32, Woovebox …) won't pair or keeps dropping | A third-party V016 patch targets exactly this. Not tested here. | BLE (*report*) |

## Sound and the built-in synth

| You see | Try | Source |
|---|---|---|
| No sound from the audio jack | Press **PATCH** (no sound when it is unpressed). Raise the volume: **PARA + K4**. On V016, check **Local Control** on the Patch page. | UM -08-; FW |
| Every note sounds twice | The DAW sends your notes back to the keyboard while the keys also play the synth. Turn off the DAW's MIDI thru to the keyboard, or turn **Local Control** off (V016). | FW (Local Control) |
| Clicks or pops when changing sounds or effects | Several popping fixes are in V013. Update to V016. | FW (Firmware 13) |
| Notes sound late | V013 fixed a latency linked to power saving, V016 a delay in sending key notes. Update to V016. Users still found some sounds slow; the custom firmwares have different engines. | FW; ELK (*report*) |
| Short clicks in a recording | Reported as buffer overruns. Record again, or record the 3.5 mm out through an interface. | ELK (*report*) |
| A note keeps sounding after moving the mod wheel | Fixed in V012. Update. | FW (Firmware 12) |
| A loaded DX7 patch sounds wrong | The engine is DX7 compatible "with some issues and glitches". Try another patch from the same bank. | DOCS |
| The reverb is shorter than before | One user found the reverb shorter from V013 on. | FW (unofficial note) |

## Keys, pads, wheels and knobs

| You see | Try | Source |
|---|---|---|
| Every key plays at full velocity | **Globe + K4**: the velocity curve is on 4 (fixed). Choose another value. Pads: **Globe + K5**. | UM -07- |
| Wrong notes, or notes jump to other notes | **Scale** is on: it moves notes outside the scale into it. Turn Scale off. Also check **Chord** and the octave buttons. | UM -06-, -07- |
| The pads hold a note and send pressure | Pad aftertouch is on: **Globe + K6** turns it off. | UM -07- |
| The DAW gets notes on the wrong channel | **Globe + K2** (keys) and **Globe + K3** (pads). Defaults: keys 1, pads 10. | UM -07- |
| The pitch or mod wheel stopped after a factory reset | A known report. V012 added a calibration mode for the wheels; update to V016. How to enter that mode is **not documented**: please [tell us](https://github.com/anilalperoner/smk37-faq/issues/new/choose) if you know. | DOCS; FW |
| The pitch wheel's centre is not in the middle | V016 set the centre to 64. Update. | FW (Firmware 16) |
| The wheels move in steps, not smoothly | Fixed in V012. Update. | FW (Firmware 12) |
| The sustain pedal sends wrong messages | Fixed in V012. Also check **Globe + K7**: Sustain, not Expression. | FW; UM -07- |
| A knob does nothing in the DAW | Check the bank (**KNOB BANK** moves to 9–16) and the preset (**Globe + K1**). Set what it sends in MidiSuite. | UM -04-, -07- |
| The knobs only change the synth's sound | On a PATCH, PARA or FX page with **Latch** on, the knobs edit the synth. Turn Latch off on that page. | UM -08-, -09-; FW (Firmware 12) |

## Arpeggiator, Note Repeat, sequencer

| You see | Try | Source |
|---|---|---|
| The arpeggiator won't turn off | Latch is on: **ARP + K7** off, then press ARP. | UM -05- |
| Note Repeat won't turn off | Latch is on: **NOTE REPEAT + K5** off, then press NOTE REPEAT. | UM -06- |
| The sequencer won't start | It can't run with ARP or Note Repeat on. Turn both off. | UM -09- |
| The pattern is gone after power off | Use **SAVE** (V013 and later) before you turn it off. | FW (Firmware 13); UM -11- |
| Drum mode sends on the wrong channel | A known report. Set each track's note in MidiSuite; check the pad channel (**Globe + K3**). | DOCS; UM -11- |
| The tempo drifts | V016 fixed an unstable tempo. Update. | FW (Firmware 16) |

## In the DAW

| You see | Try | Source |
|---|---|---|
| Transport pads (play, stop, record) do nothing | Use DAW presets 1–6, pads 25–32 (**KNOB BANK + FADER BANK**). Set up the Mackie Control surface on port 3, see [DAW-SETUP.md](DAW-SETUP.md). | DAW P1–P2 |
| The faders control the wrong tracks | Pads 30 and 31 move to the previous / next bank of tracks. | DAW P2 |
| FL Studio: only notes work | Set `MIDIIN3` to Mackie Control Universal and `MIDIIN2` to generic controller. A dedicated script is in [fl-studio-smk37](https://github.com/anilalperoner/fl-studio-smk37). | DAW P3 |

## Firmware updates

| You see | Try | Source |
|---|---|---|
| The updater does not find the keyboard | Data cable; close DAWs, MidiSuite and browser tabs with Web MIDI. | BK |
| The update stopped halfway / the screen says UPDATE MODE | Power off and on, then run the same update again: the loader continues where it stopped. | BK; PG |
| A custom firmware installer says the keyboard is too old | Many need **V016**. Update with M-VAVE's updater first. | BK |

## Custom firmware

| You see | Try | Source |
|---|---|---|
| The installer finds no keyboard | Data cable; close every program using the MIDI port. | PG; BK |
| `needs mido and python-rtmidi` | Activate the Python environment where they are installed, or `pip install mido python-rtmidi`. | PG |
| Stuck at 3 %, `USB LOST` | The fast install does not work on the SMK: use the classic install (`--classic`; newer installers switch by themselves). | PG |
| The installer refuses the package | It is for another model (an FM-1, Elite or MKE package). Use the package for the SMK-37 Pro. | PG |
| The screen says UPDATE MODE after an interruption | Run the same install again; it resumes. If it stays, install the stock V016 package. | PG; BK |
| The computer offers to format a disk called `WL82 UBOOT1.00` | **Cancel.** It is the chip's boot mode, not a disk. Power the keyboard off and on to leave it. | BK |
| The wrong version runs after an install | You installed an older copy. Check the file's SHA-256, then `--info`. | PG |
| Settings reset after an update | The firmware's settings changed. Set them again. | PG |
| I want my stock keyboard back | Install M-VAVE's V016 package with the firmware's installer or with M-VAVE's updater. | BK |
| Bluetooth pairing or calibration is broken after an install | Rare. Those ranges live only on your unit: write back only `0xC0000–0xC1FFF` from **your own** backup. See [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup#using-the-backup-later). | BK |
| Nothing responds at all (no screen, no USB) | See the port kit's recovery steps, mild to severe: [fm1-to-smk37 docs/02](https://github.com/genkigenki/fm1-to-smk37/blob/main/docs/02-update-and-recovery.md). | KIT |

## Still stuck?

[Open a question](https://github.com/anilalperoner/smk37-faq/issues/new/choose). Write the firmware version, the
computer or phone, the cable (USB or Bluetooth), what you did, and what you see. If you found a fix, the same form
has a place for it: it will be added here with your name, if you want.
