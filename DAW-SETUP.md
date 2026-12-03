# SMK-37 Pro: DAW setup

**[Türkçe](DAW-SETUP.tr.md)** · [README](README.md) · [FAQ](FAQ.md) · [Troubleshooting](TROUBLESHOOTING.md) · [Sources](SOURCES.md)

From M-VAVE's **DAW setup manual** (source key **DAW**, page numbers P1–P8), written out as text because the
original is pictures only. M-VAVE reused screenshots from the SMK25 in it, so the pictures say `SMK25` where your
computer shows `SMK-37 PRO`.

## The two ports

| Windows name | What it carries | Use as |
|---|---|---|
| `MIDIIN2` / `MIDIOUT2 (SMK-37 PRO)` | keys, pads, knobs, faders | a normal MIDI keyboard / generic controller |
| `MIDIIN3` / `MIDIOUT3 (SMK-37 PRO)` | DAW control | **Mackie Control** |

On macOS, Logic names them `SMK-37 PRO-Master` and `SMK-37 PRO-MCP`.
**Source:** DAW P3–P7. *Manual.*

## What the DAW presets do

Presets **1–6** are for Ableton Live, FL Studio, Cubase, Logic Pro X, Bitwig and Studio One. Preset 1 in the
manual: Scale off, Chord off, Arpeggiator off, Note Repeat off, keys on channel 1, pads on channel 10.

Press **KNOB BANK + FADER BANK** together for pads 17–32:

| Control | Does |
|---|---|
| Pads 17–24 | arm recording on tracks 1–8 |
| Pad 25 | Play |
| Pad 26 | Stop |
| Pad 27 | Record |
| Pad 28 | Rewind |
| Pad 29 | Fast forward |
| Pad 30 | previous bank of tracks (volume and record arm) |
| Pad 31 | next bank of tracks |
| Pad 32 | Undo |
| Knobs 9–16 (**KNOB BANK**) | volume of tracks 1–8 |

**Source:** DAW P1–P2. *Manual.*

## Ableton Live

1. Options → Preferences → **Link Tempo MIDI**.
2. Under MIDI Ports, turn on **Track**, **Sync** and **Remote** for `SMK-37 PRO (Port 2)` and `SMK-37 PRO (Port 3)`,
   input and output.
3. Control Surface, line 1: **MackieControl**, input and output `SMK-37 PRO (Port 3)`.
4. Control Surface, line 2: **None**, input and output `SMK-37 PRO (Port 2)`.

**Source:** DAW P3. *Manual.*

## FL Studio

1. Options → **MIDI Settings**.
2. Input `MIDIIN3 (SMK-37 PRO)`: controller type **Mackie Control Universal**, and set the output to the same port
   number.
3. Input `MIDIIN2 (SMK-37 PRO)`: controller type **generic controller**.

A controller script made for this keyboard: [fl-studio-smk37](https://github.com/anilalperoner/fl-studio-smk37).
**Source:** DAW P3. *Manual.*

## Cubase

1. Studio → **Studio Setup**.
2. Make sure `MIDIIN2` and `MIDIIN3` are active under MIDI Port Setup. **Add Device → Mackie Control**.
3. In Mackie Control: MIDI Input `MIDIIN3`, MIDI Output `MIDIOUT3`.

**Source:** DAW P4. *Manual.*

## Logic Pro X

1. Control Surfaces → Setup → New → Install: add **Mackie Control** and **Recording Light**.
2. Recording Light: output and input port `SMK-37 PRO-Master`.
3. Mackie Control: output and input port `SMK-37 PRO-MCP`.

**Source:** DAW P5. *Manual.*

## Bitwig Studio

1. Settings → Controllers → **Add Controller**.
2. Hardware Vendor **Mackie**, product **MCU PRO**. Input `MIDIIN3`, output `MIDIOUT3`.
3. Add a second controller: Vendor **Generic**, product **MIDI Keyboard**, input `MIDIIN2`.

**Source:** DAW P6. *Manual.*

## Studio One

1. Options → **External Devices** → Add.
2. Mackie → Control: Receive From `MIDIIN3`, Send To `MIDIOUT3`.
3. Add **New Keyboard**: Receive From `MIDIIN2`, Send To `MIDIOUT2`.

**Source:** DAW P7. *Manual.*

## GarageBand (iOS)

1. In GarageBand: Settings → **Advanced** → **Bluetooth MIDI Devices**, and connect the keyboard.
2. Play, Stop, Record, Rewind and Fast Forward map to GarageBand's transport on their own.

**Source:** DAW P8. *Manual.*

## Other DAWs

Any DAW that takes a MIDI keyboard works on port 2 for notes, and any DAW that supports Mackie Control can use
port 3. Reaper, Ardour and others are not in M-VAVE's manual. If you set one up,
[share how](https://github.com/anilalperoner/smk37-faq/issues/new/choose).

What each control sends on the stock firmware is being measured in [smk37-midi-map](https://github.com/anilalperoner/smk37-midi-map).
