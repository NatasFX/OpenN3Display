<!-- SPDX-License-Identifier: GPL-3.0-or-later -->
# Analog Low Latency Mode and LCD timing on Goggles N3

How Low Latency Mode works, why, its limits, and what was measured. One Goggles N3 (`e3t_zv300`, firmware `01.00.0900`),
NTSC cameras, 20 to 24 December 2026, unless a line says otherwise. **Live PAL video was never tested.** The full bench
diary is in the history of this file (pull request 57, commit `8c9f919`).

Labels as in [ENGINEERING_PLAYBOOK §1](ENGINEERING_PLAYBOOK.md): `[LIVE]` seen on the goggles, `[OFFLINE]` tested on a PC, `[MODEL]`
simulated or calculated, `[ASSUMPTION]` not checked. Unless a line says otherwise, `[LIVE]` here means started from the PC over
USB, with one or two antennas and a strong signal, mostly on F1 (5740 MHz), the first sessions on A1 (5865 MHz). It covers what the
line says, not the whole list of PLAYBOOK §5.2.

Read the numbers with these boundaries in mind:

- Only the camera counts include the whole path from light to light. Every other number ends at the submission to
  `VIDEO0`, at a VSYNC or at a buffer change, and stage times do not add up to a glass-to-glass figure.
- Results of different sessions were not paired. Compare two schedules against the signal's own field clock: the last
  samples of a field arrive in USB packets about 1 ms apart, so the arrival time itself moves by ±0.6 ms.

## The three modes

Settings > **Low Latency Mode**, saved as `low_latency=0/1/2` in `analog.conf`. Older builds read 2 as 1.

| | Off (default) | Standard | Ultra |
| --- | --- | --- | --- |
| Decoder | the user's settings | HYBRID, BOB | as Standard |
| Scaling | cubic | bilinear, both directions | as Standard |
| LCD, stable NTSC | stock 60 Hz | 59.94006 Hz, phase follows the submission | 59.94006 Hz, phase follows the end of the field |
| Submission to `VIDEO0` | complete field | complete field | upper 560 rows, the others drawn ahead of the LCD scan |
| NTSC strips, lines | 64/64/64/48 | 64/64/32/32/24/24 | as Standard |
| Quad antennas | Quad | run as Dual | run as Dual |
| Locked in the menu | – | Status, Decoder, Streak filter, Chroma smooth | as Standard |

- The user's own settings are kept and return with Off. The mode changes between two fields, so the decoder keeps its
  lock, colour and levels `[LIVE, R1, -47 dB]`: 16 new locks in a test of 21 changes before, 0 now. One of five changes from Ultra to Off
  still skipped two fields (55 ms), the return of the LCD to 60 Hz.
- **Quad** takes about 3 ms more to decode `[LIVE]`. Only the stream request changes, the radio stays tuned for four chains, so
  neither way needs a retune. Two such changes left out 0.13 to 0.19 s of pictures. A third, at the end of a battery,
  did not lock again in 20 s with the carrier present; the cause is open.
- **Filters** `[LIVE]`, in the closing decode / USB to `VIDEO0`, median, strong signal: Streak filter +532 / +938 µs, Mono comb
  in monochrome +346 / +316 µs, Weak-signal adapt +8 / +8 µs, Chroma smooth within the variation. Chroma smooth
  finishes strip borders after the render, so the mode skips it. Fades were not compared.
- PAL gets the decoder and scaler settings of the mode but keeps four strips of 72 lines and the stock LCD timing `[OFFLINE]`.

Previews: [main menu](screenshots/analog-low-latency-1.png), [Settings, Off](screenshots/analog-low-latency-2.png),
[Standard](screenshots/analog-low-latency-3.png), [Ultra](screenshots/analog-low-latency-4.png).

## Changes that are on in every mode

Times are `[LIVE]`. "Same bytes" is `[OFFLINE]`.

| Change | Effect | Where |
| --- | --- | --- |
| NTSC strips of 64/64/64/48 lines instead of four of 60 | median 3.18 to 2.64 ms from the last samples to `VIDEO0` (bench renderer, BOB). The line grid is refitted after each strip, so about 1 % of the bytes moved by more than two codes | `cvbs.c` `strip_rows` |
| The three scaler threads share the last rows, and a field is drawn as soon as the renderer wakes | decoded field to `VIDEO0`: p50 -0.17 ms, p95 -0.10 ms (Low Latency). Same bytes | `tail_take` |
| The I/Q thread first publishes the sample the decoder waits for | about -0.08 ms at p50 and p95. Same bytes | `iq_cut_at_need` |
| The interpolated FP16 samples are used again in the comb | USB to `VIDEO0`: median -56 µs, p95 -121 µs. Same bytes; 183,296 B more decoder state | `half_px` |
| The status line's blends are kept between pictures | decoded field to `VIDEO0`, normal mode: p50 -0.54 ms, p95 -0.80 ms. Single slow pictures remain (17.9 ms cached, 13.5 ms uncached). About 700 KB | `n3_ui_cache.h` |

`[LIVE]` Strips and shared rows together, Off, one 50 s run, old and new in turn every second: p50 4.07 to 3.76 ms and p95 4.86 to
4.41 ms from the signal's field clock to `VIDEO0`.

## Standard: the LCD in step with the camera

The camera sends 59.94 fields/s and the stock LCD runs at 60 Hz, so a finished field waits between 0 and one whole
refresh, and every 16.5 s a picture is shown twice or left out. With 2145 x 1155 total pixels instead of 2200 x 1125, at the
same 148.5 MHz pixel clock, the LCD runs at exactly 60000/1001 Hz and the wait stays the same.

| LCD `[LIVE]` | `VIDEO0` to the display's buffer change, median / p95 |
| --- | ---: |
| 60 Hz | 7.81 / 15.66 ms |
| 59.940059 Hz, phase chosen | 2.86 / 4.79 ms |

The rate alone is not enough: a first test at 59.939 Hz without a chosen phase had a *longer* median wait (12.15 ms). So
`n3_lcd_phase.h` waits at 60 Hz, where the phase moves by 1 ms a second, and changes the timing when a push will come
3.7 ms before its VSYNC.

A separate process (`n3_lcd_watch`) owns the timing. It only starts from the known stock timing, checks what it wrote,
and gives 60 Hz back when the mode ends, the signal is gone for 45 s, or the renderer ends or is killed. `[LIVE]` for a
normal exit, a `SIGKILL` and forced PAL. Phase limits are 2 to 6 ms (Ultra -0.5 to 7.5 ms). Outside them for 6 s it
recalibrates, at most every 120 s, or about 9 s after a channel change or more than 3 s without a picture.

## Blackouts at a timing change

The driver's own change (`ioctl 0xc4204423`) turns the output off, sleeps and turns it on: about 24 ms without a VSYNC.
`[LIVE]` The longer that gap, the more often the panel goes black for about 70 ms: 3 % of changes under 25.5 ms, 54 % at 28 to 29 ms.

**So the renderer changes the timing without that pause** (`n3_lcd_regs.h`). The controller takes new timing words only
when its output is turned on. The watcher turns it off and on at once through `/dev/mem`, 37 µs after the end of a picture,
when the panel gets no picture anyway. It writes only words that the driver itself writes for these timings, and only if the DSI
host has the version found on the N3. Nothing is stored: a power cycle removes it.

| Films of one N3, 30 fps `[LIVE]` | Changes | Panel black |
| --- | ---: | ---: |
| Driver's change, renderer drawing | 450 | 38 |
| Driver's change, renderer quiet | 450 | 6 |
| Change in the controller (28 of them in the running app) | 696 | 1 |
| Change in the controller and a link reset in the same gap | 32 | **32** |

The controller's change is not shown to be better than the driver's with a quiet renderer: another film (240 fps) had 1 blackout
in 440 of those. Most changes show a glitch of about one film frame. Rates are for comparison: in use, changes are minutes apart.

What can go wrong, and what the watcher does about it at every pass (45 ms):

- `[LIVE]` **About 1 change in 100 leaves the panel's link failing** (DSI `INT_ST1` bit 19, some 220,000 interrupts a second). Left
  alone, that hung the goggles after about three minutes. The link is reset in a *later* gap, up to three times, and else the
  driver starts the display again.
- **Never reset the link in the gap of the change.** It prevents the failure but blackens the panel every time (table).
  VSYNCs stay regular meanwhile, so a steady VSYNC does not prove that the panel is lit.
- `[LIVE]` **The link can be a little off instead:** one error in every frame, often until a reset. In 3 of 14 such periods on
  film, all three at a bench-only timing, the whole picture jumped sideways, in none of the 154 others. The app jumped alike
  in one Ultra period, but without a log of the link. Four passes in a row with an error reset it too.
- **The driver may start the display by itself**, at 60 Hz, all it knows of. The watcher notices and locks again. For the
  same reason `/proc/display/timing` goes on answering 60 Hz.

If the controller cannot be used, the driver makes the change. Then the renderer draws nothing meanwhile (the picture stands
still for 41 ms, median), the driver's two kernel threads go above the decoder, and the decoder's threads go to normal
scheduling and take their priority back by themselves after 60 to 100 ms. `[LIVE]` In 198 changes each, gaps over 24.5 ms fell from 24
to 2. That it blanks less often is `[ASSUMPTION]`: this part was not filmed.

## Ultra

Ultra (called *Beam* in the code and the log) is for a pilot who accepts a tear now and then for an earlier picture. A
surface goes to `VIDEO0` with its upper 560 rows drawn, about 3 ms before the field ends. The LCD needs 8.1 ms to reach row
560, and the renderer draws the others in that time. The rules are in `n3_beam.h`, the sending in `beam_send`.

- **Complete frames instead**, from the next field on: with a menu, message or card on the picture, an unknown VSYNC, too little time
  before the scan, or a frame still waiting in `VIDEO0`. Ultra comes back after four complete fields, the last three of them good.
- **A field that does not end in time** is replaced by the newest complete one, and Ultra stays off for a second. Until then
  the lower rows show the field before: the tearing the menu warns of.
- `[LIVE]` **A surface the display keeps one refresh too long** no longer stops Ultra: the next field goes out early and takes its
  place, so one field is not shown. It happened 5 times in 5.2 minutes, each without a pause. Why the display does it is not known.
- `[LIVE]` **One field with poor sync**, as after a sudden change of light, is accepted if it ends on time. Before, each cost about
  20 fields (0.33 s) one refresh late; with one forced every 300 fields, none in 9 events now. Two in a row still pause Ultra for 12
  fields: with a real torch 1 of 11 light changes did. The decoder now finds the sync at the new level: no poor field in 18 light
  changes, about half as bright as those 11.
- **A strong light** still cost 1 to 3 fields with poor sync in 5 of 5 light changes `[LIVE]`. The level moves so far down that the
  sync tip leaves the 10 MHz filter of the receiver: tuned 2 MHz beside the channel, the pulse is gone and the back porch behind it is
  still flat `[LIVE]`. The decoder now keeps such lines on the line grid, for 8 fields at most, and takes the level from the porch.
  In a recorded signal with such a step added: no poor field up to 2.5 sync heights, up to 11 before `[MODEL]`. With a
  strong torch in Ultra: no poor field and no pause in 6 light changes `[LIVE]`.
- **The brightest light**, an LED right at the lens, moves the whole blanking interval out of the filter: noise in its place, between lines
  that are white and flat `[LIVE]`. The decoder now takes that gap, where the grid expects it, for the sync, and looks for shifted
  levels also after it lost more than 64 lines. In five recordings of 1.6 s: 18 poor fields instead of 96 `[OFFLINE]`. On the goggles, 28 light changes a run,
  before and after in turn: 108 and 105 fields lost before, 4 and 2 now. Ultra sent 20 to 22 % of the fields around a change early before,
  97 to 100 % now `[LIVE]`.
- `[LIVE]` **One field the display thread never drew**, because something held it up for about 30 ms, costs 3 fields one refresh late,
  down from 13. Forced in one field of 300: 3 fields in 8 of 8 cases, no late field. It also happens by itself, now and then.
  What holds the thread up is not known. Two fields in a row still cost about 15 `[MODEL]`.
- `[LIVE]` **The end of a field is timed by the sample clock**, not by the arrival of its last block. The radio sends blocks of up to 1 ms on
  its own 1 ms tick, so the arrivals were 14.6 to 19.0 ms apart (60 859 fields) while the camera's fields vary by 0.03 ms. Now the ends are
  16.4 to 16.9 ms apart. One arrival 2.3 ms out of step paused Ultra for 12 fields before, and a like one no longer did (one case each).
  A field that is really late keeps its arrival time. No change in latency.
- `[LIVE]` **Two fields may end up to 2 ms more or less than one period apart**, since two antennas deliver in 1 ms steps. With
  1.4 ms Ultra fell back 23 times in about a minute, with 2 ms 2 times.
- `[LIVE]` **Phase:** the VSYNC comes about 1 ms after the end of the field, 1.5 ms earlier than in the first version. With 1 ms, in four locks each way
  a field ended 1.78 ms before its VSYNC instead of 2.80 (Standard: 5.15 instead of 5.58, from the last strip's rows).
  16 minutes had no late field and no VSYNC gap. After three fields without enough time, later locks use the first phase.
- **The price:** a complete frame in this phase misses the VSYNC and waits for the next, 17 to 19 ms after the end of the field.
- `[LIVE]` **Recording** does not end Ultra: both formats copy the receiver's complete field, never the surface on the LCD. An MP4 + HUD
  clip of 161 s on an SD card (untethered, opened from the goggles' menu) lost no picture in Standard or Ultra (about 20 s of it in Ultra). AVI with Ultra was not measured. With the
  mode off, recording to the SD card loses pictures, on `dev` too (issue 68).

**Weak signal** `[LIVE]`. Below -62 dB the HUD shows its left corner, and anything drawn stops the early rows. In 18 minutes 95 % of the
fields went early at -60 dB, 80 % at -62, 54 % at -63 and 15 % at -64. So Ultra runs as Standard when the mean of the last
2 s is below -62 dB, or at the first loss of sync below that. It returns after 30 s at the earliest, once the signal has had sync at -61 dB or
better for 3 s. The menu goes on saying Ultra. Each way moves the LCD to the other phase: about 12 s at 60 Hz to
Standard, 2 s back. If the signal is too weak to measure a phase, the lock is counted from the phase just left. That count
is `[MODEL]`, shown on the simulated display only, and a camera that restarts in under 3 s can make it wrong until the phase is measured.

## The end of the field

The last strip can only start when the field has ended, so a shorter one is ready sooner. 24 lines is the least that three
threads still share, and Ultra's 560 rows need exactly 128 lines, so the first two strips stay at 64.

| Strips, Dual, µs `[LIVE]` | Standard: last samples to `VIDEO0` p50 / p95 | Ultra: last samples to lower rows drawn p50 / p95 | Decoding per field |
| --- | ---: | ---: | ---: |
| 64/64/64/48 | 2202 / 2432 | 2890 / 3082 | 7163-7302 |
| **64/64/32/32/24/24** | **1503 / 1707** | **1498 / 1778** | 7380-7484 |
| 8 of 30 (`exp_strips8`) | 1568 / 1826 | 1860 / 2124 | 7542-7688 |

In both modes the rows of the last strip also go to the renderer while the strip is decoded (`cfg.rows_done`, `tail_follow`) `[LIVE]`: 0.37 ms
sooner at the submission in Standard, 0.35 ms in Ultra, with the same bytes. In Standard the LCD phase follows, so this
becomes latency. In Ultra the phase counts from the end of the field, so there it is only reserve.

## Glass to glass

`[LIVE]` Light to screen, counted in 240 fps frames (4.17 ms each) from a torch, NTSC on F1, two antennas, tethered, 24 December 2026:

| Mode | Frames | Mean |
| --- | --- | ---: |
| Standard | 12 14 13 12 14 12 | 53.5 ms |
| Ultra | 10 13 11 11 12 13 12 12 | 49 ms |

The difference, 4.5 ms, has an error of about 5 ms. **Off was not counted in this session**, so these figures give no gain over
Off. **Counts like these are not comparable** unless they cover whole turns of the cycle below.

`[LIVE]` An LED in front of the camera, lit by a microcontroller 40 times in each mode, with the clocks matched over USB (a fixed error of
up to about 1 ms), from the LED to the first lit row being sent to the LCD. The panel's own response is not in it:

| Mode | Mean | Least | Most |
| --- | ---: | ---: | ---: |
| Standard | 49.0 ms | 40.2 | 57.0 |
| Ultra | 44.5 ms | 36.4 | 53.8 |

The spread is a saw-tooth, not chance: the latency grows by 16.7 ms and falls back every 16.7 s, and around that line it varies by 0.4
to 0.6 ms. That is the beat of 60.00 and 59.94 Hz. The row in which the light begins fits a sensor at 60.000 Hz behind a
video output at 59.94 Hz, so this camera adds 0 to 16.7 ms by itself. The goggles cannot remove it. No other camera was measured.

`[LIVE]` **Without a camera** the cycle is gone. A microcontroller made the NTSC signal (59.94 Hz, into the same transmitter) and changed the
picture at the first line of a field, 40 times over about 43 s in each mode. From that line leaving the microcontroller to the first row being sent
to the LCD, clocks as above (reads about 0.5 ms short, not corrected):

| Mode | Mean | Least | Most | Fields lost |
| --- | ---: | ---: | ---: | ---: |
| Standard | 23.1 ms | 22.8 | 23.5 | 0 of 2820 |
| Ultra (1 ms earlier) | 19.7 ms | 19.3 | 20.2 | 0 of 2820 |

About 15 ms of it is the time the field itself takes on air. So with this camera more than half of the LED's 44.5 ms came from the camera.

`[LIVE]` From the end of a field to its VSYNC, one lock of about 40 s for each, two antennas:

| Setting | Median | Fields not shown on time, weak LED |
| --- | ---: | --- |
| Ultra, 1 ms earlier (before) | 1.5 ms | 0 of 1260 |
| **Ultra, 1.5 ms earlier (now)** | 1.0 ms | 0 of 1260 |
| Ultra, 2.5 ms earlier | 0.0 ms | 0 of 1200 |
| Ultra, 3 ms earlier | -0.4 ms | 0 of 1200 |
| Standard | 5.1 ms | 0 of 1200 |
| Standard, 1.2 ms earlier | 3.8 ms | 0 of 1200 |
| Standard, 1.6 ms earlier | 3.4 ms | 5 of 1200 |
| Standard, 2 ms earlier | 3.0 ms | 47 of 1200 |

The camera and the LCD drift apart by 0.4 ms a minute, so a lock has to leave room: Standard already ends where fields begin to miss, and
Ultra at 1.5 ms ends about where 3 ms was measured. No other pair of line and frame lengths near this one comes closer
to the camera's rate `[MODEL]`. Off waits 13 to 16 ms on average; `exp_race` took 1 to 2 ms off that but hid and repeated two to three
times as many fields, `exp_prestage_par` and `exp_disp_latest` were not faster.

## Not tested, or open

- `[OFFLINE]` Live PAL. Its strips, mode changes and I/Q cut points ran on synthetic signals only.
- Opened from the goggles' own menu, only part of the list was seen: [AGENT_KT §7.2](AGENT_KT.md), item 7.
- More than one N3. The register words and the DSI version are from a single unit.
- About once a minute Ultra fell back for 0.2 s because the display queue was busy, before the rule that replaces a late surface.
  Whether the earlier phase makes that more frequent is open.

## For the bench

Files in `/data/local/tmp/odji/`. None is needed in normal use.

| Switch | Effect | Read |
| --- | --- | --- |
| `exp_beam_early` | Ultra's phase earlier by the µs written in it (0 to 3000; 0: the first phase). Without the file 1500 | before a lock |
| `no_beam_replace` | a busy queue ends the early rows, as before | with every report |
| `no_ultra_hold` | Ultra stays Ultra on a weak signal | at start |
| `no_tail_overlap`, or `set-tail-overlap 0` in `analog.cmd` | the last strip goes to the renderer whole | at start / at once |

In the renderer's log, `LCDPHASE` lines report each lock, return to 60 Hz and link reset. While Ultra runs, a `beam:` line every 2 s
counts the fields sent early, the others by reason (`wait`, `phase`, `margin`, `queue`, `late`) and gives the least time left before the scan.
`exp_race` (`n3_vsync.h`) times its own pushes and waits while Low Latency Mode is on.

## Tried and dropped

All `[LIVE]` on the bench.

| Idea | Result |
| --- | --- |
| Wait until 1.5 or 3.5 ms before the predicted VSYNC | more drops and repeats |
| Hardware scaling | `VIDEO0` returned -1001, no V2D node found |
| Following the camera with small porch changes (one line more or less) | every change by the driver leaves a gap, and no QSync backend was found |
| Last strip of 24 lines behind three of 72 | p50 3.18 to 3.85-4.05 ms: the decoder starts it late |
| First 24 of the last 48 lines scaled early | p50 +258 µs, p95 the same |
| One helper thread instead of two in the last strip | slower (row rendering), or no gain (sync and line loading) |
| Fixed 52/24/24 split of the scaler threads | faster than 42/29/29, replaced by the shared rows |
| 128-pixel blocks in the FP16 renderer | no stable gain |
| Adaptive comb in explicit NEON | -42 µs median once, then one of 960 live rows differed |
| Polling for the commit instead of sleeping | 20 µs, for 0.7 ms of FIFO CPU time a field |
| M7 sends a USB slot at once (synchronous callback) | ready to call 473 to 0.3 µs, but it holds the producer for 60 µs each time |
| M7 stream task sends the slots itself | samples 0.24 ms earlier, but 1.4 ms more decoding a field and p95 0.40 ms later |
| Ultra's phase 1.8 ms later (13.8 ms before the change) | a field ends 4.4-4.7 ms before its scan instead of 2.2-3.1 |

## LCD facts for further work

From `/proc/display`, the device tree and static reading of the stock libraries on this firmware. The porch change itself is
`[LIVE]`.

- `VOP0` drives the panel: 148.5 MHz, 1920 x 1080 active; horizontal front/back/sync 190/88/2 and vertical 12/31/2, total
  2200 x 1125. The mode changes only the front porches, to 135 and 42.
- `ioctl 0xc4204423` sets and `0xc4204424` reads a detailed timing: 0x420 bytes, 13 timing words at +0x18. It works
  on a running port and restores the numbers, not the profile name.
- The pixel clock's PLL also is a possible parent of the eMMC and DSU clocks: do not change it.
- The HAL has modes that follow another VOP or an external VSYNC, but no software trigger for an external VSYNC was found, and
  its QSync entry is empty. There is no hardware genlock to the camera: Analog arrives as samples over USB.
