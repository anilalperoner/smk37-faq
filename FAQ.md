# SMK-37 Pro: questions and answers

**[Türkçe](FAQ.tr.md)** · [README](README.md) · [Troubleshooting](TROUBLESHOOTING.md) · [DAW setup](DAW-SETUP.md) · [Sources](SOURCES.md)

Answers for the **stock firmware V016**, unless a question says otherwise. The keys in each **Source** line are
explained in [SOURCES.md](SOURCES.md).

## Contents

1. [The basics](#1-the-basics)
2. [Power and battery](#2-power-and-battery)
3. [USB](#3-usb)
4. [Bluetooth](#4-bluetooth)
5. [MIDI out and the pedal](#5-midi-out-and-the-pedal)
6. [Controls: banks, Globe, velocity](#6-controls-banks-globe-velocity)
7. [Arpeggiator, Note Repeat, Scale, Chord](#7-arpeggiator-note-repeat-scale-chord)
8. [The built-in FM synth](#8-the-built-in-fm-synth)
9. [The sequencer](#9-the-sequencer)
10. [Stock firmware, updates, factory reset](#10-stock-firmware-updates-factory-reset)
11. [Custom firmware](#11-custom-firmware)

---

## 1. The basics

### What is the SMK-37 Pro?
A 37-key MIDI keyboard controller with a built-in FM synth that is compatible with the Yamaha DX7. It has 16 RGB
pads with velocity and aftertouch, eight endless encoders, four faders, pitch and mod wheels, a 1.54" screen, a
step sequencer, an arpeggiator, Note Repeat, Scale and Chord modes, Bluetooth MIDI, a 2000 mAh battery, USB-C
(MIDI and audio), a 3.5 mm audio out, a 3.5 mm MIDI out and a 1/4" pedal input.
**Source:** UM -01- (Function Overview), -12- (specifications); DOCS (Specifications). *Manual.*

### Are the Elite, the MKE-P37 and the Starrykey 37 Play the same keyboard?
Close relatives, but their firmware files are different. Use the package made for your model. The Donner
Starrykey 37 Play takes the Pro's custom firmware packages, according to the firmware catalogue.
**Source:** DOCS ("ATTENTION: There are some variations…"); AW (models line). *Manual / Report.*

### How many notes can the synth play at once?
12.
**Source:** DOCS (Internal Synthesis Engine: "Polyphony: 12 notes"). *Report (community documentation).*

### Which software does M-VAVE provide?
- **MidiSuite** (Windows, macOS, iOS, Android): sets what the knobs, faders and pads send, stores presets 1–8,
  imports synth presets.
- **M-Upgrade** (Windows, macOS): installs official firmware updates.
- **BT MIDI Connector / Sinco Connector** (Windows 10 or later): Bluetooth MIDI on Windows.

The download links are listed in smk-37-pro-docs.
**Source:** UM -04-, -07-, -12-; DOCS (Software and Apps). *Manual.*

### Does it need a driver?
Not for MIDI over USB: it is class compliant. Recording its audio over USB on Windows needs an ASIO driver (see
[USB](#3-usb)). Bluetooth MIDI on Windows needs the BT MIDI Connector.
**Source:** UM -01-, -12-. *Manual.*

---

## 2. Power and battery

### How do I charge it, and what do the lights mean?
Plug it into USB-C. It charges while it is connected. **Red** means charging, **green** means full.
**Source:** UM -01-. *Manual.*

### How long does the battery last?
Up to about 10 hours, from a 2000 mAh, 3.7 V cell (type 704060).
**Source:** UM -12-. *Manual.*

### Can it run on USB power alone?
Yes. The manual lists "battery supplied or USB-bus-powered".
**Source:** UM -12-. *Manual.*

### Can I fit a bigger battery?
One user fitted a 3600 mAh cell. It needed soldering because the connectors were different. This is not
something M-VAVE documents, and opening the case is at your own risk.
**Source:** ELK. *Report (one user).*

---

## 3. USB

### What does the computer see over USB?
A MIDI device and an audio device, with no driver. The keyboard charges at the same time.
**Source:** UM -01-. *Manual.*

### Why do I see two or three MIDI ports?
The keyboard has more than one port. The second is for the keys and controls, and the third is for DAW control
(Mackie Control). On Windows they show as `MIDIIN2 (SMK-37 PRO)` and `MIDIIN3 (SMK-37 PRO)`, with `MIDIOUT2` /
`MIDIOUT3`. On macOS, Logic shows `SMK-37 PRO-Master` and `SMK-37 PRO-MCP`. See [DAW-SETUP.md](DAW-SETUP.md).
**Source:** DAW P3–P7. *Manual.*

### How do I play computer audio through the keyboard's audio jack?
Set the computer's audio output device to **SMK-37 Pro**. The sound comes out of the 3.5 mm audio jack, and you
can play the built-in synth on top of it.
**Source:** UM -01-. *Manual.*

### How do I record the built-in synth into the computer over USB?
- **macOS:** Core Audio, no driver. Set the input device to SMK-37 Pro.
- **Windows:** install a virtual ASIO driver, then set the input device to SMK-37 Pro in the recording software.
  (The DAW manual's Cubase pictures use ASIO4ALL v2.)
- **Or a cable:** the 3.5 mm audio out into an audio interface.

**Source:** UM -02-; DAW P4 (screenshot). *Manual.*

### What is "USB Rec" in the Globe menu?
Added in V016. It is described as an option to mix the audio input into the audio output.
**Source:** FW (Firmware 16: "Globe - Added USB Rec function…"). *Manual (changelog).* How each setting
behaves is **not documented**.

### Does it work with a phone or tablet over USB?
V012 fixed the port name that some devices showed over an OTG (phone or tablet) USB connection, so that use
exists. The manual itself describes only Bluetooth for iOS and Android.
**Source:** FW (Firmware 12: OTG port name fix); UM -02-, -12-. *Manual.* A tested list of phones is **not
documented**.

---

## 4. Bluetooth

### Why are there two Bluetooth entries?
**SMK-37 Pro** is the audio device (the computer or phone plays sound through the keyboard). **SMK-37 Pro_BLE**
is Bluetooth MIDI.
**Source:** UM -02-. *Manual.*

### How do I turn Bluetooth on, and what does the light mean?
Bluetooth is on by default. Hold the **BT** button: a **flashing** light means it is waiting, a **steady** light
means it is connected.
**Source:** UM -02-. *Manual.*

### How do I connect Bluetooth MIDI on each system?
- **macOS:** Audio MIDI Setup → MIDI Studio → the Bluetooth icon → find the keyboard → Connect.
- **Windows:** needs Bluetooth 5.0 and M-VAVE's **BT MIDI Connector** (Sinco Connector), Windows 10 or later.
  The Windows Bluetooth settings alone are not enough for MIDI.
- **iOS / Android:** connect from inside an app that supports BLE MIDI (GarageBand, FL Studio Mobile …), not
  from the system Bluetooth settings. In GarageBand on iOS: Settings → Advanced → Bluetooth MIDI Devices.

**Source:** UM -02-, -12-; DAW P8. *Manual.*

### It keeps reconnecting to my old computer. How do I move it to another device?
It reconnects automatically to the last host. Before you connect it to a different one, **forget** (remove) it in
the Bluetooth settings of the current host.
**Source:** UM -02-. *Manual.*

### Does GarageBand on iOS control the transport?
Yes. Once it is connected, the Play, Stop, Record, Rewind and Fast Forward pads map to GarageBand's transport
on their own.
**Source:** DAW P8. *Manual.*

### My Bluetooth MIDI host has no screen (Woovebox, an ESP32 device …) and pairing fails or drops.
A third-party patch of stock V016 describes five Bluetooth flaws behind this, including pairing that needs a
passkey display and a tight connection timeout. It is built on V016, keeps USB MIDI working, and installs with
its own flasher. This repository has not tested it.
**Source:** BLE. *Report.*

---

## 5. MIDI out and the pedal

### How do I connect a hardware synth?
Through the 3.5 mm MIDI out, with a **Type A** TRS-to-DIN adapter. The manual also mentions M-VAVE's wireless MIDI
adapters.
**Source:** UM -02-, -03-; DOCS ("MIDI TRS Out Type A"). *Manual.*

### What kind of pedal can I use?
A 1/4" sustain pedal. Hold **Globe** and turn **K7** to switch the input between **Sustain** and **Expression**.
In Expression mode the pedal sends a continuous message that you set in MidiSuite.
**Source:** UM -03-, -07-. *Manual.*

---

## 6. Controls: banks, Globe, velocity

### How do I reach knobs 9–16, faders 5–8 and pads 17–32?
- **KNOB BANK**: knobs 9–16.
- **FADER BANK**: faders 5–8.
- **KNOB BANK + FADER BANK together**: pads 17–32.

**Source:** UM -04-; DAW P1. *Manual.*

### How do I change what a knob, fader or pad sends?
Use MidiSuite. The knobs can send CC, aftertouch or pitch. Save your setup to one of the presets 1–8, then choose
the preset with **Globe + K1**.
**Source:** UM -04-, -07-. *Manual.*

### Can I map the mod wheel in my DAW?
Yes. It sends a continuous CC, so the DAW's MIDI Learn picks it up.
**Source:** UM -03-. *Manual.* Which CC numbers each control sends on V016 is being measured in
[smk37-midi-map](https://github.com/anilalperoner/smk37-midi-map).

### What is in the Globe menu?
Hold **Globe** and turn a knob:

| Knob | Setting |
|---|---|
| K1 | Preset 1–8 (control setups from MidiSuite) |
| K2 | Key MIDI channel 1–16 (or Globe + the channel number printed above the keys) |
| K3 | Pad MIDI channel 1–16 (or Globe + pad 1–16) |
| K4 | Key velocity curve; **4 = fixed full velocity** |
| K5 | Pad velocity curve |
| K6 | Pad aftertouch on / off |
| K7 | Pedal: Sustain or Expression |

**Globe + Right** opens the next page, which has **factory reset** (K8).
**Source:** UM -07-. *Manual.*

### Every key plays at full volume.
The key velocity curve is on **4** (fixed full velocity). Hold **Globe** and turn **K4** to another value. The pads
have their own curve on **K5**.
**Source:** UM -07-. *Manual.*

### What are the default MIDI channels?
On the Globe page in the manual: keys on channel **1**, pads on channel **10**. The DAW manual's Preset 1 shows the
same.
**Source:** UM -07-; DAW P1. *Manual.*

---

## 7. Arpeggiator, Note Repeat, Scale, Chord

### How do I set the arpeggiator?
Press **ARP**. Hold ARP and turn a knob: K1 Mode (Up, Down, Incl, Excl, Random, Order, Repeat), K2 Octave, K3 Gate,
K4 Swing, K5 Tempo, K6 Rate, K7 Latch.
**Source:** UM -04-, -05-. *Manual.*

### The arpeggiator (or Note Repeat) will not turn off.
**Latch** is on. With Latch on, the ARP (or NOTE REPEAT) button does not switch the function off. Turn Latch off
first (ARP + K7, NOTE REPEAT + K5), then press the button.
**Source:** UM -05-, -06-. *Manual.*

### What does Note Repeat do?
Holding a pad repeats it. Hold NOTE REPEAT and turn: K1 Gate, K2 Swing, K3 Tempo, K4 Rate (1/4 to 1/32T), K5 Latch.
**Source:** UM -06-. *Manual.*

### What does Scale do?
It sets a base note (K1) and a scale (K2): Major, Minor, Dorian, Lydian, Major and Minor Pentatonic, World 1–5.
A note outside the scale is moved to one inside it: the scale's notes show blue, the corrected note grey.
**Source:** UM -06-. *Manual.* A small error in the World II scale was reported (DOCS, Known bugs).

### What does Chord do?
One key plays a chord. K1 chooses the quality (Major, Minor, Diminished, Augmented) and K2 the type (Triad, 7th,
9th, 11th, 13th). V016 expanded chord recognition.
**Source:** UM -07-; FW (Firmware 16). *Manual.*

---

## 8. The built-in FM synth

### No sound comes out of the audio jack.
1. **Patch** must be on. The manual says the audio output makes no sound when the Patch button is not pressed in.
2. Check the volume: hold **PARA** and turn **K4** (Volume).
3. On V016, check **Local Control** on the Patch page: off means the keys no longer play the internal synth.
4. Try headphones directly on the 3.5 mm audio jack.

**Source:** UM -08-; FW (Firmware 16: Local Control). *Manual.*

### How do I choose a sound?
Hold **PATCH** and turn K1–K4 to pick a sound in banks A–D. K5 Latch keeps the page on the screen while you play.
**Source:** UM -08-. *Manual.*

### What can I change on the keyboard?
- **PARA**: K1 Algorithm (32), K2 Feedback, K3 Mono/Poly, K4 Volume.
- **FX**: K1 Cutoff (low-pass), K2 Distortion, K3 Reverb, K4 Delay.

Both can be saved to the current preset. Other DX7 parameters are reached over USB MIDI (SysEx), from MidiSuite or
another editor.
**Source:** UM -01-, -08-, -09-. *Manual.*

### How do I save a sound?
On the Patch page, choose the slot and use **K8 SAVE**.
**Source:** UM -08-. *Manual.*

### Can I load DX7 patches (.syx)?
Yes. Import them with MidiSuite, or send the preset files over the USB MIDI port with other software, then choose
the save slot with K1–K4. The stock banks and MidiSuite's banks are collected in smk-37-pro-docs (with a list of
patch names). Users also mention the **patches.fm** librarian and Dexed cartridges. DX7 compatibility is described
as "with some issues and glitches".
**Source:** UM -08-; DOCS (SYSEX, Internal Synthesis Engine); ELK. *Manual / Report.*

### What is Local Control (V016)?
A Patch-page setting that stops the keys from playing the internal FM synth directly. It helps when the computer
sends the notes back to the keyboard and you hear each note twice.
**Source:** FW (Firmware 16: "Patch - Added Local Control feature"). *Manual (changelog).* The "notes twice" use is
the usual reason for Local Control on any synth.

### The synth sound has latency or small clicks.
- V013 fixed a latency linked to power saving. V016 fixed a delay in sending notes from the keys. Update to V016.
- Users reported clicks in recordings and latency that bothered them on some sounds.

**Source:** FW (Firmware 13 and 16); DOCS (Known bugs); ELK. *Manual / Report.*

---

## 9. The sequencer

### How does the sequencer work?
Press **SEQ**. It has 8 patterns, up to 64 steps each, and three modes. Hold SEQ for the settings: K1 Pattern,
K2 Mode, K3 Steps, K4 Gate, K5 Swing, K6 Tempo, K7 Rate.
- **Key mode:** the 16 pads are 16 steps. Hold a pad and press keys, or press **SEQ REC** and play (each key goes
  into the next step). Left and Right change the page of steps.
- **Drum mode:** the 16 pads are 16 drum tracks. Press a pad to choose it, press again to edit its steps.
- **Live mode:** records as you play, in real time.

**Source:** UM -09-, -10-, -11-. *Manual.*

### The sequencer does not start.
It cannot run while the **arpeggiator** or **Note Repeat** is on. Turn them off (and their Latch).
**Source:** UM -09-. *Manual.*

### How do I clear a pattern?
Hold **SEQ** and press **Right**, go to Clean Pattern, turn the knob and press the **Reset** key (printed on the
last C).
**Source:** UM -11-. *Manual.*

### Are patterns saved?
The manual says edits save to the current slot automatically. V013 added a manual **SAVE** (K7 on the page with
Clean Pattern). Use SAVE before you power off.
**Source:** UM -09-, -11-; FW (Firmware 13). *Manual.*

### Drum mode sends on the wrong MIDI channel.
A bug about the MIDI channel in Drum mode was reported. Choose each drum track's note in MidiSuite.
**Source:** DOCS (Known bugs); UM -11-. *Report.*

---

## 10. Stock firmware, updates, factory reset

### Which stock versions exist?
V011, V012, V013, V014, V015, **V016** (version 1.16, August 2026). V016 added USB Rec, Local Control, a pitch wheel
centre of 64 and a fix for the key latency.
**Source:** FW. *Manual (changelog).*

### How do I see which firmware I have?
- On a computer with Python, `fm1_install.py --info` (from Skiff or fm1-base) prints the identity, for example
  `SMK-37 Pro_016`. The [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup) script runs it
  for you: `bash smk37-backup.sh --info`. It only reads.

**Source:** BK. *Tested (V016).*

### How do I update the official firmware?
Use M-VAVE's **M-Upgrade** (Windows or macOS) with a **USB data cable**, and close every program that uses the
keyboard's MIDI port (DAW, browser tabs with Web MIDI) first. The firmware files (`.fwsc`) are on M-VAVE's site;
smk-37-pro-docs keeps the history.
**Source:** DOCS (Firmware Upgrade); BK (cable and open ports). *Manual / Tested.* The updater's screens are **not
documented** here.

### How do I factory reset?
Hold **Globe**, press **Right** to reach the next page, and use **Rest Factory** (K8).
**Source:** UM -07-. *Manual.*

### The pitch or mod wheel stopped working after a factory reset.
This was reported by several users. V012 added a calibration mode for wheels that misbehave, and V016 set the
pitch centre to 64. Update to V016 first. **How to enter the calibration mode is not in the manual**: if you know
it, please [open an issue](https://github.com/anilalperoner/smk37-faq/issues/new/choose).
**Source:** DOCS (Known bugs); FW (Firmware 12, 16). *Report / Manual.*

### What is SMK37 OPEN?
M-VAVE's own open firmware for the Pro and the Elite, with a workbench that runs in the browser or offline. The
workbench lets you play, edit projects and update the device. The source and SDK are published.
**Source:** OPEN; AW (From M-VAVE). *Manual.*

---

## 11. Custom firmware

### What custom firmware is there?
Synths, grooveboxes, drum machines, ambient generators, organs, a piano, a tracker and more, about forty of them.
See [awesome-smk37](https://github.com/anilalperoner/awesome-smk37) and [The Firmware Hub](https://thefirmwarehub.com/smk37/).
**Source:** AW. *Report (catalogue).*

### Can it harm the keyboard?
Every install rewrites the app area of the flash. The flash also holds data that exists **only on your unit**:
Bluetooth pairing, the factory calibration of the keys, pads and faders, and a unit key. A correct firmware never
writes those ranges, and the official package restores the rest. **Make a full backup first.**
**Source:** BK (Why). *Tested.*

### How do I back up the keyboard?
On Linux, one command with [smk37-first-backup](https://github.com/anilalperoner/smk37-first-backup). It reads the
whole 1 MiB twice and writes nothing. Keep the backup in two places, never share it, never write it to another
keyboard.
**Source:** BK. *Tested (V016).*

### How do I install a custom firmware?
With the project's own installer (most are a browser page, others are `fm1_install.py`). Most firmwares expect the
keyboard to be on **V016** first. Use the package for your model: an FM-1 package is refused on every path.
**Source:** HUB; AW (Installing and switching); PG (Installing). *Manual / Tested.*

### How do I go back to stock?
Install M-VAVE's V016 package (`SMK-37 Pro_016.fwsc`) with the custom firmware's installer or with M-VAVE's
updater. No backup is needed for that.
**Source:** BK (Using the backup later). *Tested.*

### How do I move between two custom firmwares?
Go through V016 in between, or use [smk37-switch](https://github.com/anilalperoner/smk37-switch), which checks the
SHA-256 of each package and passes through V016 for you.
**Source:** AW (Installing and switching). *Tested.*

### Can I build my own firmware?
Yes: start with [smk37-porting-guide](https://github.com/anilalperoner/smk37-porting-guide) and the starter
[hello-smk37](https://github.com/anilalperoner/hello-smk37), or with M-VAVE's SMK37 OPEN SDK.
**Source:** AW (Building your own). *Tested.*

Problems during or after an install: [TROUBLESHOOTING.md, custom firmware](TROUBLESHOOTING.md#custom-firmware).
