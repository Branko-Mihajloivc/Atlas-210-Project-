# Atlas 210X — build notes and measurements

Test gear: FTdx10 as frequency reference, tinySA + step attenuator as signal source.

## Current state (2026-12-07)
The sections below this one are the earlier summaries, kept as written; the dated log further down
is the detailed history.

Done and tested:
- VFO Nano: Si5351 LO / BFO, CW, MODE OPP, S-meter (dBm in CAL), menu with exit without saving,
  CAT (TS-480 subset, 19200 baud with MSHV), CLK2 marker (fixed points, MENU shortcut in CAL).
- VariBeam Nano: SSD1306 OLED, presets SSB / NARROW / CW, CAT PTT (300 ms filter, 3 min timeout).
- J4 data interface: TTL serial, audio transformers, PTT relay (no PTT switch fitted).
- PTT / data audio board (`docs/ptt_board`, at the old PC-600 position, replaces the failed relay): Finder relay,
  CAT PTT keys and releases, mic SSB OK. BC547 sits on the track side (first fitted back to front, which kept
  the relay pulled in).
- ATT / PRE board: ATT -17.5 dB, PRE +7.5 dB (78L08 + BD140, powered only in PRE).
- CAL attenuator box at the ATT / PRE input (leak ~S9, marker -43 dBm at the peak on 20 m).
- AGC fast / slow (BC547 switches C311 on PC-300D), AGC FAST tested on air.
- Mic gain: fine on air, no preamp needed.
- CW works (carrier offset not measured off-air; not needed for now).
- PA maintenance and bias (idle ~1.09 A on TX).
- 10 m output (~40 W) is low, but this is how the radio left the factory; accepted, no fix planned.
- The intermittent RX "wind" noise and the VariBeam getting out of step have not come back; no longer watched.

Open:
- Semi-break-in CW - on hold. Own idea: VariBeam Nano reads the key, keys TX + switches +CW, hang time,
  optional sidetone. Atlas's own solution was the VX-5 / VX-5M add-on via the AUX socket (manual 2-21).
- ATU-100 - when bought (its SWR / power display probably replaces a separate SWR display).

Later, no date:
- AUTO CAL test (D5 plain wire from the CAL box header, D6 1PPS cable with 1 k, GPSDO).
- Diagrams to bring up to date once everything is done: system wiring, controls wiring,
  ATT/PRE preamp schematic, assembly and PCB (78L08, BD140, R6 = 2 x 100 ohm, input diodes).

## VFO Nano (Si5351)
- Sketch `firmware/atlas_vfo_fixed`, board "ATmega328P (Old Bootloader)".
- I²C timeout (freeze fix), encoder ISR only counts steps, band switch hysteresis, EEPROM restore,
  no blank screen at start, RIT removed on TX, setup menu with exit.
- A `!` on the LCD (line 1, col 14) shows that at least one I²C timeout happened since power on.
- Frequency calibration: Si5351 crystal ~101 ppm high → CORR = +101000 ppb.
  Dial 14.099.0 gives a ~1 kHz tone from a carrier on 14.100.000.
- BFO = 5.520000 MHz. Opposite sideband suppressed, 300 Hz – 2.7 kHz flat.
- CLK1 (BFO) drive 8 mA tested: no change → left at 2 mA.
- CH340 Nano clones: driver 3.5.2019.1 works; a newer driver failed with "cannot set com-state".
- When the radio is switched off the Nano back-powers the LCD/Si5351 from USB — unplug USB first.

## S-meter
- Differential reading: A1 = PC-100 pin 15, A0 = PC-100 pin 16, 1 k across pins 15/16 in place of
  the removed meter, 10 k series + 100 nF at the radio end on both lines.
- Calibrated from S6 (~−90 dBm) to S9+40 with the tinySA; table in the sketch.
- LCD: 9 fields = S1…S9, two lines per field (3 dB each), then `+10`…`+40` as text.
  The S-meter line is only rewritten when it changes (less digital noise).
- **Never connect the Nano to the meter / RL101 side** — it carries +13 V on TX.

## Receiver
- Sensitivity: signal heard at −115 dBm.
- Antenna jack → GND 1–2 Ω on all bands (band switch, LPF and antenna relay OK).
- DC switching relay RL101 (PC-100) was dirty → cleaned. Big gain improvement.
- Old dipped tantalums replaced on PC-200 and PC-300D (C311 AGC hold → 22 µF electrolytic).
- PC-200-D (built as the C design: R220 100 Ω + D207 1N4148, no R203 pot). R222 (S-meter zero)
  → 1 k multi-turn.
- PC-300D: R309 (AGC threshold) → 5 k multi-turn. Factory procedure: no signal → R222 for zero,
  −73 dBm → R309 for S9, repeat (they interact).
- AGC is audio derived (PC-300D). PC-200 pin 19: 4.53 V no signal, 5.25 V at −73 dBm
  (factory 4.53 → 5.16 V).
- PC-300D part numbers and values differ from the PC-300C schematic — identify parts by value and
  position. The Atlas AGC bulletin mod was not applied for that reason.
- AGC release is slow (S-meter falls back over several seconds) — this is the PC-300D hold time,
  not the Nano. Since 2026-10-29 the AGC rocker has a FAST position (see the log).
- The VariBeam DSP adds ~25 dB of audio; it is wired after the AGC pickoff: PC-300 pin 22 → VariBeam → AF gain → pin 12.
- AF/RF gain and MIC/ALC are now two concentric dual pots (compensation fitted, wiring sheet section 7).
- 20 m weaker: the chassis-mounted 20 m image filter had a loose paper coil form turning with the
  slug → glue the form, tune for minimum image. 4–6 dB less on 20 m is normal for the Atlas.
- PC-100: loose R101 trimmer (carrier balance, 100 Ω) with hand effect → replace, check TX carrier
  null, peak L103 (5520 kHz).
- "+10 V" in the Atlas voltage charts is the +8.5 V line (78L06 + 1N5221). 8.3 V is OK.
- The display cable radiates (a hand over the cable stops the noise) → series resistors in the LCD
  lines, see the wiring sheet.

## VariBeam DSP control Nano
- Sketch `firmware/VB_LocalDisplay_fixed`, board "ATmega328P (Old Bootloader)".
- Fixes: 2 ms per emulated encoder state (the VariBeam missed steps), counted detents, OLED reset
  pin clashed with the encoder switch, SH1106 column offset 0.
- Splash screen + resync at power on, CF/BW/mode in EEPROM, passband edges + trapezoid graph.
- Button: 1× CF/BW, 2× preset (SSB 1500/2400, SSB NARROW 1400/1800, CW 700/500; DIGI removed
  2026-10-26), 3× screen when idle (OFF / DIM / ALWAYS ON), hold 2 s = resync.
- After uploading, power cycle the radio so the VariBeam and the Nano start in sync.
- Display: 0.96" SSD1306 (Adafruit SSD1306 library). CAT PTT on D8 → D9 (2026-10-28).

## Front plate (3D print)
- `3d/Atlas 210 - final.stl`, 239 × 88 × 9 mm (`Atlas 210 - original.stl` for comparison).
- MBL600 encoder (flange Ø61, body Ø43, cutout Ø44, 3 × M3 studs on PCD 50.8 at 120°):
  recess Ø61.8 × 1, through hole Ø44.4, 3 × Ø3.8 at (0, +25.4), (−22, −12.7), (+22, −12.7).
- 2 × 0.96" SSD1306 (PCB 27.3 × 27.8, glass 26.8 × 19.3): window 23 × 12, pocket 27.8 × 28.4,
  frame with 2 mm walls.
- 16×2 LCD (RG1602A): pocket as designed (PCB flush with the top edge), window 65 × 15.

## Planned (as of 2026-10-18; current state at the top)
- TX test into a dummy load: A0/A1 voltages and I²C timeouts on TX, carrier suppression.
- Re-check birdies with the corrected frequency calibration.
- Low-pass filters on Si5351 CLK0 and CLK1 against spurs.
- Button ladder on A6 (ATT / MODE / AGC / spare), RX attenuator, AGC fast/slow — see the wiring sheet.
- USB extension to the back panel so both Nanos can be updated without opening the radio.

## Work 2026-10-18/19
- New 3D-printed front plate fitted.
- LCD rewired with twisted groups (see the wiring sheet, section 1): E and RS each twisted with a ground,
  +5 V / GND / V0 / backlight as one twisted group, data lines in pairs; 3 grounds on one GND pad.
  470 ohm series resistors at the Nano end. Fault found and fixed: V0 and backlight wire on the same pad.
- Copper tape (insulated both sides, grounded at one end) planned where the bundle passes the Si5351 LPF.
- Front panel pots as fitted: RF gain 5 k, AF gain 10 k, MIC gain 20 k, ALC 100 k (originals 10 k).
  Compensation (wiring sheet section 7): R5 2.2 k + R7 220 ohm; 20 k across MIC pot; 11 k across ALC pot.
- R13 (10 k, mic gain top) reconnected to the +CW line (C6 / R14 junction, WHT/BLK to ACC): 0 V in REC and
  SSB TX, +13 V in CW.
- CW gives only a blip on key-down: the original carrier oscillator board shifted the carrier into the crystal
  filter passband on +CW. With the Si5351 BFO fixed at 5.520 MHz the carrier is blocked by the filter.
  Fix planned in the sketch: CW sense on A7 (22 k / 10 k divider from +CW), BFO moved into the passband in CW
  (~5.5215 MHz, to tune), LO shifted by the same amount.
- Low SSB modulation reported (only OK at max mic gain): first fit the 11 k across the ALC pot, then check
  the mic type (needs a high-impedance mic) and the mic amp voltages on TX.

## Next (Nano session, 2026-10-19)
1. (done 2026-10-23) CW: A7 sense + BFO/LO shift in the sketch, then CW test into a dummy load.
2. LCD layout: glyph test, then the new layout (see docs/lcd_mockup.html).
3. Noise test after the LCD rewiring (antenna off, tune, hand-over-cable test).
4. Fit the pot compensation resistors, re-check modulation on air.
5. (done 2026-10) VariBeam sketch switched to SSD1306, new OLED working.
6. RX preamp idea: compare band noise antenna vs dummy load first.

## Ideas list (agreed 2026-10-20; done since: tuning acceleration, CAT + PTT, CLK2 calibrator /
## AUTO CAL, TX timeout on the VariBeam, data-mode interface on J4, AGC fast / slow, PA check)
Software (VFO Nano):
- VFO A/B + split (control scheme to decide).
- Tuning acceleration (10 Hz base step, bigger steps when turning fast).
- CAT control over USB (Kenwood-style protocol) - top wish. PTT over CAT needs a Nano-driven key line transistor.
- Si5351 CLK2 as test signal / calibrator; GPSDO for calibration (e.g. 1PPS-gated count of CLK2 for auto CORR).
- TX timeout: only if the Nano ever controls TX (CAT PTT / break-in).
Hardware:
- TX power / SWR display (PC-1100 bridge forward/reflected via dividers).
- Heat sink temperature + fan control.
- Supply voltage display - possibly on the VariBeam Nano / OLED (free analog pins there).
- Reverse polarity protection + fuse on the 12 V input.
Bigger projects:
- Semi-break-in CW with sidetone.
- Data-mode interface (line in/out + PTT via ACC) together with CAT.
Hardware mods (radio):
- Mic preamp for low-impedance dynamic mics (likely cure for the low modulation).
- AGC attack/release mod (Atlas bulletin, Engineering Supplement) - faster AGC recovery.
- Bass-response caps on PC-300 (Engineering Supplement) - fuller RX audio.
- IF tap (buffered 5.52 MHz) for an SDR panadapter.
- Socket the CA3086 on PC-200 (usual S-meter / mic amp failure part).
- Replace the loose R101 carrier balance trimmer (PC-100), re-null the carrier.
- PA check: bias, heat sink compound.
- Fan on the heat sink (needed for FT8 / high duty cycle).
Suggested order after the current list: CAT + PTT (+ TX timeout), power/SWR display, mic preamp, AGC mod.
J4 (EXT OSC, 9-pin noval, rear) reuse - planned:
- Clear all internal wires; where a lug joins 2+ wires, splice them (keep +CW to R13 / C6-R14, +13 V, CW GND paths).
  Afterwards check REC / SSB TX / CW and that all 9 pins are open.
- Proposed pins: 1 GND, 2 Nano TX (D1), 3 Nano RX (D0), 4 RST via 100 nF from DTR (rear programming),
  5 PTT (key line via transistor/opto), 6 audio out, 7 audio in (attenuated), 8 audio GND, 9 spare.
  Audio via 600:600 isolation transformers, shielded audio wires inside.

## Birdies 20 m, antenna disconnected (2026-10-20)
14.051 tone S7 · 14.067 garble + chirps/ticks S5-6 · 14.082 tone S2 · 14.125 weak tone · 14.134 hum S0 ·
14.139 hum/data S0 · 14.151 low tone S0 · 14.166 fast "cricket" S0 · 14.173 · 14.182 tone S0 · 14.188 hash S0 ·
14.194 tone S9 · 14.198 gurgling/data S8 · 14.206 tone S2 · 14.233 tone S2 · 14.241 tone S0 ·
14.256-14.261 tone -> garble -> hash -> FSK-like splatter. Most are inaudible with the antenna connected.
Many are ~15.6 kHz apart (14.051/.067/.082, 14.151/.166/.182/.198, 14.241/.256) -> a comb from one digital
clock (15.625 kHz = 16 MHz/1024 or 12 MHz/768). To find by elimination (see test plan).
Test plan (50 ohm dummy load on the antenna jack, listen to the S9 one at 14.194 and the 14.198 "data"):
1. Unplug the USB/TTL cable from the radio (PC USB noise / ground loop).
2. VariBeam Nano + OLED: disconnect its supply (screen OFF mode is not enough).
3. VFO Nano: build with DEBUG_SERIAL 0 (the 19200 status line toggles all the time).
4. Tune +/-1 kHz across a birdie: a real carrier moves normally; a Si5351 mixing product moves faster, slower or the wrong way.
5. Power supply: try a linear supply or a battery if a switch-mode supply is used.
BFO test result (2026-10-20): 14.194 tone changes pitch with the BFO (BFO +200 Hz -> gone, -200 Hz -> higher)
-> NOT a real outside signal, it is generated inside the radio (a real signal keeps its pitch, the LO follows the BFO).
Sniffer finds nothing radiated -> most likely Si5351 spurs: CLK0 (LO) and CLK1 (BFO) both run from PLLA at a fixed
800 MHz with fractional output dividers (sketch: set_pll(SI5351_PLL_FIXED, SI5351_PLLA)). Fix to try in the sketch:
BFO on its own PLL (PLLB) with an integer divider, LO with an even integer output divider and the PLL tuned instead.
NEXT VFO NANO UPLOAD (agreed 2026-10-20): 1) Si5351 spur fix (BFO on PLLB integer, LO even integer divider), 1b) encoder direction-change fix,
2) CW fix (CW sense + ~800 Hz BFO shift), then re-check the 20 m birdie list.
Calibrator idea: Si5351 CLK2 via thin coax to where the PC-820 100 kHz cal board output fed the receiver,
heavily attenuated; CLK2 enabled only in S3 CAL position (sense the CAL line) or from the menu - off otherwise.
LCD rewiring check (2026-10-20): super probe hears the LCD data lines only when almost touching the wire
(no "before" measurement, but the earlier hand-over-cable noise was clearly audible in the receiver).
Hand test after rewiring: no change in noise with the hand over the LCD cable; PC-100 cans, transformers and pot
barely react; the previously very touch-sensitive coil now reacts minimally. Only touching an exposed PC-100
transformer leg gives a clear change (expected: direct contact with an RF node).
Calibrator (CLK2): KEEP on the plan for now - may be used as a built-in signal generator. Decide later.
GPSDO: only needed occasionally for calibration, not permanently installed. Options: GPSDO set to an
in-band frequency (e.g. 14.100.000) into the antenna jack (attenuated) and set CORR in the menu by ear / tone;
or later a 1PPS input (e.g. J4 spare pin 9) for automatic CORR.
J4 wiring (in progress 2026-10-20): VFO Nano only - TX/RX each twisted with GND, RST via 100 nF (cap at the Nano end)
to J4 pin 4, PTT pair, audio in shielded cable separate. VariBeam Nano keeps its header pins for the TTL cable.
VFO encoder (MBL600): loses one click on every direction change. Cause: Rotary library counts full cycles and
emits at a fixed A/B state that does not match the MBL600 detent rest position. Fix (next VFO upload): own
quadrature decoder - count all edges, one step per detent, re-align the count when the knob rests in a detent.
Pot compensation (wiring sheet section 7) DONE 2026-10-20: RF gain R5/R7, 20 k across MIC gain, 11 k across ALC.
To check on air: modulation level at normal mic gain (was only OK at max), RF gain range.
CLK2 as RX check source: use S5-S7 (about -97 / -91 / -85 dBm) - well above internal leakage, repeatable for
health checks, S-meter check and band comparison. Leakage test: CLK2 on, injection wire disconnected -> S-meter
should show nothing / well below S1. Real MDS / sensitivity: external tinySA + step attenuator.
J4 check: pin 1 (+CW in the original drawing) was never wired in this radio (clean contact, no solder).
J4 found: 1 unused, 2-3 jumper (old VFO coax path, remove), 4 GND, 5 orange +8.5 V, 6 cut white/orange stub,
7 yellow T line, 8 red +13 V via fuse, 9 to check. Old wires to be removed (check other ends / splice).
J4 new plan: 1 RST (grey, 10 nF / 103 in series at the Nano end), 2 Nano TX D1 (green), 3 Nano RX D0 (white), 4 GND (black),
5 / 7 audio (direction to decide), 6 audio GND PC side - floating, open to chassis, 8 PTT (proposed), 9 spare.
External adapter: adapter RX -> pin 2, adapter TX -> pin 3, GND -> pin 4, DTR -> pin 1, adapter +5 V not used.
J4 final: 5 audio in (PC->TX), 6 audio GND PC side floating, 7 audio out (RX->PC), 8 PTT.
J4 pin 8 PTT: white wire (Atlas KEY line colour) to the KEY line (mic PTT / PC-100 pin 20), NOT the T line (+13 V TX supply output).
ATT/PRE relays: Finder 30.22.7.012 (DPDT, 12 V, 720 ohm / 16 mA, AgNi + 5 um Au contacts) - suitable, 2 needed.
Next VFO upload PREPARED 2026-10-21 (commit 1069026, compiled, not uploaded): spur fix, MBL600 decoder, CW carrier shift. CW_SENSE_FITTED = 0 until the A7 network is wired. Previous sketch kept in git history.
A2 TX sense seems unconnected (to check). Plan: KEY line -> 1N4148 (band to key line) -> A2, INPUT_PULLUP, LOW = TX.
FT8 plan (2026-10-21, user runs MSHV):
- RX audio to the PC (J4 pin 7) taken BEFORE the VariBeam (PC-300 pin 22) -> full RX bandwidth, independent of DSP / volume.
- PTT step A (now): PC grounds J4 pin 8 (KEY line) - USB-TTL adapter RTS via a small NPN/opto in the plug, or a
  sound-card interface with PTT out. Use RTS for PTT, never DTR (DTR resets the Nano via the RST cap).
- PTT step B (later, with CAT): CAT "TX" command -> VFO Nano D13 -> 2N7000 pulls the KEY line low. A and B can coexist.
- Mic-disconnect relay on the same PTT so room noise is not transmitted with data.
D13 wire run now (2026-10-21) from the VFO Nano to the KEY line / J4 pin 8 area, labelled "D13 CAT PTT", unconnected until the 2N7000 is fitted.
CLK2 thin coax to be run now (VFO box open), receiver end open until the PC-820 injection point is located.
+5 V wire out: dropped (no room).
KEY line current measured 2.1 mA -> CAT PTT with any small NPN (BC547): D13 -> 4.7 k -> base, 47 k B-E, collector to KEY line, emitter GND.
Wired 2026-10-22: A6 green (10 k pull-up at Nano), A7 blue -> network (orange CAL, white/black +CW), A2 white (diode at Nano end), D4 orange, D5 grey, D6 red, D13 white/red, CLK2 coax. Buttons GND twisted with the green A6 wire; no +5 V wire.
Front controls decided 2026-10-23: STEP button (0 ohm), MENU button (4.7 k), MODE latching rocker NORM/OPP (22 k) all on A6 + GND; ATT/NORM/PRE and AGC rockers; 3 ATU buttons.
WIRING STATE 2026-10-23: VFO Nano side done (J4 4-wire set, A6+GND twisted, A7 blue, A2 white with diode at Nano, D4 orange, D5 grey, D6 red, D13 white/red, CLK2 coax). J4 now connected to the USB adapter (CAT / rear programming). Still to do at the far ends: buttons + MODE rocker, ATT/PRE relays + sense, AGC, A7 network, KEY line point (A2, D13 NPN, J4 pin 8 PTT), J4 audio, CLK2 injection. Next: first upload through J4.
J4 RST cap: 10 nF did NOT reset the Nano (its own 100 nF RST-to-CH340 cap forms a divider, only ~0.5 V dip). Changed to 1 uF (105). Serial via J4 confirmed working (status lines read on the PC, white = pin 2).
UPLOADED 2026-10-23 via J4 with the power-switch method (radio off 10 s, on while arduino-cli retries): spur fix + MBL600 decoder + CW shift (CW_SENSE_FITTED 0). Serial confirms loDiv=98 on 20 m. To test: RX normal on all bands, dial accuracy, encoder reversal, 20 m birdie re-check.
Uploaded 2026-10-23 (e951f81): divider choice away from PLL spur points + fewer I2C writes. Serial: 14.0955 loDiv=82 score=313, bfoDiv=118. Earlier run (d=98): encoder reversal fixed, but tuning noise new and birdies 14.194/14.1945 S9, 14.106 S8 (new), 14.051 S8, 14.196 garble S7; 14.198 gone. Re-test pending.
Uploaded 12ce740: serial quiet unless asked ("?" = one status line, "D" = stream on/off). Verified: 0 bytes unasked, "?" answers. Ticking on 21/28 MHz was the 2/s status line running out through J4 + USB cable. Later: 470 ohm-1 k series in J4 TX/RX at the Nano end; CAT polling slow or auto-information mode.
Remaining 20 m birdies (14.051, 14.106, 14.1955; antenna off, barely audible with antenna): PARKED. Not Si5351 PLL fractional, not VariBeam (Nano + DSP off). Suspects: VFO Nano 16 MHz, its CH340 12 MHz, Si5351 25 MHz xtal, LCD oscillator. Find with tinySA + loop probe (after repair). Possible fixes: lift CH340 supply pin (J4 programming makes it unnecessary), tin shield over Si5351 / Nano, RC/ferrite on wires, 27 MHz crystal or 27 MHz Si5351 module (sketch: init with 27000000).
Birdie hunt 2026-10-23 (tinySA basic + 1 cm loop): spectrum 0-30 MHz near the VFO shows only BFO 5.52 MHz + harmonics (11, 16.5, 22, 27.6) and LO + harmonics; no 12 / 16 / 25 MHz combs. LO x BFO products only at order 17-19 near 14.194 (too weak). 20 m image (3.154 MHz) injected into the antenna jack: not heard -> front-end image rejection OK. 2.9-3.3 MHz loop scan: nothing above -101 dBm. Remaining birdies (antenna off only, barely audible with antenna): hunt stopped.
Buttons fitted 2026-10-23: STEP (direct) and MENU (2.2 k) on A6, no cap; MODE rocker not wired yet. Sketch cc092bd supports A6 (STEP as before, MENU hold 1 s = setup menu, MODE OPP = +3.3 kHz carrier, CW always NORM) - to upload.
Uploaded cc092bd 2026-10-23: STEP (click / double click RIT) and MENU (hold 1 s -> setup menu, save with STEP hold) tested OK. A2 TX sense not connected yet (RIT stays on during TX until then).
A2 TX sense connected 2026-10-23 and tested: tx=0 in RX, tx=1 keyed. On TX: A0/A1 ~1.75 V (safe), sig 1.
CW WORKS 2026-10-23: A7 network wired (REC 0, CAL 470, CW 828), CW_SENSE_FITTED 1 uploaded, R13 (10 k) jumpered from mic gain pot top to +CW -> about 50 W carrier into the dummy load, set with mic gain. Still to check: carrier frequency = dial + 800 Hz on 20/15/10 m (dial - 800 Hz on 80/40), e.g. with the FTdx10 listening off-air (never a test instrument on the antenna jack during TX).
Semi-break-in NEEDED (S3 order REC-TRANS-CW makes manual switching clumsy). Idea: VariBeam Nano (free pins) reads the key, grounds the KEY line (TX) + switches +13 V onto +CW via transistors, hang time after the last element, optional sidetone. VFO Nano follows automatically via the A7 +CW sense. S3 stays on REC. To design later.
CW receive: REC position, tune the station to ~800 Hz tone, switch to CW to send (carrier lands on their frequency); VariBeam CW preset 700/500 - check whether 700 or 800 Hz centre suits.
Switch types final 2026-10-23: ATT/NORM/PRE = SPDT ON-OFF-ON (first, most used; sense via coil diodes to D5/D6), AGC = DPDT (2nd pole GND -> D4, no divider), MODE = DPDT (one pole, A6 22 k). 100 nF (104) on A6 at the buttons. build_pdfs.py fixed: own Edge instance + wait (dark PDFs were sometimes stale).
Data audio plan 2026-10-23: OUT from PC-300 pin 22 (after AGC, before AF gain / VariBeam) via 1 uF + 10 k + 600:600 transformer to J4 7/6; IN from J4 5/6 via transformer + 47 k / 470 ohm into PC-200 pin 17 (mic input, MIC gain controls it). J4 pin 8 now drives a DPDT relay (+12 V coil, flyback): contact 1 keys the KEY line, contact 2 (NC) opens the mic hot wire -> mic muted on PC PTT. Wiring sheet section 10.
CW output ~50 W on 20 m vs spec >= 80 W (200 W input). Later checks: supply voltage at the radio key-down (13.6 V), current (manual: ~12 A at full carrier), ALC pot setting, mic gain max, wattmeter cross-check, compare bands. Short key-downs (PA heat).
ALC: more ALC = less power is correct (manual 3-17: CCW = no ALC, CW = max, normal ~12 o clock). Mic gain stops raising power at ~1/3 -> test later with ALC fully CCW: rises = ALC limited; stays ~50 W = PA / supply limit (check V and A key-down, ~12 A per manual).
Mic: Shure 404C, element measures ~1 k DC (likely high / medium impedance dynamic). Low level vs the crystal / ceramic mics the Atlas expects -> hard to modulate. After the ALC test: mic preamp (10-20 dB) in front of PC-200 pin 17.
FINAL TODO (when everything is done): update the full chassis drawing in the style of "Atlas 210x-215X Chassis Wiring - YT3CT mods.png" (E: 210 folder, red annotations on the redraw) with ALL final modifications - keep it off GitHub (based on the Atlas schematic).
MENU items wanted (all, step by step; flash ~10 KB free, RAM ~1 KB, EEPROM plenty - add a settings version number): OPP offset, CW offset, default step, tuning acceleration, TX timeout, CAT on/off + baud, debug stream, CLK2 on/off + frequency + drive, S-meter zero offset, Si5351 drive CLK0/CLK1, reset band memories, factory reset (keep CORR). First batch: OPP offset, CW offset, default step, acceleration.
LCD garbage on TX (CW, 50 W) 2026-10-23: caused by the R13 / +CW jumper wire routed in the bundle with the Nano wires. Rerouted alone along the front near the chassis -> display clean. (LCD re-init after TX->RX still a possible later safety net.) RX relay (RL101, PC-100) acting up again -> clean + DeoxIT.
MODE rocker wired 2026-10-23 (ON-OFF-ON, one side = OPP via 22 k), 104 near the Nano: A6 1023 NORM, 704 OPP; sideband flips. AGC rocker 2nd pole wired to D4 (sketch does not read D4 yet - next update: D4/D5/D6 pull-ups + status).
Button side DONE 2026-10-23: STEP, MENU (and RIT, menu save) work in NORM and OPP.
LCD layout uploaded and approved 2026-10-23: row 1 USB/LSB/TX/CW + frequency + ! + AGC F/S; row 2 ATT/PRE + S-meter with plain LCD digits 1 3 5 7 9 (underlined copy once that S-unit is reached, SMETER_DIGIT_STYLE 2), thin bars over 7 rows, +10..+40. TX S-meter reaction seen once (PA current via the meter circuit) then gone - no PA label.
Menu batch 1 uploaded and tested 2026-10-23 (43f29c2): NOR flag, 6 menu items (BFO, CORR, OPP offset, CW offset, start step, acceleration), MENU click = next item. Next menu batch with CAT / calibrator: TX timeout, CAT on/off + baud, debug stream, CLK2 on/off + freq + drive, S-meter zero, Si5351 drive, reset bands, factory reset.
Hardware note: BFW16A amplifiers after the Si5351 on both LO (CLK0) and BFO (CLK1), plus LPF / BPF on both. Order confirmed: Si5351 -> BFW16A amp -> LPF (good). Amp levels set to the same peak-to-peak voltage as the original VFO / carrier oscillator; LPF removes harmonics and makes the square wave near-sine. Can-mixer (MCL / SBL-1) swap considered: not worth it for the birdies (big job, bilateral RX/TX).
Power / SWR display: probably covered by the ATU-100 (own SWR / PWR display) - decide when it arrives. If built: PC-1100 bridge fwd / ref -> VariBeam Nano analog pins via dividers, OLED on TX, calibrate with wattmeter + 50 / 75 / 25 ohm loads (user has an old Nano SWR meter design with that calibration). Otherwise the VariBeam Nano pins go to supply voltage + heat sink temperature / fan.
CAL / GEN plan: S3 CAL -> CLK2 on (menu: TONE = carrier 1 kHz from the dial so a 1000 Hz tone is heard, or 100k = 100 kHz markers), shows CAL. Rear SMA generator idea: CLK2 -> 100 nF -> SMA (+ optional 50 ohm back-termination), ~8 kHz-150 MHz square, 0..+10 dBm (2/4/6/8 mA), accuracy = CORR (GPSDO calibrated); GEN menu: knob sets frequency, level selectable; CLK2 off otherwise. SMA is output only - never to a transmitter / antenna jack.
GPSDO is 10 MHz fixed (user believes). Calibration plan: GEN mode CLK2 = 10.000000 MHz on the rear SMA, FTdx10 tuned ~10 MHz hears GPSDO 10 MHz + CLK2 loosely coupled, adjust CORR to zero beat (< 1 beat/s ~ 0.1 ppm). 1PPS not needed. Generator on/off idea: hold MENU ~5 s in CAL position (to agree later).
ATT/PRE board placement: between PC-800 OUT and PC-100 pin 1 (after the preselector), as built the chain is J1 IN -> K2 PRE relay -> K1 ATT relay -> J2 OUT (preamp first; the first proposal had ATT first). Preamp: BFG135 broadband feedback amp ~10-11 dB (docs/preamp_bfg135.pdf): RF 220, RE1 10 + RE2 22 (bypassed), bias 1.5 k / 390 via 22 uH, collector 100 uH, Ic ~50 mA.
Attenuator decided: ~16 dB pi-pad 68 / 150 / 68 ohm (E12, 15.9 dB, Zin 49.3 ohm); 20 dB alternative 62 / 240 / 62.
ATT/PRE PCB plan (docs/attpre_pcb.pdf): 48 x 60 mm on the crystal filter can, IN top left -> K2 PRE (left) -> K1 ATT (right) -> OUT top right, preamp left / pad right, relays overhang the top edge (coil wires direct), 1206 SMD, RF tracks 1.5 mm, bottom unetched ground plane. EasyEDA version still to confirm.
ATT/PRE assembly drawing (docs/attpre_assembly.pdf): top-view component placement from the EasyEDA layout, parts list and order of work. Relays mount from the bottom; coax soldered to pads (no connectors); 11 GND wire-through holes.

ATT/PRE board built (2026-10-23, home etched): R10/R12 = 100||220 (68.8 ohm), CE/C6/C7 = 1 nF with 10 uF electrolytics (CE2/C8/C9), L1 = 100 uH axial (4.6 ohm), L2 = 22 uH axial, FB1 = wire link through one ferrite bead (single pass). Checks: J3 to GND 1.94 k (R6+R1+R2), bypass J1-J2 0.1 ohm. Powered at 12 V: R6 2.04 V, B 1.96 V, E 1.23 V (Ic ~38 mA), C 9.68 V; stable (screwdriver test), Q1 barely warm. Next: install in the radio (coax PC-800 OUT -> J1, J2 -> PC-100 pin 1, +12 V, coils to rocker, sense D5/D6), then RX test per band.

AUTO CAL plan (2026-10-24, GPSDO has an SMA 1PPS output): no free Nano pins, so share the sense pins with the rocker in NOR + S3 in CAL: CLK2 -> 1 k -> D5 (Timer1 T1 counter input, ATT sense otherwise; CLK2 disable state = HIGH-Z), GPSDO 1PPS (SMA) -> J4 pin 9 -> 1 k -> D6 (pin-change interrupt, PRE sense otherwise). Menu AUTO CAL: CLK2 = 5 MHz, count over 10 PPS seconds (~0.02 ppm), compute and store CORR; ATT/PRE sensing ignored in CAL. Check 1PPS level (3.3/5 V) and pulse width first; GPSDO must be locked. Zero-beat method stays as the fallback.

PTT plan (2026-10-24): CAT PTT through the VFO Nano (one USB cable): D13 -> 10 k -> VariBeam Nano D8; VariBeam keys D9 only after D8 HIGH >= 300 ms (D13 bootloader blinks ignored), releases at once, TX timeout. D9 -> 4.7 k -> BC547 (47 k B-GND) -> 12 V DPDT relay (930 ohm, 13 mA, 1N4148 band to +12 V) via PTT ON/OFF switch: pole 1 KEY line to GND, pole 2 opens the mic line. RTS/Digitus and LCD pin swap rejected (no RTS on the adapter; display wiring must not change). J4 pin 8 now spare.
PTT relay board wires (2026-10-24): yellow = VariBeam D9, red = +12 V (via PTT ON/OFF), grey = GND, white = PTT to the KEY line.
PTT relay pole 2 = audio selector: COM -> PC-200 pin 17, NC = mic, NO = PC audio (T2 47 k / 470). RX / mic PTT: mic only; CAT TX: PC audio only.
VariBeam PTT firmware written 2026-10-24 (not yet uploaded): D8 request (300 ms filter) -> D9 PTT, 3 min TX timeout with TX TIMEOUT on the OLED. Compiled: 21.3 KB flash (69%), 623 B globals + 1 KB OLED buffer (malloc) -> ~400 B RAM free. Recommended: 47 k D8 to GND.

ATT/PRE wired in 2026-10-25 (RG-316: PC-800C OUT -> J1, J2 -> PC-100B pin 1, shield to pin 2 / PC-900C grounded edge). Quick test on noise/signals: ATT about -2 S units, PRE about +1 S unit. Detailed per-band test with the CLK2 marker later. CLK2 injection point found: PC-800C IN (S4D, RX side of the antenna relay, where the PC-820 output went) - CLK2 via 47 k, shield to ground there; PC-820 removed, its CAL supply wire insulated (tap kept for A7). Next: CLK2 coax, PA cleaning/maintenance, then reassembly and full tests.

PA (PC-500D) maintenance 2026-10-25: cleaned, new paste (MasterGel Pro V2; CD2545 flanges direct, Q506 2N5490 on mica). R518/R520 (4.7 ohm to GND, bias load) had been lifted by a previous owner - refitted. D501 (bias temp sensor, was lifted in the air) replaced with 1N4007, body on top of a CD2545 with paste (spring pressure). Idle (full voltage, no current limit, R515 at minimum): RX 0.389 A, TX no drive 1.056 A -> 1.043 A after 2 min (drops as it warms = tracking OK); PA about 0.5 A after driver (~90 mA) and relays. Q506 barely warm. Option for more R515 range: R514 470 -> 560-680 ohm. Next: power test per band into dummy load; check R522 (SWR protect) if power low.

Power test 2026-10-25 (CW, dummy load, MIC + ALC peaked): 80 m ~80 W / 9 A, 40 m ~100 W / 10-11 A, 20 m ~100 W / 11-12 A, 15 m ~75 W / 10 A, 10 m ~40 W / 5 A. Bases equal (0.52 V no drive, 0.21 V at full drive). 80-15 m OK (Eng. Supplement: keep <= ~90 W for IMD). 10 m low (normal 50-70 W, 8-9 A): PC-900C 10 m trimmers peaked, only +2 W. CLK0 band LPFs (build sweeps) pass the 10 m LO with < 1 dB. Next for 10 m: tinySA LO level at the mixer 15 m vs 10 m (RX only, attenuator).
PA final 2026-10-25: R514 tried 680 / 1 k for more R515 range - negligible effect (diode Vf is logarithmic), 1 k risks starving Q506 base at full drive -> back to original 470. R515 at minimum, TX no drive ~1.09 A (RX ~0.39 A), stable. PA closed.
CLK2 wired 2026-10-26: coax centre -> 47 k -> PC-800C IN (S4D), shield to GND. AUTO CAL wiring (D5 1 k tap from coax centre, J4 pin 9 -> 1 k -> D6) planned, on wiring sheet section 9; CLK2 2.5 MHz for counting.

VFO batch 2 uploaded 2026-10-26 (61b3329): CAL marker works, but ~S9+40 (-33 dBm) at 2 mA through 47 k (stray C across the resistor - a bigger R will not help). Planned, same soldering session as the AUTO CAL D5 tap at S4D: coax centre -> 1 k -> node -> 4.7 ohm to GND -> 47 k -> PC-800C IN (~46 dB less, about S7-S8); D5 tap stays on the coax centre (full 3.3 V). Until then the marker is usable for the ATT check only.
Open 2026-10-26: CAL marker level too high to be useful - user will decide later how to change it (no more soldering at S4D for now; options: firmware CAL OFFSET into the filter skirt, or the 1 k / 4.7 ohm divider). AUTO CAL taps on hold; zero-beat calibration (no wiring) is the fallback. Pending: VariBeam PTT firmware upload (then CAT PTT test), 10 m power (LO level check).
CAT tested 2026-10-26: TS-480 frequency control works both ways (read + set).
CAT poll noise (MSHV polls every 1 s, max): audible at 9600 baud, not heard at 19200 baud (shorter serial bursts). CAT BAUD set to 19200 in the menu and MSHV.

ATT/PRE repair 2026-10-27: PRE attenuated ~20 dB (S9+30 -> +10). Q1 BFG135 damaged: B-C resistive leak ~250 ohm (diode test 186/225 mV both ways in circuit, 285/330 mV out), Ic 131 mA (Ve 4.2 V), R6 dropping 6.3 V. Cause not pinned down (worked after install; RX path / PC-100 pin 1 work since - spike via C4 to the collector most likely). Fixed: new BFG135; R6 = 2 x 100 ohm through-hole in parallel (50 ohm, was 0603); 2 x 1N4148 anti-parallel PRE_IN (relay side of C1) to GND. Bias at 13.8 V: R6 2.6 V (52 mA), collector 10.97 V, emitter 1.5 V. Rule: no soldering on the RX path / PC-100 with the radio on.
CAL marker: attenuator 1 k series + 2 x 10 ohm to GND fitted at S4D, but marker only ~10 dB lower (S9+30) and shorting the injection only takes ~10 dB more -> leakage path (VFO side / radiation) dominates. Header at S4D (CAL out + GND) planned for the removable AUTO CAL cables (1 k at the D5 / D6 ends).
CAL leak found 2026-10-27: VFO debug command 'M' (CAT OFF, serial 19200) toggles the CLK2 output pin while CLK2 keeps running: pin OFF = marker gone, so the Si5351 / LO is clean. ATT drops the marker 20 dB and the antenna makes no difference -> it enters ahead of the ATT/PRE board. Cause: the hot end of the CAL coax (bare centre + 1 k at full CLK2 level) radiates into the PC-800C input-tuning coil and the RX input - even pointing the end at the input gives S9+30; moved away and pointed elsewhere it is barely audible. Injection moved to the ATT/PRE board J1 via 4.7 k (S4D now free); the 2 x "10 ohm" were really 100 ohm (mismarked), replaced (node 5 ohm). Current state: coax end desoldered from the board, CAL marker not usable.
Next (decided): small shielded attenuator PCB (~15 x 25 mm): IN (coax centre, 1 k, AUTO CAL tap) / MID (2 x 10 ohm to GND, 4.7 k) / OUT (to J1), ground pour + copper-tape lid over IN / 1 k / MID, only OUT exits; AUTO CAL header (IN + GND) under the lid or capped. If the marker is then too strong: 4.7 k -> 47 k (-20 dB). SMD or through-hole to choose.
Also planned: PRE supply switched with the rocker (rocker switches the coil GND side): BD140 high-side, E +12 V, 10 k B-E, B -> 4.7 k -> PRE coil -, C -> J3 + (preamp only powered in PRE). After the CAL fix, as a separate step.
CAL attenuator box 2026-10-28: small channel box (tinned copper-clad walls, centre strip, grounded rails, lid): coax in -> 1 k -> MID (2 x 10 ohm to GND) -> 4.7 k -> OUT to ATT/PRE J1; AUTO CAL tap = second 1 k from IN to a 2-pin header (tap + GND) on the box. Checks: MID-GND 5 ohm, IN-MID 1 k, MID-OUT 4.7 k. Leak with lid on and OUT open: ~S9+ (was S9+30). Do not jumper the header pins (current loop outside the box radiates: S9+10); cap / remove the header pins later. Marker at J1: S9+20, ATT on ~S9 (-20 dB) - the marker works as an RX chain check.
Q1 BFG135 failed again 2026-10-28 (PRE gain gone, R6 heating, B-C 0.03 V both ways) - not the CAL signal (~0.5 mV at J1, clamped). Likely cause: ~0.5 W continuous on a small pad + only 15 V VCEO on the 13.8 V line (spikes). Fix: new BFG135 (about 15 more in stock) + 78L08 for the preamp only (IN = +12 V feed, OUT = J3 +, 100 nF in, 100 nF + 10 uF out). J3 + to GND 1.5 k. Bias at 8 V: R6 1.12 V (~22 mA), collector 6.8 V; Q1 ~0.13 W. PRE on: marker S9+20 -> S9+30, R6 stable after minutes. BD140 PRE-only supply switch now optional.
PRE supply switch 2026-10-28: BD140 high-side (E = +12 V feed, C = 78L08 IN, 10 k E-B, B -> 4.7 k -> K2 PRE coil - (rocker / Nano sense side), metal back = collector, insulated). Checked: NOR / ATT 78L08 IN 0 V; PRE 13.5 V in, 8.0 V out, R6 ~1.1 V; PRE gain +10 dB on the marker. Q1 is now powered only in PRE.
CAL box final (2026-10-28): box stays as built, no more work in / around it. AUTO CAL header pins stay bare (tested state: leak ~S9+, marker S9+20); never jumper or cap them with metal (loop radiates). During AUTO CAL, CLK2 runs at 2.5 MHz (outside the ham bands), so the plugged-in D5 cable does not matter.
VFO batch 3 uploaded 2026-10-28: CAL marker fixed on the nearest band point (80: 3500/3650/3800, 40: 7000/7100/7200, 20: 14000/14175/14350, 15: 21000/21225/21450, 10: 28500/29000/29500 kHz), OFF at power on and when S3 leaves CAL; S3 in CAL: MENU short press = marker on/off ("MRK"). In CAL the S meter line shows dBm. Menu: CAL MARKER, AUTO CAL (CLK2 2.5 MHz on D5 / T1 counted over 10 PPS s on D6, correct, verify; click = keep, knob = undo; not yet tested - needs the D5 plain wire (box has the 1 k) and D6 PPS cable with 1 k). Hold MENU 2 s in the menu = exit without saving. 27.3 KB flash. First test: 14.175 marker peaks at dial 14.173.760 (tone mid filter), -43 dBm.
STEP button sometimes acts as MENU in the menu also on single presses - likely STEP switch contact resistance (> ~1 k reads as MENU on the A6 ladder); left as is for now.
Marker dBm check 2026-10-28 (14.175 marker, peak): NOR -43 dBm, ATT -60.5 dBm (~-17.5 dB, pi-pad design ~16 dB), PRE -35.5 dBm (~+7.5 dB at 8 V / 22 mA).
VariBeam PTT firmware uploaded 2026-10-28 (DIGI preset gone: SSB / NARROW / CW). CAT PTT from MSHV works into the dummy load, keying ~0.3 s late (300 ms filter) -> MSHV Tx delay ~0.5 s. No PTT ON/OFF switch fitted (not needed: CAT OFF / S3 CAL / 3 min timeout); wiring sheet section 10 updated.
Plan 2026-10-28: 10 m low power / LO level check moved to the very end of the project.
AGC fast/slow built 2026-10-29 (PC-300D: C311 = 22 uF, not 47 as in the PC-300C manual): C311 minus leg lifted -> BC547 C, E to the old C311 minus pad, base 10 k from +13 V (PC-300D pin 2, 13.7 V), base wire to AGC rocker pole 1 (common GND, FAST throw = same side as the D4 throw; pole 2 = D4 sense unchanged). C fast 2.2 uF from C311 + to GND. Checks: B-E 0.65 V, base SLOW 0.7 V / FAST 0 V, LCD F/S follows. FAST: noise back quickly, no pumping so far; last part of the decay slower (BC547 B-C junction clamps C311 back in near idle) - use on air first, change only after discussion. Previous-owner mod left as is: 470 ohm + 5.6 k from TRANS KEY line to CA3086 pin 14.
