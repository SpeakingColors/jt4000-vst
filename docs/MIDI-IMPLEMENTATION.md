# JT-4000 MICRO: MIDI implementation

## Status of official documentation (checked 2026-11-27)
- The official Behringer Quick Start Guide for the JT-4000M MICRO has a "MIDI Continuous Controllers" table (CC Number, Acts on). Behringer's own file (QSG_BE_0722-ACI_JT-4000M MICRO_WW.pdf, Music Tribe CDN) returned a server error again, so the table was read from a text copy of the guide on manualspro.net (copy dated 2024-06-13) and cross-read against a second copy on manuals.plus (via search text). Treat it as **documented, via a mirror**. The earlier notes saying the guide prints no CC numbers were wrong.
- The guide prints no value ranges, no NRPN and no SysEx format. It says only that the 32 presets can be archived with SysEx.
- Disputed in the guide copies: CC 28. One copy prints "LFO1 Amount" for both CC 28 and CC 70 (an apparent typo), the other prints "LFO2 Amount" for CC 28. The plugin does not send CC 28 until the owner captures it.
- Five CCs in the plugin map are not in the guide (29, 47, 54, 55, 56). They come from the community list (midi.guide) and are marked as such below.
- Every row is untested on hardware. Source tags: "documented (guide copy)", "community (midi.guide, not in the guide)", "owner capture" (none yet).
- Ask Music Tribe support (link on the product page) for the MIDI chart and SysEx spec if a capture is not possible.

Sources:
- Behringer JT-4000 MICRO Quick Start Guide V1.0 (our project folder), controls section.
- midi.guide database page for "Behringer JT-4000M MICRO" (last update 2026-02-04, 31 parameters), licensed CC BY-SA 4.0: https://midi.guide/d/behringer/jt-4000m-micro/ . The CC table below is from that dataset; please keep this credit and license if you copy it.
- Second source for the CC numbers: the free web editor page https://www.behringer-jt4000m-editor.co.uk/ (v1.03, Web MIDI, not Safari) publishes the same table. All 31 CCs match midi.guide except OSC2 Wave (22 there, 25 on midi.guide). It publishes no SysEx, NRPN, wave names or value ranges.
- The "User manual (32 pages)" PDF in the folder is only a 2-page stub (cover), nothing usable.

## CC map (every row untested on hardware)

| Group | Parameter | CC | Note | Source |
| --- | --- | --- | --- | --- |
| Osc | OSC1 Wave | 24 |  | documented (guide copy), untested |
| Osc | OSC1 PWM / Supersaw detune / FM feedback | 113 | meaning depends on OSC1 wave | documented (guide copy), untested |
| Osc | OSC1 Coarse | 115 |  | documented (guide copy), untested |
| Osc | OSC1 Fine | 111 |  | documented (guide copy), untested |
| Osc | OSC2 Wave | 25 | CC 22 (editor page) is not in the guide and is not used | documented (guide copy), untested |
| Osc | OSC2 PWM | 114 |  | documented (guide copy), untested |
| Osc | OSC2 Coarse | 116 |  | documented (guide copy), untested |
| Osc | OSC2 Fine | 112 |  | documented (guide copy), untested |
| Osc | OSC balance | 29 |  | community (midi.guide, not in the guide), untested |
| VCA env | Attack, Decay, Sustain, Release | 81, 82, 83, 84 |  | documented (guide copy), untested |
| Filter | Resonance | 71 |  | documented (guide copy), untested |
| Filter | Cutoff | 74 |  | documented (guide copy), untested |
| Filter | Envelope amount | 47 |  | community (midi.guide, not in the guide), untested |
| VCF env | Attack, Decay, Sustain, Release | 85, 86, 87, 88 |  | documented (guide copy), untested |
| LFO1 | Destination | 56 |  | community (midi.guide, not in the guide), untested |
| LFO1 | Wave | 54 |  | community (midi.guide, not in the guide), untested |
| LFO1 | Amount | 70 |  | documented (guide copy), untested |
| LFO1 | Rate | 72 |  | documented (guide copy), untested |
| LFO2 | Wave | 55 |  | community (midi.guide, not in the guide), untested |
| LFO2 | Rate | 73 |  | documented (guide copy), untested |
| LFO2 | Amount | 28 (not sent) | the guide copies disagree: LFO1 Amount or LFO2 Amount | documented, function disputed; untested |
| Mod | Mod wheel | 1 |  | documented (guide copy), untested |
| Mod | Ring mod amount | 95 |  | documented (guide copy), untested |
| Mod | Ring mod on/off | 96 | 0 to 64 off, 65 to 127 on | documented (guide copy), untested |
| General | Portamento time | 5 |  | documented (guide copy), untested |

Status: no row is "captured" (owner's device); all are untested. The plugin map holds 30 of these (every row above except CC 28). The guide prints no value ranges, so ranges stay "0 to 127 assumed".

## Panel menus (Quick Start Guide), A = first parameter, B = second, per menu button
- OSC-X: OSC1 A wave (Off, triangle, square, PWM, saw, supersaw, FM, noise), B detune (supersaw) or feedback (FM, 0 to 99%); OSC1 PWM; OSC1 coarse / fine; OSC2 A wave (Off, triangle, square, PWM, saw, noise), PWM, coarse / fine; Porta A amount, B mode (portamento or glissando); Ring A amount, B on/off; program name edit.
- FM: operator 1 (OSC1) is the carrier, operator 2 (OSC2) the modulator, feedback 0 to 99%.
- LFO-X: LFO1 A wave (triangle, square, sawtooth), B destination (VCF, OSC, PWM when PWM wave selected, detune when supersaw selected); LFO1 speed, amount; LFO2 wave, speed, amount.
- FILTER: VCF attack, decay, sustain, release (0 to 99), VCF amount, VCF trigger (filter envelope retrigger on or off).
- AMP: VCA attack, decay, sustain, release (0 to 99), VCA amount (envelope modulation amount).
- ARP: motif (Up, Down, Up and Down), BPM 20 to 240, scale (1/8, 1/8T, 1/16, 1/16T, 1/32), swing 50 to 75%, clock source (Internal, USB; with USB a Start/Stop must be sent over USB).
- SETTINGS: octave of internal keyboard, mod (keyboard or arpeggiator), MIDI TX channel (can be OFF) and RX channel, MIDI velocity on/off, PROG BULK SYX SEND (all programs), PROG SING SYX SEND (current program), SYSEX RECEIVE, FACTORY RESET.
- Edited presets show `*` until saved with ENTER. Knob values apply only after the knob passes about 9 o'clock (pickup behaviour), per the guide.

## Open items
0. CC 28: LFO1 Amount or LFO2 Amount? Turn LFO2 amount on the synth and watch the CC out, or send CC 28 with a MIDI tool and watch the display.
1. Verify each CC on the hardware with a MIDI monitor (turn each control, watch the CC out, if the synth transmits). The five rows tagged community are the least certain.
2. The panel has controls with no CC in the list: LFO2 destination, OSC2 PWM wave dependence, VCA amount, VCF trigger, arp settings, portamento mode, OSC/LFO wave value-to-name mapping (which CC value picks which wave). Need captures.
3. SysEx patch dump format (PROG BULK SYX SEND, PROG SING SYX SEND) is not documented in our sources. Plan: put the synth in dump mode and capture the bytes with `amidi` / aseqdump on Linux, then document them here. That also gives a clean-room librarian format without touching any third-party editor.
4. Third-party editors exist: Momo's JT-4000 Editor (paid, closed) and a free browser editor (Web MIDI). Public pages of both were used for the CC list only. We do not decompile Momo's paid editor: its terms are not stated, and capturing the synth's own traffic gets the same data legally.
