# Clean Feed: the Analog picture on your PC

**Clean Feed** sends the picture the goggles receive in Analog to this PC over the USB cable, while you
keep flying in the goggles. It carries the camera's picture only: no menu, no status line and no
recording mark. Use it to show or record a flight in OBS, or to give a spotter a screen.

It is not a capture card and adds no driver: the goggles encode the picture as H.264 and the app brings
it to `tcp://127.0.0.1:5573` on this PC.

<img src="images/app-clean-feed.png" alt="The Clean Feed page while the feed is on, with sample values" width="70%">

## Start and stop

1. Start **Analog** and wait for the picture in the goggles.
2. Open the **Clean Feed** page and click **Start Clean Feed**. The page shows the pictures per second
   that arrive and how many players are connected.
3. Click **Stop Clean Feed** when you are done. Stopping Analog, closing the app or pulling the cable
   also ends it.

<img src="images/app-clean-feed-off.png" alt="The Clean Feed page before the feed is started" width="70%">

## What you get

| | |
|---|---|
| Picture | 640x480 (NTSC) or 640x576 (PAL), as received. A 16:9 camera's picture arrives squeezed into the same 640 columns: show it 16:9. |
| Rate | The camera's own: 59.94 or 50 pictures a second |
| Codec | H.264 High, about 8 Mbit/s, a key picture every 30 pictures |
| Delay | The goggles' encoder takes about 2 ms for a picture of this size. The cable and the player decide the rest. |

The goggles do not scale the picture. Scaling to 1080p there cost so much processor time next to the
live picture that only 24 of 60 pictures a second got through; a PC does it for free.

## OBS

1. **Sources → + → Media Source.** Clear **Local File**.
2. **Input:** `tcp://127.0.0.1:5573`
3. **Input Format:** `h264`
4. **FFmpeg Options:** `fflags=nobuffer flags=low_delay probesize=32 analyzeduration=0 framerate=60000/1001`
   (the same for NTSC and PAL)
5. **Reconnect Delay:** 1 s. Clear **Restart playback when source becomes active**.
6. Right-click the source → **Transform → Edit Transform** and set the size to 1440x1080 (4:3) or
   1920x1080 (16:9 camera).

OBS connects again by itself when Clean Feed starts, stops and starts again, or changes between NTSC and
PAL: 1.4 to 4.4 seconds with a Reconnect Delay of 1 s, about 10 to 13 with OBS's default of 10 s.

A Media Source holds about one picture for each processor thread of the PC, with or without hardware
decoding. Measured with OBS 30.2.2 from the app to OBS's output: 0.10 s with 4 threads, 0.18 s with 8,
0.29 s with 16 (PAL, 16 threads: 0.35 s). No setting of the source was found that changes this. After a
hiccup of the PC or the cable it can stay later than before, up to about 1 s in total: OBS plays at the
camera's own pace and does not catch up. **Restart** in the source's media controls usually brings it back.

For the shortest delay click
**Open a preview** on the page (it needs `ffplay`, which comes with FFmpeg) and add that window to OBS
with **Window Capture**. The same player from a terminal:

```powershell
ffplay -fflags nobuffer -flags low_delay -probesize 32 -analyzeduration 0 -framedrop -sync ext -f h264 -vf "setpts=0,setdar=4/3" tcp://127.0.0.1:5573
```

Several players may connect at once. Each one starts at the next key picture, at most half a second
after it connects.

## Recording on the goggles at the same time

The goggles have one hardware H.264 encoder, and Clean Feed uses it.

- **MP4** recording and Clean Feed do not run together. The app refuses the second one and says why.
  If you press the record button on the goggles while Clean Feed is on, they record **AVI** instead and
  say so on screen.
- **AVI** recording is allowed while Clean Feed is on. This has not been tried on the goggles yet.

## Limitations

While Clean Feed is on:

- **No MP4 recording on the goggles.** One hardware encoder, one user (see above).
- **Fewer pictures may reach the PC than the goggles show.** With Low Latency off, 48 to 57 of 60 pictures
  a second were sent on the bench (N3, 2026-12-22). The goggles' own screen stayed at 60.
- **It costs the goggles a little time.** The picture reached the goggles' screen 0.1 to 0.3 ms later in one
  session and about 2.4 ms later in another. Turn it off when you need the shortest delay.
- **The PC picture is later than the goggles' picture.** How much has not been measured from camera to
  screen, and an OBS Media Source adds 0.1 to 1 s. Do not fly by the PC screen.
- **It is the received picture:** 640 columns, no sound, no menu or HUD. Noise and lost sync show as they are.
- **The app has to stay open.** Closing it stops the feed.
- **A change between NTSC and PAL ends it.** Start it again. A lost signal, a channel change, a channel
  scan and the picture preset do not: the PC shows noise, or the last picture, until the camera is back.
- **It needs a camera picture to start.** The size and rate come from the camera.
- **PAL, camera changes and lost signals were tested on a PC only,** with generated signals (2026-12-22).

## Messages

| Message | What to do |
|---|---|
| *Analog isn't running. Start Analog first.* | Start Analog on the Analog page or in the goggles. |
| *The goggles are recording to MP4, and that uses the same encoder.* | Stop the recording, or set the format to AVI. |
| *The Analog files on the goggles are older than this app.* | Click **Update now** on the Analog page. |
| *The goggles receive no camera picture.* | Check the channel and the transmitter, then start Clean Feed again. |
| *Port 5573 on this PC is in use.* | Close the other program that uses the port (an older player window, for example). |
| *Analog stopped sending pictures.* | The receiver published nothing for 10 seconds. Check Analog in the goggles and start Clean Feed again. |
| *The camera changed between NTSC and PAL.* | Start Clean Feed again. |
| *The connection to the goggles was lost. Check the USB cable.* | Plug the cable in again; the goggles end their side by themselves after 30 seconds without a reader. |

## How it works

- `device/analog-sdr/n3_feed.h` turns the receiver's picture into NV12 at its own size, and
  `n3_avc.h` (the MP4 recorder's worker, in its `--avc-stream` mode, process `n3_feed`) encodes it.
- `device/analog-sdr/n3_stream.h` offers the stream on the goggles' loopback, port 5573. It never waits
  for the PC: a reader that falls more than 512 KB behind loses pictures until the next key picture.
- The app runs `adb forward` and relays the stream (`src/openn3display/cleanfeed.py`) to every player
  that connects to port 5573 on this PC. Nothing listens on the network.
- The worker ends by itself after 30 seconds without a reader or 10 seconds without anything from the
  receiver, so a pulled cable leaves nothing running. It reports in `/data/local/tmp/odji/feed.status`.
- The worker ends by itself after 30 seconds without a reader or 10 seconds without a picture, so a
  pulled cable leaves nothing running. It reports in `/data/local/tmp/odji/feed.status`:
  `feed_taken` pictures copied from the receiver, `feed_missed` published but not taken, `feed_queue_full` of
  those because the encoder loop was behind.
