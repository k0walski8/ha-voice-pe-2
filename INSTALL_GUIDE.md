# JBL Custom Voice PE Firmware - Installation Guide

This is a modified Home Assistant Voice PE firmware with the following JBL custom features:

## Features

### Custom Sounds
- **Wake sound** (`jbl_begin_sae.mp3`) — Plays when the wake word triggers (instead of the default wake_word_triggered.flac)
- **Thinking sound** (`jbl_latency_sae.mp3`) — Loops while STT and LLM are processing (between VAD end and TTS start)
- **Success chime** (`jbl_success_sae.mp3`) — Plays when the assistant responds with just "Done" / "Done." / "Done!"

### Smart Voice Focus (via Wyoming Voice Match)
- Install `wyoming-voice-match` as a Docker container between your Voice PE and your STT service
- It verifies the speaker's identity against enrolled voiceprints before forwarding audio
- It extracts only the enrolled speaker's voice from background noise (TV, other people)
- Rejects audio that doesn't match any enrolled speaker (prevents TV false activations)

### Adaptive Volume
- Automatically adjusts TTS playback volume based on estimated speaking volume
- Louder commands → louder TTS responses; softer commands → softer responses
- Toggle on/off via the "Adaptive volume" switch in Home Assistant

### OpenWakeWord Streaming Support
- Toggle the "OpenWakeWord streaming" switch ON to disable on-device microWakeWord
- Wake word detection is then handled by a Wyoming openWakeWord service in Home Assistant's Assist pipeline
- This allows you to use any openWakeWord model (including custom-trained ones) streamed from the server
- When OFF, the default on-device microWakeWord engine runs as normal

### Additional Improvements
- **Noise suppression** set to level 4 (maximum, up from 0) — dramatically reduces VAD false-triggers from TV/noise
- **Auto gain** set to 6 dBFS (up from 0) for more consistent mic levels
- **Volume multiplier** set to 2.0 (up from 1.0) for louder audio capture
- **STT transcript and TTS response** exposed as text sensors in Home Assistant for automations
- **Green LED success animation** when "Done" responses are detected

### Smart VAD (Fixes the "keeps listening too long" problem)

When the TV is blaring or other people are talking, the on-device VAD keeps detecting "speech" even after you stop talking, so the mic stays open way too long. Smart VAD fixes this with two mechanisms:

1. **Maximum listen time** — Force-stops the mic after N seconds (default: 12s). Even if the VAD thinks someone is still talking, the device cuts off. Adjustable via the "Max listen time" slider.

2. **VAD re-trigger detection** — Tracks how many times speech stops and restarts (speech→silence→speech). After the user speaks once, any additional VAD re-triggers are likely background noise. After N re-triggers (default: 2), the device force-stops. Adjustable via the "Max re-triggers" slider.

Both are controlled by the **"Smart listening"** switch — turn it off to use the default VAD behavior.

---

## Installation Methods

### Method 1: ESPHome Dashboard (Recommended)

This is the easiest method if you already have ESPHome set up.

#### Step 1: Fork or Host the Sound Files

The firmware YAML references sound files via HTTP URLs. You have two options:

**Option A: Fork this repo to your GitHub account**
1. Fork the `esphome/home-assistant-voice-pe` repo to your account
2. Add the JBL custom FLAC sound files to the `sounds/` directory of your fork
3. Edit `home-assistant-voice.yaml` and change the `sound_base_url` substitution:
   ```yaml
   sound_base_url: https://github.com/YOUR_USERNAME/home-assistant-voice-pe/raw/dev
   ```

**Option B: Host sounds locally (advanced)**
1. Place the FLAC files on a local web server accessible to the device
2. Change `sound_base_url` to point to your local server

#### Step 2: Copy the YAML to ESPHome

1. Open your ESPHome dashboard
2. If you already have a Voice PE device, click "Edit" on it
3. Replace the entire YAML content with the contents of `home-assistant-voice.yaml`
4. If this is a new device, create a new device and paste the YAML

#### Step 3: Install the Firmware

1. Click "Install" in the ESPHome dashboard
2. Choose "Wireless" if the device is already running ESPHome firmware
3. Choose "Plug in to this computer" for first-time installation (uses USB-C)

#### Step 4: Configure in Home Assistant

1. The device will appear in Home Assistant as a new device
2. Go to **Settings → Devices & Services → ESPHome** to adopt it
3. Configure your WiFi credentials if not already set

---

### Method 2: First-Time Factory Installation

If this is a brand new Voice PE or you're replacing the factory firmware:

1. Connect the Voice PE to your computer via USB-C
2. Install ESPHome on your computer:
   ```bash
   pip install esphome
   ```
3. Compile the firmware:
   ```bash
   cd ha-voice-pe
   esphome compile home-assistant-voice.yaml
   ```
4. Flash using the ESPHome web flasher or esptool:
   ```bash
   # Using esptool (find the correct port)
   esptool.py --chip esp32s3 --port /dev/ttyACM0 write_flash 0x0 .esphome/build/home-assistant-voice/.pioenvs/home-assistant-voice/firmware.bin
   ```

---

## Setting Up Wyoming Voice Match (Voice Focus / Speaker Isolation)

This is the backend service that makes the Voice PE immune to TV audio and other people's voices.

### Step 1: Deploy Wyoming Voice Match

Create a `docker-compose.yml`:

```yaml
services:
  wyoming-voice-match:
    image: ghcr.io/jxlarrea/wyoming-voice-match:latest
    container_name: wyoming-voice-match
    restart: unless-stopped
    ports:
      - "10350:10350"
    volumes:
      - ./data:/data
    environment:
      - UPSTREAM_URI=tcp://YOUR_STT_SERVICE_IP:10300  # e.g., wyoming-faster-whisper
      - LISTEN_URI=tcp://0.0.0.0:10350
      - VERIFY_THRESHOLD=0.30
      - EXTRACTION_THRESHOLD=0.25
      - HF_HOME=/data/hf_cache
      - LOG_LEVEL=DEBUG
    # Uncomment for GPU support:
    # deploy:
    #   resources:
    #     reservations:
    #       devices:
    #         - driver: nvidia
    #           count: all
    #           capabilities: [gpu]
```

For CPU-only:
```yaml
    image: ghcr.io/jxlarrea/wyoming-voice-match:cpu
```

Start it:
```bash
docker compose up -d
```

### Step 2: Enroll Your Voice

Record at least 30 samples (5 seconds each, speaking naturally):

```bash
mkdir -p data/enrollment/your_name

# Record from your PC mic:
for i in $(seq 1 30); do
  echo "Sample $i - speak naturally for 5 seconds..."
  arecord -r 16000 -c 1 -f S16_LE -d 5 "data/enrollment/your_name/sample_$(date +%Y%m%d_%H%M%S).wav"
  sleep 1
done
```

**Or record directly through the Voice PE satellite (better accuracy):**
```bash
docker compose stop wyoming-voice-match
docker compose run --rm --service-ports --entrypoint python wyoming-voice-match \
  -m scripts.enroll_record --speaker your_name --samples 10
docker compose start wyoming-voice-match
```

Generate the voiceprint:
```bash
docker compose run --rm --entrypoint python wyoming-voice-match \
  -m scripts.enroll --speaker your_name
```

### Step 3: Configure Home Assistant

1. Go to **Settings → Devices & Services → Wyoming Protocol**
2. Add a new integration pointing to your server's IP on port **10350**
3. Go to **Settings → Voice Assistants**
4. Edit your pipeline and set the **Speech-to-Text** to the new Wyoming Voice Match service
5. The Voice PE will now only respond to enrolled speakers and will filter out TV/background noise

---

## Setting Up OpenWakeWord Streaming

If you want to use openWakeWord instead of the on-device microWakeWord:

### Step 1: Deploy Wyoming OpenWakeWord

```yaml
services:
  wyoming-openwakeword:
    image: rhasspy/wyoming-openwakeword
    container_name: wyoming-openwakeword
    restart: unless-stopped
    ports:
      - "10400:10400"
    environment:
      - URI=tcp://0.0.0.0:10400
    # Add custom model support with volumes if needed
```

### Step 2: Configure Home Assistant

1. Go to **Settings → Devices & Services → Wyoming Protocol**
2. Add the openWakeWord integration (your server IP, port 10400)
3. Go to **Settings → Voice Assistants**
4. Edit your pipeline:
   - Set **Wake word** to use the openWakeWord service
   - Enable **Wake word entity** if desired
5. Toggle the **"OpenWakeWord streaming"** switch ON on your Voice PE device in Home Assistant

When this switch is ON:
- The on-device microWakeWord engine is stopped (saves CPU/memory)
- Wake word detection is handled entirely by the server-side openWakeWord
- The Voice PE listens for wake word triggers from the HA pipeline instead

When this switch is OFF:
- The on-device microWakeWord engine runs normally (default behavior)

---

## Home Assistant Switches & Sensors

After installation, the following new entities will be available on your Voice PE device:

### Switches
| Entity | Description | Default |
|--------|-------------|---------|
| **Thinking sound** | Play JBL latency sound while processing | ON |
| **Success chime** | Play JBL success sound on "Done" responses | ON |
| **Adaptive volume** | Auto-adjust TTS volume to match speaking volume | ON |
| **OpenWakeWord streaming** | Switch to server-side wake word detection | OFF |
| **Smart listening** | Enable smart VAD cutoff (max time + re-trigger detection) | ON |

### Number Entities (Sliders)
| Entity | Description | Default | Range |
|--------|-------------|---------|-------|
| **Max listen time** | Maximum seconds to listen before force-stop | 12s | 5-30s |
| **Max re-triggers** | VAD re-triggers tolerated before force-stop | 2 | 0-5 |
| **Re-trigger window** | Time window for counting re-triggers | 3.0s | 1-10s |

### Text Sensors
| Entity | Description |
|--------|-------------|
| **Last voice command** | The STT transcript of the last voice command |
| **Last voice response** | The TTS response text (useful for automations) |

---

## Customizing the Sounds

To use your own custom sounds:

1. Convert them to FLAC format (48kHz, mono, 16-bit):
   ```bash
   ffmpeg -i your_sound.mp3 -ar 48000 -ac 1 -sample_fmt s16 your_sound.flac
   ```

2. Replace the files in the `sounds/` directory:
   - `jbl_begin_sae.flac` — Wake/awaken sound
   - `jbl_latency_sae.flac` — Thinking/processing sound
   - `jbl_success_sae.flac` — Success "Done" sound

3. Update the `sound_base_url` in the YAML substitutions to point to your hosted files

4. Re-flash the firmware

---

## Troubleshooting

### Thinking sound plays but doesn't stop
This can happen if the STT/LLM response is very fast. The `stop_thinking_sound` script is called in both `on_intent_progress` and `on_tts_start`, so it should stop reliably. If it persists, try toggling the "Thinking sound" switch off and on.

### Success chime doesn't play on "Done"
- Make sure the "Success chime" switch is ON
- Check the Home Assistant logs: the TTS response text must be exactly "Done" (case-insensitive, with optional trailing punctuation/spaces)
- Some conversation agents may respond with "Done!" or "Done." — these are handled by the trim logic

### OpenWakeWord doesn't detect wake words
- Make sure the openWakeWord container is running and accessible
- Verify the Wyoming integration is added in HA
- Check that the pipeline is configured to use openWakeWord as the wake word provider
- Make sure the "OpenWakeWord streaming" switch is ON on the device

### Voice Match rejects my commands
- Lower the `VERIFY_THRESHOLD` (try 0.25)
- Re-enroll with more samples, especially at varied volumes and distances
- Record enrollment samples directly through the satellite mic for best results

---

## File Structure

```
ha-voice-pe/
├── home-assistant-voice.yaml    # Main firmware YAML (modified)
├── home-assistant-voice.factory.yaml  # Factory install YAML
├── home-assistant-voice.8mb.yaml      # 8MB flash variant
├── sounds/
│   ├── jbl_begin_sae.flac       # Custom: Wake/awaken sound
│   ├── jbl_latency_sae.flac     # Custom: Thinking/processing sound
│   ├── jbl_success_sae.flac     # Custom: Success "Done" sound
│   ├── jbl_begin_sae.mp3        # Original MP3 sources
│   ├── jbl_latency_sae.mp3
│   ├── jbl_success_sae.mp3
│   └── ... (original sounds)
├── esphome/                     # Custom ESPHome components
├── modules/                     # Grove module configs
├── static/                      # Web static files
├── INSTALL_GUIDE.md             # This file
└── README.md                    # Original readme
```
