# FM-DX RTL-SDR + HD Radio

Use an RTL-SDR dongle as the tuner for [FM-DX Webserver](https://github.com/NoobishSVK/fm-dx-webserver), with HD Radio (HD1-HD4) added. One dongle does both.

**Features:** analog FM stereo and RDS, automatic analog/HD blend on HD1, instant program switching, station logos and album art, traffic and weather radar maps, engineering details and gain control.

**Tested on macOS only.** Windows and Linux are unknown. The steps for them below have not been tried.

## How it works

| File | Job |
|---|---|
| `rtl_xdrd.py` | Analog FM tuner. Looks like an xdrd tuner to the webserver. |
| `hd_server.py` | Takes over the dongle while HD is on and runs `nrsc5`. |
| `hdradio.js` | Plugin entry file. |
| `hdradio/` | The browser and server halves of the plugin. |

## What you need

- An RTL-SDR dongle and an FM antenna
- A working [FM-DX Webserver](https://github.com/NoobishSVK/fm-dx-webserver#readme) (Node.js 18 or newer)
- Python 3
- [nrsc5](https://github.com/theori-io/nrsc5)
- A virtual audio cable
- An HD Radio station in range

## 1. Install the software (macOS)

```bash
brew install git python librtlsdr portaudio sox cmake autoconf automake libtool libao fftw
brew install blackhole-2ch
```

Restart the Mac after installing BlackHole.

Build nrsc5:

```bash
git clone https://github.com/theori-io/nrsc5.git
cd nrsc5 && mkdir build && cd build
CMAKE_PREFIX_PATH="$(brew --prefix)" cmake ..
make
sudo make install
```

Check it with `nrsc5 -v`.

## 2. Get this project

Download this repository, open a terminal in its folder, then:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
export DYLD_FALLBACK_LIBRARY_PATH="$(brew --prefix)/lib"
```

Run the `source` and `export` lines again in every new terminal window.

## 3. Install the plugin

Copy `hdradio.js` and the `hdradio` folder from this project into the webserver's `plugins` folder:

```
fm-dx-webserver/
└── plugins/
    ├── hdradio.js
    └── hdradio/
        ├── hd-logo.png
        ├── hdradio.js
        └── hdradio_server.js
```

Keep `rtl_xdrd.py` and `hd_server.py` together in one folder. `hd_server.py` imports from `rtl_xdrd.py`.

## 4. Start the two radio programs

### Find your audio device number

`--audio-device` takes a number, and it differs from computer to computer. List your devices:

```bash
python3 rtl_xdrd.py --list-audio
```

You will see something like this (yours will differ):

```
  0 BlackHole 2ch, Core Audio (2 in, 2 out)
> 1 MacBook Pro Microphone, Core Audio (1 in, 0 out)
< 2 MacBook Pro Speakers, Core Audio (0 in, 2 out)
```

The number at the start of each line is the device number. Find your virtual cable (`BlackHole 2ch` on a Mac, `CABLE Input` on Windows) and use its number. It must show `2 out`. The `>` and `<` marks only show the computer's default devices.

Numbers can change when you plug in or remove audio hardware, so check again if the sound goes missing.

### Run the programs

Replace `NUMBER` with your device number and `yourpassword` with a password you choose.

Terminal 1:

```bash
python3 rtl_xdrd.py --audio-device NUMBER --password yourpassword --deemph 75
```

Terminal 2:

```bash
python3 hd_server.py --audio-device NUMBER --xdr-password yourpassword
```

`--deemph 75` is for the Americas. Use 50 elsewhere for analog FM.

## 5. Set up FM-DX Webserver

Start the webserver and open its setup page.

1. **Tuner:** choose TCP/IP, IP `127.0.0.1`, port `7373`, and your password.
2. **Audio device:** choose `BlackHole 2ch`.
3. **Identification & Map:** enter your latitude and longitude (used for transmitter lookup).
4. **Plugins:** select **HD Radio**.
5. Save, then restart the webserver.

Open the tuner page and click **Turn HD on**.

## Settings

### Plugin

Created on first start at `plugins/plugins_configs/hdradio.json`:

| Key | Default | Meaning |
|---|---|---|
| `hdServerHost` / `hdServerPort` | `127.0.0.1` / `7374` | Where `hd_server.py` listens |
| `allowControl` | `true` | `false` makes the panel read-only for everyone |
| `allowGainControl` | `true` | `false` stops listeners changing gain |

**Public servers:** with the defaults, any visitor can turn HD on or off, change programs and change gain.

**Windows:** the webserver exposes the whole `plugins` folder to the web there, so do not add `xdrdPassword` to this file. The plugin reads the password from the webserver's own settings.

### hd_server.py

| Option | Meaning |
|---|---|
| `--gain 36` | Fixed starting gain in dB (default `auto`) |
| `--max-decoders 1` | Less CPU use, slower program switching |
| `--no-prewarm` | Start other programs only when selected |
| `--hd-timeout 0` | Never turn HD off for lack of signal (default 30 s) |
| `--ppm N` | Frequency correction |

Run either program with `--help` for the full list.

### HD logo

`hdradio/hd-logo.png` is included and used for the HD light. To change it, replace the file with another transparent PNG (under 350 KB) and refresh the page.

## Windows and Linux (untested)

**Linux (Debian/Ubuntu):**

```bash
sudo apt install git python3-venv build-essential cmake autoconf libtool libao-dev libfftw3-dev librtlsdr-dev libportaudio2 alsa-utils
```

Build nrsc5 as above (plain `cmake ..`, then run `sudo ldconfig` after installing). For the virtual cable, use the ALSA loopback module (`snd-aloop`).

**Windows:** build nrsc5 with MSYS2 using the [nrsc5 instructions](https://github.com/theori-io/nrsc5#readme), install the librtlsdr library and [VB-CABLE](https://vb-audio.com/Cable/). Send audio to `CABLE Input` and select `CABLE Output` in the webserver. Pass `--nrsc5 C:\path\to\nrsc5.exe` if it is not on PATH.

## Troubleshooting

| Problem | Try |
|---|---|
| Python cannot load librtlsdr (macOS) | Run the `export DYLD_FALLBACK_LIBRARY_PATH` line again |
| `symbol not found ... rtlsdr_set_dithering` | `pip install "pyrtlsdr==0.2.93"` |
| `nrsc5 not found` | Install it or pass `--nrsc5 /path/to/nrsc5` |
| Cannot open RTL-SDR | Close other SDR programs |
| Panel says `offline` | Start `hd_server.py` |
| Plugin not listed | Check the folder layout in step 3 |
| No audio | Use the same virtual cable in both programs and the webserver |
| No HD signal found | Try a stronger station, move the antenna, or adjust gain |

## Credits

HD decoding by [nrsc5](https://github.com/theori-io/nrsc5). Transmitter data from [maps.fmdx.org](https://maps.fmdx.org). Radar map by [Leaflet](https://leafletjs.com) and [OpenStreetMap](https://www.openstreetmap.org/copyright).
