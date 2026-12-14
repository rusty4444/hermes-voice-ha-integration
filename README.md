# Hermes × Home Assistant Voice Integration
<p align="center">
  <a href="https://buymeacoffee.com/rusty4" target="_blank">
    <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="50">
  </a>
</p>



![Hermes + Home Assistant Logo](logo.png)

Connect **Hermes Agent** to **Home Assistant** so Hermes can understand your home, call HA services, and optionally run a wake-word → STT → LLM → TTS voice loop.

This repository is a bundle of three pieces:

| Piece | Path | What it does |
|---|---|---|
| Home Assistant custom integration | `custom_components/hermes/` | Adds the `hermes` integration, HA services, status sensors, and the Lovelace action bar. |
| Hermes Home Assistant plugin | `plugins/home_assistant/` | Gives Hermes tools for entity search, state lookup, service calls, bulk control, scene/script discovery, and HA context. |
| Hermes voice-stack plugin | `plugins/voice_stack/` | Adds wake-word, speech-to-text, text-to-speech, and voice pipeline helpers. |

| Install target | Mechanism | Artifact/source | Current maturity |
|---|---|---|---|
| HA custom integration | HACS custom repository or manual copy | GitHub tag/source distribution, `custom_components/hermes/` | Supported |
| Hermes plugins | Copy into `~/.hermes/hermes-agent/plugins` or install the Python wheel | Wheel/source distribution, `plugins/*` | Supported |
| HA add-on | Home Assistant Supervisor add-on scaffold | GitHub tag/source distribution, `addon/` | Early scaffold |

The Python wheel is intentionally plugin-focused. Use the GitHub tag or source distribution for the full HACS/custom-component/add-on bundle.

> **v0.0.20 (2026-11-12):** strips inline `[HW:...]` markers from speech on every Assist turn while keeping route advertisement and entity execution strictly limited to turns from the configured panel device ([#65](https://github.com/rusty4444/hermes-voice-ha-integration/pull/65)), so a shared conversation session that used the panel earlier cannot read a stray marker out loud on a follow-up turn without `device_id` or from another device. Thanks to Joel Silva ([@byjaps](https://github.com/byjaps)) for hardware verification and reporting in [#58](https://github.com/rusty4444/hermes-voice-ha-integration/issues/58). Update the HA integration (and Hermes-side plugins if upgrading from before v0.0.19), then restart Home Assistant. See the [changelog](CHANGELOG.md) for scope and limitations.

---

## What you get

- Ask Hermes natural-language smart-home questions: “Is the kitchen light on?”
- Let Hermes call Home Assistant services: lights, switches, scenes, scripts, climate, media players, and more.
- Use safety controls: blocked service domains, optional allow-list, and JSON-line audit logging.
- Expose Hermes health into HA as status sensors.
- Bridge HA-originated voice lifecycle events over the documented WebSocket protocol (`docs/ws-protocol.md`).
- Add a small Lovelace action bar to dashboards.
- Build toward local voice control with configurable STT/TTS/wake-word engines.

## Important reality check

The stack can be fully local **if you choose local engines and a local model**. The defaults are developer-friendly, not always cloud-free:

- Hermes can run local models or remote providers depending on your Hermes config.
- Edge TTS is network-backed. Use Piper for offline TTS.
- Porcupine requires a Picovoice access key. OpenWakeWord is the open-source option.
- `media_player` playback needs audio that Home Assistant can access; generated local files may require an HTTP/media bridge in more complex deployments.

---

## Architecture

```text
Voice / Chat request
        │
        ▼
Hermes Agent
  ├─ plugins/home_assistant     → HA REST/WebSocket API
  └─ plugins/voice_stack        → wake word / STT / TTS / media playback
        │
        ▼
Home Assistant
  ├─ custom_components/hermes   → config flow, services, sensors
  └─ Lovelace dashboard card    → custom:hermes-action-bar
```

### Hermes tools provided by the HA plugin

| Tool | Purpose |
|---|---|
| `ha_search_entities` | Search entities by name, domain, area-like metadata, or entity ID. |
| `ha_get_state` | Fetch current state and attributes for one entity. |
| `ha_call_service` | Call a Home Assistant service with safety checks. |
| `ha_get_overview` | Build a compact overview of the home. |
| `ha_list_services` | Discover service domains and service names. |
| `control_light_and_set_scene` | Compound helper for common light + scene actions. |
| `turn_off_all_except` | Turn off a domain while preserving chosen entities. |
| `ha_bulk_control` | Run multiple service calls and summarise results. |

### Voice tools provided by the voice plugin

| Tool | Purpose |
|---|---|
| `voice_status` | Show engine availability and pipeline state. |
| `voice_enable` | Enable continuous wake-word listening. |
| `voice_disable` | Disable continuous voice mode. |
| `voice_speak` | Speak text through the configured TTS engine. |
| `voice_listen` | One-shot record + transcription. |
| `voice_prompt` | Build the voice-optimised prompt with HA context. |

### If you already use Hermes' bundled Home Assistant integration

This project and Hermes' bundled Home Assistant integration can run side by side:

- the bundled integration lets Hermes talk to Home Assistant from inside Hermes chats and skills
- this project lets Home Assistant talk back to Hermes, including the Assist conversation-agent bridge, status sensors, WebSocket lifecycle, and optional voice-stack helpers
- existing skills that call the bundled `ha_get_state`, `ha_call_service`, or other built-in HA tools should keep working because this package installs separate plugin directories and does not replace the bundled integration
- if both integrations expose similarly named tools in your Hermes profile, keep using the tool names your existing skills already reference, or disable one plugin explicitly in `~/.hermes/config.yaml` if you want to avoid overlap

In short: install this when you want Home Assistant to use Hermes as a voice/chat brain. Keep the bundled integration when you want Hermes to operate Home Assistant as a tool provider.

---

## Prerequisites

You need:

1. **Home Assistant** with network access from the machine running Hermes.
2. **Hermes Agent** installed and working.
3. A **Home Assistant Long-Lived Access Token** for Hermes.
4. Python 3.11+ for local development/plugin execution.
5. Optional audio dependencies if you want voice input/output on the Hermes machine.

---

## Step 1 — Install Hermes Agent

Install Hermes using the official installer:

```bash
curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash
```

Restart your shell, then verify:

```bash
hermes --version
hermes doctor
```

Run the setup wizard if this is your first Hermes install:

```bash
hermes setup
```

Choose a model/provider. For a local-first HA assistant, configure Hermes to use your local model endpoint (for example Ollama, vLLM, or llama.cpp). Remote providers also work.

---

## Step 2 — Create a Home Assistant token

1. Open Home Assistant.
2. Click your user profile/avatar.
3. Scroll to **Security**.
4. Under **Long-Lived Access Tokens**, click **Create Token**.
5. Name it something clear, for example `Hermes Agent`.
6. Copy the token now. Home Assistant only shows it once.

Keep this token private. It can control your Home Assistant instance with your account permissions.

---

## Step 3 — Install the Hermes plugins

### Recommended: install from the Python package

Install or upgrade the package directly from GitHub, then run the bundled plugin installer:

```bash
python3 -m pip install --upgrade "hermes-voice-ha-integration @ git+https://github.com/rusty4444/hermes-voice-ha-integration.git@v0.0.20"
hermes-ha-install-plugins
```

The installer copies the packaged `home_assistant` and `voice_stack` plugin directories into `~/.hermes/hermes-agent/plugins`. On upgrade it replaces the existing plugin directories first, so files removed from newer releases do not remain behind from older manual copies.

If your Hermes Agent profile lives somewhere else, pass it explicitly:

```bash
hermes-ha-install-plugins --profile /path/to/hermes-agent-profile
```

### Manual source install

If you prefer to inspect or edit the source locally, clone the repository and copy the plugins yourself:

```bash
mkdir -p ~/dev
cd ~/dev
git clone https://github.com/rusty4444/hermes-voice-ha-integration.git
cd hermes-voice-ha-integration

mkdir -p ~/.hermes/hermes-agent/plugins
rm -rf ~/.hermes/hermes-agent/plugins/home_assistant ~/.hermes/hermes-agent/plugins/voice_stack
cp -R plugins/home_assistant ~/.hermes/hermes-agent/plugins/home_assistant
cp -R plugins/voice_stack ~/.hermes/hermes-agent/plugins/voice_stack
```

The `rm -rf` lines are intentional during manual upgrades: they avoid leaving stale files behind if a release removes or renames plugin files.

Configure Home Assistant connection details for Hermes. The plugin reads standard environment variables:

```bash
cat >> ~/.hermes/.env <<'EOF'
# URL to your Home Assistant instance (not the Hermes URL)
HASS_URL=http://homeassistant.local:8123
# Long-lived access token from HA user profile → Security → Long-Lived Access Tokens
HASS_TOKEN=replace-with-your-long-lived-access-token
# Bearer token for the HA-to-Hermes WebSocket connection. Needed when HA is on another host.
HERMES_HA_WS_TOKEN=
EOF
```

**About the `HASS_URL` format:** The URL must include a scheme (`http://` or `https://`) and a hostname or IP address. For example `http://192.168.1.50:8123`. If you see `"No host part in the URL"`, the URL is missing the `http://` prefix or the hostname.

**About `HERMES_HA_WS_TOKEN`:** This secures the connection **from Home Assistant to Hermes**. The receiver listens on all network interfaces and lets the connecting client ask Hermes to control Home Assistant, so a token is needed whenever Home Assistant runs on another machine or container:

- **Leave empty** (or omit) only when Home Assistant runs on the same machine as Hermes. Without a token, the receiver accepts connections from this machine only (127.0.0.1 or ::1) and refuses everyone else with 401.
- To accept tokenless connections from other hosts anyway, set `HERMES_HA_WS_ALLOW_UNAUTHENTICATED=1`. Anyone who can reach port 7860 can then operate your home through Hermes, so only do this on a network you fully trust.
- **Set to any string** (e.g. `my-hermes-token`) if you want to require a matching token on the HA side. If you set this, enter the same value in the HA custom integration setup form field "Hermes API / WebSocket token".
- If unset, the system falls back to `API_SERVER_KEY` or `HERMES_API_KEY` if either is configured.

If your HA URL is different, use that instead, for example:

```bash
HASS_URL=http://192.168.1.50:8123
```

Enable the plugins in `~/.hermes/config.yaml`:

```yaml
plugins:
  enabled:
    - home_assistant
    - voice_stack
```

If your config already has a `plugins.enabled` list, add the two entries instead of replacing the whole section.

Restart the Hermes process that actually owns the configured receiver port after changing plugins or `.env`. The owner can be the gateway, a dashboard or a CLI session; restarting a different Hermes process does not replace the listener. In [the #49 reporter's setup](https://github.com/rusty4444/hermes-voice-ha-integration/issues/49#issuecomment-6390381851), `hermes dashboard` held port 7860, so `hermes gateway restart` alone was not the required restart. Use that process's normal service or launch procedure, and restart Home Assistant after updating its integration.

**How the WebSocket receiver starts:** The WebSocket receiver does not require a standalone `server.py` file. It starts automatically when the `voice_stack` plugin loads. After restarting Hermes, check that the WebSocket is active:

```bash
# Confirm the plugin is loaded: run `hermes plugins` and check that
# voice_stack appears in the list (it's an interactive prompt, so piping
# through grep won't work).
hermes plugins

# Test the WebSocket endpoint (replace with your Hermes host/port).
# If HERMES_HA_WS_TOKEN, API_SERVER_KEY, or HERMES_API_KEY is set in your
# ~/.hermes/.env, include it as a bearer token or you'll see
# "Invalid bearer token":
curl -N --no-buffer \
  -H "Accept: text/event-stream" \
  -H "Authorization: Bearer <YOUR_TOKEN>" \
  http://localhost:7860/api/hermes/ws
```

The `voice_stack` plugin starts a small HA-facing WebSocket receiver at:

```text
ws://<hermes-host>:7860/api/hermes/ws
```

Home Assistant connects to this endpoint through the **Hermes URL** you enter below. If `HERMES_HA_WS_TOKEN`, `API_SERVER_KEY`, or `HERMES_API_KEY` is set, the HA custom integration token must match it.

When running the Home Assistant add-on, expose/map TCP port `7860` so Home Assistant can reach the HA-facing receiver. The bundled add-on config maps `7860/tcp` by default.

The add-on also sets `HOME`, `HERMES_HOME`, and `HERMES_VOICE_CACHE` to `/data/hermes` so voice engines that call `Path.home()` write their cache under `/data/hermes/voice_cache` instead of `/root/.hermes/voice_cache`.

---

## Step 4 — Test Hermes ↔ Home Assistant before installing anything in HA

Start Hermes:

```bash
hermes
```

Ask:

```text
Search my Home Assistant lights.
```

Then try a read-only state check:

```text
Is the living room light on?
```

Expected result:

- Hermes should use `ha_search_entities` or `ha_get_state`.
- The response should include the current state from Home Assistant.
- If Home Assistant is unreachable, Hermes should say that it cannot reach HA rather than crashing.

If this fails, skip ahead to [Troubleshooting](#troubleshooting) before enabling write actions.

---

## Step 5 — Install the Home Assistant custom integration

### Option A — HACS custom repository

1. In Home Assistant, open **HACS**.
2. Open the three-dot menu → **Custom repositories**.
3. Add this repository URL:

   ```text
   https://github.com/rusty4444/hermes-voice-ha-integration
   ```

4. Choose category **Integration**.
5. Install **Hermes Voice Assistant**.
6. Restart Home Assistant.

### Option B — Manual install

From this repo checkout, copy the custom component into HA's config directory:

```bash
cp -R custom_components/hermes /config/custom_components/hermes
```

If you are copying over SSH/Samba from another machine, the target is the Home Assistant config directory:

```text
/config/custom_components/hermes
```

Restart Home Assistant after copying.

---

## Step 6 — Add the integration in Home Assistant

1. Open **Settings → Devices & services**.
2. Click **Add integration**.
3. Search for **Hermes Voice Assistant**.
4. Complete the setup form:

![Hermes setup UI field guide](docs/setup-ui-guide.png)

| Setup field | What it means | Example |
|---|---|---|
| **Hermes Agent API URL** | The base URL of the machine or container running Hermes Agent's HA-facing API/WebSocket receiver. This must be reachable from Home Assistant. It is **not** your Home Assistant URL. | `http://192.168.1.20:7860` or `http://hermes.local:7860` |
| **Hermes API / WebSocket token** | The bearer token expected by Hermes for the HA WebSocket/API receiver. Use `HERMES_HA_WS_TOKEN` if you set it; otherwise use the fallback token configured as `API_SERVER_KEY` or `HERMES_API_KEY`. This is **not** a Home Assistant long-lived access token. | the same shared Hermes token from `~/.hermes/.env` |

Visual check:

```text
Home Assistant  →  http://<hermes-host>:7860  →  /api/hermes/ws
```

Do **not** enter `http://homeassistant.local:8123` in the Hermes URL field. That URL is only used by Hermes itself when Hermes talks back to Home Assistant via `HASS_URL`.

This integration registers a Home Assistant Assist conversation agent (`HermesConversationAgent`) on the `Platform.CONVERSATION` platform and handles both incoming `assist_query` and outgoing `assist_response` WebSocket messages. After setup, Hermes will appear in the **Preferred conversation agent** selector under **Settings → Voice assistants**.

> **Important:** the Hermes side of this round trip ships in this repository. The `voice_stack` plugin from [Step 3](#step-3--install-the-hermes-plugins) answers every `assist_query` with an `assist_response` (since v0.0.11), so you don't need to implement anything else or wait for another release. HACS only updates the Home Assistant side: install or upgrade the Hermes-side plugins with `hermes-ha-install-plugins`, then restart the Hermes process that owns port 7860. If the plugin is missing or older than v0.0.11, Assist queries time out after 45 seconds. See [Assist pipeline times out](#assist-pipeline-times-out-with-sorry-hermes-is-not-responding-right-now) for checks.
>
> The bundled handler replies with a single Hermes LLM completion. It does **not** run Hermes tools, so through Assist it can answer and converse but cannot itself call Home Assistant services; it may reply as though it acted. For house commands spoken through Assist, use [local HA intent handling](#local-ha-intent-handling-opt-in-off-by-default) in `commands` mode or HA's own pipeline option **Prefer handling commands locally**.

5. Submit.

The integration adds:

- `hermes.hermes_command` service for HA-native service dispatch.
- `hermes.voice_settings` service for voice/dashboard helpers.
- Hermes status entities:
  - `sensor.hermes_gateway_status` — Hermes gateway reachable or offline
  - `sensor.hermes_uptime_hours` — how long Hermes has been running
  - `sensor.hermes_total_interactions` — number of voice interactions
  - `sensor.hermes_total_errors` — number of voice errors
  - `sensor.ha_ws_connection` — HA WebSocket connection state
  - `sensor.hermes_voice_ready` — voice pipeline ready flag
  - `sensor.hermes_tts_voice` — configured default TTS voice
  - `sensor.hermes_stt_engine` — configured STT engine
  - `sensor.hermes_wake_word` — configured wake-word keyword(s)
  - `sensor.hermes_media_player` — configured media player for TTS

---

## Step 7 — Configure the voice pipeline via the HA options UI

After adding the integration, open **Settings → Devices &amp; services → Hermes Voice Assistant → Options**.

The options flow has three pages. The third, voice panel control, is optional and off unless you fill it in.

### Page 1 — Allow-listed entities, SSL &amp; local handling

| Field | What to enter |
|---|---|
| **Entity IDs to monitor** | One entity per line or comma-separated (empty = all entities) |
| **Verify SSL certificates** | Toggle off if your Hermes endpoint uses a self-signed cert |
| **Local HA intent handling** | `off` (default), `answers`, or `commands` — see below |

### Page 2 — Voice pipeline

![Hermes HA config/options UI — voice pipeline](docs/ha-config-flow-screenshot.png)

*Mockup of the **Step 2 — Voice pipeline** options page. The **Step 1 — Allow-listed entities & SSL** page appears first, with an entity-ID editor and an SSL toggle.*

| Field | What to enter |
|---|---|
| **TTS engine** | `edge` (default, network), `piper` (local), `elevenlabs`, or `openai` |
| **Default TTS voice / voice-ID** | Voice name or ID for the chosen TTS engine (e.g. `en-US-AriaNeural` for Edge TTS) |
| **STT engine** | `faster-whisper` (default, local) or `whisper-cpp` |
| **STT model size** | Model size for the chosen STT engine: `tiny`, `base`, `small`, `medium`, `large` |
| **Wake-word engine** | `porcupine` (default), `openwakeword`, or `command` |
| **Wake-word keyword(s)** | One keyword per line or comma-separated (e.g. `hey jarvis`, `computer`) |
| **Media player entity ID** | HA `media_player.*` entity used for TTS playback (e.g. `media_player.living_room_speaker`) |

Values are persisted in the config entry options. After saving, Hermes reads them from `entry.options` on every restart. Screenshots of the live UI are welcome via PR.

### Local HA intent handling (opt-in, off by default)

Home Assistant ships a native intent engine that answers house questions and runs recognised house commands locally, using HA's own sentence templates — no LLM, milliseconds instead of seconds. Hermes can use HA's strict intent dispatcher after a request reaches the selected Hermes agent. This integration-level path deliberately bypasses sentence-trigger automations.

> **Scope:** this option controls only the extra local attempt inside the Hermes agent. Home Assistant itself evaluates sentence-trigger automations before invoking the selected agent, and an Assist pipeline with **Prefer handling commands locally** enabled may execute native intents first. If every request must reach Hermes, disable that pipeline option and review your HA sentence-trigger automations as well as leaving this option `off`.

| Mode | Behaviour |
|---|---|
| `off` (default) | Every request that reaches the Hermes agent goes to Hermes; this integration performs no additional local handling. It does not disable HA's upstream pipeline routing described above. |
| `answers` | For requests that reach Hermes, HA's strict intent dispatcher filters out everything except known read-only query intents (state, temperature, date/time, and timer status) **before execution**, then speaks a matching answer immediately. Commands are not executed by this integration-level path and are sent to Hermes. |
| `commands` | As `answers`, plus recognised house-command intents matched **on the intact transcript**. Sentence-trigger automations are not run by this integration-level path. |

Four safety properties apply to this integration-level local path:

- **Local cleanup never rewrites the Hermes payload.** The only cleanup is dropping known whisper.cpp non-speech annotations at the end of a *copy* used for the local attempt (`[música]`, `(risos)`, `[BLANK_AUDIO]` …). If local handling does not match, Hermes receives the exact original transcript, including boundary whitespace.
- **Oversized requests are rejected, never truncated.** Inputs beyond the 4096-character limit are sent to neither HA's local dispatcher nor Hermes, so truncation cannot turn a qualified request into a different executable command.
- **Words and clauses are never guessed away.** The local path does not shorten sentences or remove ordinary trailing words. A multi-clause request therefore stays intact and falls through to Hermes when HA cannot match it as written.
- **`answers` mode filters before execution.** Only a small allow-list of read-only built-in query intent names reaches HA's intent handlers. This is based on the matched intent name rather than `response_type`, because HA's date, time, and timer handlers may return `ACTION_DONE` despite being read-only.

> **Security note (`commands` mode):** requests handled locally never reach Hermes, so they are not filtered by the Hermes Home Assistant plugin's allow-list/block-list and never appear in its audit log. The path executes recognised HA intents only and does not run sentence-trigger automations. Home Assistant's own entity-exposure boundaries still apply. Turn `commands` on only if that trade-off is acceptable; leave it `off` if your allow-list is what keeps unsafe entities out of voice control.

### Page 3 — Voice panel control (optional, off by default)

If one of your Assist devices is a voice panel with a screen (an ESP32 display satellite, for example), Hermes can show a line of text on it and set its screen brightness and speaker volume as part of a normal reply. It does this with markers at the start of the reply, which Home Assistant removes before the reply is spoken:

```text
[HW:/display/info:{"text":"Lights off"}] [HW:/light:{"brightness_pct":40}] All the downstairs lights are off.
```

The panel speaks "All the downstairs lights are off.", its HUD shows "Lights off" and its screen dims to 40 %. The convention comes from [@byjaps](https://github.com/byjaps)' proposal in [#58](https://github.com/rusty4444/hermes-voice-ha-integration/issues/58).

| Field | What to enter |
|---|---|
| **Panel device** | The Assist satellite device that is the panel. Leave empty to keep the feature off. |
| **HUD text entity** | A `text.*` or `input_text.*` entity the panel displays. Enables `/display/info`. |
| **Screen light** | The panel's backlight `light.*` entity. Enables `/light`. |
| **Speaker volume entity** | A `number.*` or `input_number.*` entity for the panel speaker. Enables `/volume`. |
| **Maximum HUD text length** | Longer text is cut to this length (default 60), or to the entity's own maximum if that is lower. |
| **Minimum / maximum screen brightness** | Range every brightness request is clamped to (default 10–100 %). |
| **Minimum / maximum speaker volume** | Range every volume request is clamped to (default 20–80 %). The percentage is mapped onto the entity's own min–max range and step. |

How it behaves:

- **Only the configured panel, only configured routes.** Markers are advertised and executed only for Assist requests from the selected device, and only for routes that have an entity. Requests from other devices, typed requests and installs without a panel device send the same `assist_query` as before and never trigger panel service calls, though any stray `[HW:...]` marker is still stripped before speech so a shared conversation session cannot read it aloud.
- **Hermes is told the routes and limits.** For panel requests the integration adds `device_id` and a `panel` object to `assist_query`. The bundled `voice_stack` receiver uses it to describe the marker convention, with your limits, in its system prompt. Other requests use the old prompt.
- **Limits are enforced in Home Assistant, not by the model.** Brightness and volume are clamped to your ranges whatever the reply asks for. A reply can't name its own entity, so markers can only reach the three entities you picked.
- **Clean first, run only what parses.** Every marker-shaped span is removed from the speech, including broken ones, so a half-written marker is never read aloud. Only a well-formed marker with a JSON object body runs. Unknown routes, routes without an entity, missing entities and non-numeric values are skipped and logged. Only the first marker per route runs.
- **The reply never waits for the panel.** Service calls run in a background task with `blocking=False`. A slow or offline panel is logged and doesn't delay or break the reply. If a reply contains only markers, the panel says a short "Done." (localised for a few languages) instead of going silent.

Requirements and limitations:

- Use the Home Assistant integration and the Hermes plugins from the **same release**. An older `voice_stack` plugin ignores the `panel` field, so Hermes never learns the convention and no markers are produced.
- The model decides when to use a marker. The integration only guarantees what happens to markers once they arrive.
- The panel's ESPHome (or other) firmware has to expose the HUD text, backlight and volume as Home Assistant entities. This integration doesn't talk to the device directly.
- Tested with mocked Home Assistant objects, not yet on a live panel.

---

## Step 8 — Add the Lovelace action bar

Add this card to a dashboard:

```yaml
type: custom:hermes-action-bar
title: Hermes Voice
show_status: true
```

If the browser shows “Custom element doesn’t exist”, hard refresh the dashboard and confirm `/hermes_static/hermes_action_bar.js` is registered by the integration/HACS install.

---

## Step 9 — Configure safety controls

The plugin blocks dangerous service domains by default, including:

- `shell_command`
- `command_line`
- `python_script`
- `pyscript`
- `hassio`
- `rest_command`

For extra safety, create an allow-list at:

```text
~/.hermes/ha_allow_list.json
```

Example:

```json
{
  "enabled": true,
  "rules": [
    {"entity_id": "light.*", "services": ["turn_on", "turn_off", "toggle"]},
    {"entity_id": "scene.*", "services": ["turn_on"]},
    {"entity_id": "media_player.living_room", "services": ["play_media", "volume_set"]}
  ]
}
```

When enabled, service calls not matching the allow-list are denied.

Audit logs are written as JSON lines to:

```text
~/.hermes/ha_audit.log
```

---

## Step 10 — Optional: fine-tune voice engines outside HA

Install optional voice dependencies in the Python environment that runs Hermes.

### TTS options

#### Edge TTS (easy, network-backed)

```bash
pip install edge-tts
```

Configure:

```bash
cat >> ~/.hermes/.env <<'EOF'
HERMES_TTS_ENGINE=edge
HERMES_TTS_VOICE=en-US-AriaNeural
EOF
```

#### Piper TTS (offline)

```bash
pip install piper-tts
```

Download a Piper voice model from:

```text
https://huggingface.co/rhasspy/piper-voices
```

Configure:

```bash
cat >> ~/.hermes/.env <<'EOF'
HERMES_TTS_ENGINE=piper
HERMES_TTS_VOICE=en_US-lessac-medium
EOF
```

### STT options

#### faster-whisper

```bash
pip install faster-whisper sounddevice numpy
```

Configure:

```bash
cat >> ~/.hermes/.env <<'EOF'
HERMES_STT_ENGINE=faster-whisper
HERMES_STT_MODEL=tiny
EOF
```

### Wake-word options

#### Porcupine

```bash
pip install pvporcupine pyaudio
```

Create a Picovoice key, then add:

```bash
cat >> ~/.hermes/.env <<'EOF'
HERMES_WAKE_WORD_ENGINE=porcupine
HERMES_WAKE_WORD=computer
PORCUPINE_ACCESS_KEY=replace-with-picovoice-key
EOF
```

#### OpenWakeWord

```bash
pip install openwakeword pyaudio numpy
```

Configure:

```bash
cat >> ~/.hermes/.env <<'EOF'
HERMES_WAKE_WORD_ENGINE=openwakeword
EOF
```

### Media player output

To route spoken responses through Home Assistant:

```bash
cat >> ~/.hermes/.env <<'EOF'
HERMES_MEDIA_PLAYER=media_player.living_room
EOF
```

> Note: `media_player.play_media` needs a URL/path Home Assistant and the target player can access. Local `file://` paths from the Hermes machine are not always playable by HA media players.

---

## Step 11 — Optional Home Assistant add-on

This repository includes an early HA add-on scaffold in `addon/`. Use it if you want Hermes voice services to run under Home Assistant Supervisor instead of a separate machine.

High-level flow:

1. Add this repository as an add-on repository in **Settings → Add-ons → Add-on Store → Repositories**.
2. Install **Hermes Voice Assistant**.
3. Configure model/STT/TTS/wake-word settings in the add-on options.
4. Start the add-on.
5. Open the add-on logs and confirm Hermes starts cleanly.

The add-on is intentionally marked `boot: manual` in `v0.0.7`. Start it manually first, verify logs, then decide whether to change boot behaviour later.

---

## Verification checklist

### Read-only test

Ask Hermes:

```text
What Home Assistant entities can you see?
```

Expected: a grouped summary or list of entities.

### State test

Ask:

```text
Is the kitchen light on?
```

Expected: current state and attributes from HA.

### Safe service-call test

Ask:

```text
Turn on the kitchen light.
```

Expected:

- Hermes calls `ha_call_service`.
- The HA light changes state.
- An audit-log entry is written if auditing is enabled.

### Home Assistant service test

In **Developer Tools → Services**, call:

```yaml
service: hermes.hermes_command
data:
  domain: light
  service: turn_on
  entity_id: light.kitchen
```

Expected: HA dispatches `light.turn_on`.

### Voice status test

Ask Hermes:

```text
Show voice status.
```

Expected: installed/uninstalled status for configured STT, TTS, wake-word engines.

---

## Development setup

```bash
cd ~/dev/hermes-voice-ha-integration
python3 -m venv .venv
source .venv/bin/activate
pip install -e '.[dev]'
python -m pytest tests/ -q
```

Run static compilation:

```bash
python -m compileall -q custom_components plugins tests
```

Build package metadata:

```bash
python -m build --sdist --wheel
```

Run release integrity checks:

```bash
python scripts/check_release_integrity.py
```

See [`docs/release.md`](docs/release.md) for the full release checklist and artifact semantics.

The tests are mocked and do not require a live Home Assistant instance.

---

## Troubleshooting

### Hermes cannot see Home Assistant

Check:

```bash
grep -E '^HASS_URL=|^HASS_TOKEN=' ~/.hermes/.env
curl -H "Authorization: Bearer $HASS_TOKEN" "$HASS_URL/api/"
```

A healthy HA API response looks like:

```json
{"message":"API running."}
```

### Hermes says Home Assistant is unavailable

Common causes:

- Wrong `HASS_URL`.
- Token copied incorrectly.
- Home Assistant is using HTTPS with a certificate your machine does not trust.
- Docker/add-on networking cannot resolve `homeassistant.local`.

Try an IP address first:

```bash
HASS_URL=http://192.168.1.50:8123
```

### The Lovelace card does not load

- Restart Home Assistant after installing the integration.
- Clear browser cache or hard refresh.
- Confirm `hacs.json` is at the repository root if using HACS.
- Confirm the resource URL is `/hermes_static/hermes_action_bar.js`.

### Assist pipeline times out with "Sorry, Hermes is not responding right now."

Assist speaks this when the HA integration either could not send the `assist_query` (the WebSocket to Hermes is down) or did not receive an `assist_response` within 45 seconds.

The receiver that answers `assist_query` is the bundled `voice_stack` plugin; it is not a separate Hermes Agent feature. Check, in order:

1. **The Hermes-side plugins are current.** HACS updates only the Home Assistant integration. Reinstall the plugins from the same release, as in [Step 3](#step-3--install-the-hermes-plugins):

   ```bash
   python3 -m pip install --upgrade "hermes-voice-ha-integration @ git+https://github.com/rusty4444/hermes-voice-ha-integration.git@v0.0.20"
   hermes-ha-install-plugins
   ```

   The installed `voice_stack/ws_receiver.py` must contain `async def handle_assist_query`. v0.0.10 and older copies do not, and every Assist query times out.
2. **The right Hermes process was restarted.** Restart whichever process holds port 7860 (`hermes dashboard`, the gateway, or a CLI session), not just any Hermes process.
3. **Home Assistant is connected.** `sensor.hermes_gateway_status` should be `on`. If it is `off`, check the Hermes URL, the token and that port 7860 is reachable from Home Assistant.
4. **The query reaches Hermes.** `curl http://<hermes-host>:7860/health` should show `"active_connections": 1` and an `assist_query` count under `message_counters` that rises with each Assist request. If the count stays at zero, Home Assistant is talking to a different host or port.
5. **Hermes can reach its model.** The handler waits for one Hermes LLM completion. A slow or failing model provider produces a spoken error or, if the provider takes longer than 45 seconds, the same timeout.

Only if you are writing your own receiver instead of using `voice_stack`:

1. Handle incoming `{"type": "assist_query", "text": "...", "conversation_id": "...", "language": "..."}`.
2. Generate a reply.
3. Send `{"type": "assist_response", "text": "...", "conversation_id": "...", "speech": {"plain": {"speech": "...", "extra_data": null}}}`.
4. Echo the `conversation_id` exactly — do not generate a new one. The conversation agent expects exactly one response per query; extra responses for the same ID are dropped.

### Voice commands transcribe but do not play audio

- Confirm `HERMES_MEDIA_PLAYER` is a real `media_player.*` entity.
- Confirm the player supports `play_media`.
- If running Hermes outside HA, ensure HA can access generated audio. This may need an HTTP-accessible media bridge.

### Permission denied for `/root/.hermes/voice_cache` in the add-on

Update to an add-on build that sets `HOME=/data/hermes`. The add-on should log the Hermes home as `/data/hermes`, and the cache directory should be `/data/hermes/voice_cache`.

If you are running a custom container, set these environment variables explicitly:

```bash
HOME=/data/hermes
HERMES_HOME=/data/hermes
HERMES_VOICE_CACHE=/data/hermes/voice_cache
```

### Port `7860` is already in use

Only one process in the container or host can bind `0.0.0.0:7860`. If the HA WebSocket receiver logs `address already in use`, check whether another Hermes process or an old container is already listening on that port, then stop the duplicate process or move one receiver to a different `HERMES_HA_WS_PORT` and update the Hermes URL in the HA integration accordingly.

### Service call denied

Check:

- The domain is not in the built-in blocked-domain list.
- Your allow-list includes the target entity and service.
- `~/.hermes/ha_audit.log` for the denial reason.

---

## Hermes Agent WebSocket message types

The Home Assistant integration communicates with Hermes over WebSocket. The bundled `voice_stack` plugin implements both message types below (`plugins/voice_stack/ws_receiver.py`), so a normal install needs no extra work. This section documents the contract for debugging and for anyone writing an alternative receiver. A receiver that ignores `assist_query` lets the handshake succeed, but every conversation query then times out after 45 seconds.

### `assist_query` — incoming (Hermes Agent receives)

The HA integration sends this when a user speaks or types to the Assist pipeline with Hermes selected as the conversation agent:

```json
{
  "type": "assist_query",
  "text": "What's the temperature in the living room?",
  "conversation_id": "01JQABCDEFGH0000000000000000",
  "language": "en"
}
```

| Field | Type | Description |
|---|---|---|
| `type` | `string` | Always `"assist_query"`. |
| `text` | `string` | The user's input text from the Assist pipeline. |
| `conversation_id` | `string` | HA-generated ID scoped to a conversation turn. Echo it back unchanged on the response. |
| `language` | `string` | Language code from the Assist pipeline (e.g. `"en"`). |
| `device_id` | `string`, optional | Sent only for requests from the configured voice panel (see [Page 3](#page-3--voice-panel-control-optional-off-by-default)). |
| `panel` | `object`, optional | Sent only with `device_id`. Lists the enabled marker routes and their limits, e.g. `{"routes": {"/light": {"min": 10, "max": 100}}}`. Receivers that don't support panel markers can ignore it. |

### `assist_response` — outgoing (Hermes Agent sends)

After processing the query, the Hermes Agent server must send back this response:

```json
{
  "type": "assist_response",
  "text": "The living room is currently 22°C.",
  "conversation_id": "01JQABCDEFGH0000000000000000",
  "speech": {
    "plain": {
      "speech": "The living room is currently 22°C.",
      "extra_data": null
    }
  }
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `type` | `string` | Yes | Always `"assist_response"`. |
| `text` | `string` | Yes | The response text shown in the Assist UI. |
| `conversation_id` | `string` | Yes | MUST match the `conversation_id` from the request. |
| `speech` | `object` | Yes | HA `AssistResponseType` dict. At minimum, provide `speech.plain.speech` with the spoken text. Set `extra_data` to `null` unless you have structured response data. |
| `response_type` | `string` | No | Explicit response type. Defaults to `"action_done"`. Use `"query_answer"` for informational responses. |

### Conversation state lifecycle

1. HA Assist pipeline receives user input (voice or text).
2. HA sends `assist_query` WebSocket message to Hermes Agent.
3. The `voice_stack` receiver generates a reply with one Hermes LLM completion (`ctx.llm.acomplete`). Hermes tools are not run on this path.
4. The receiver sends `assist_response` with the answer, or a spoken fallback if the handler is unavailable or fails.
5. HA Assist pipeline renders the response in its UI and/or speaks it via TTS.

If no response is received within 45 seconds, the pipeline falls back to an error speech message ("Sorry, Hermes is not responding right now.").

### Implementation reference

The reader task in `custom_components/hermes/__init__.py` routes incoming messages by `type`. When `type == "assist_response"`, the message resolves the pending `asyncio.Future` that `HermesBridge.async_send_conversation_query()` created for that `conversation_id`; `HermesConversationAgent.async_process()` awaits that call. On the Hermes side, `handle_assist_query()` in `plugins/voice_stack/ws_receiver.py` builds the `assist_response`.

### Known limitations on the Hermes side

- A receiver that does not recognise `assist_query` (for example a `voice_stack` plugin from v0.0.10 or older) never sends a response → 45-second timeout.
- If the Hermes Agent sends a response with a mismatched `conversation_id`, the future lookup in the HA integration fails and the response is dropped.
- The conversation agent expects exactly one `assist_response` per `assist_query`. Sending multiple responses for the same `conversation_id` will deliver only the first one.

---

## Known limitations

- The voice stack is usable as engine wrappers and Hermes tools, but room-grade voice satellite UX still needs more work.
- TTS audio delivery to HA media players may need an HTTP/media bridge depending on deployment topology.
- The add-on scaffold may need environment-specific build adjustments before it is suitable as the primary install path for every HA setup.
- The Lovelace action bar is intentionally minimal.
- The HA custom integration and Hermes plugins are released together in one repo for now; future releases may split packaging by install target.
- Assist replies come from a single Hermes LLM completion without tool calls. Hermes answers through Assist, but house commands spoken through Assist need local HA intent handling (or HA's own local command handling) to actually run.


---

## Repository layout

```text
custom_components/hermes/      Home Assistant custom integration
plugins/home_assistant/        Hermes plugin for HA tools and context
plugins/voice_stack/           Hermes plugin for voice pipeline tools
skills/homescript/             Homescript skill for smart-home commands
addon/                         Home Assistant add-on scaffold
tests/                         Mocked unit tests
```

---

## Licence

MIT — see [`LICENSE`](LICENSE).
