# rocky.ai — a local AI companion for Obsidian (Windows)

Rocky lives inside your Obsidian vault and runs on **your own GPU** through LM Studio or Ollama. It can also drive **FL Studio** and comes with its own synth, **RockySynth** (VST3, 400 presets).

**[Get rocky.ai →](https://rocky-studio.netlify.app/)** · $39 one-time · no subscription

> This repo is the public page and bug tracker for rocky.ai. The plugin itself is a paid download from the link above. No source code is published here.

![Rocky chat next to a note](screenshots/chat.png)

## What it does

- **Chats and acts in your vault:** 150+ tools for notes, search, the browser and your PC. Ask in plain words.
- **Runs locally:** LM Studio, Ollama or llama.cpp on your own GPU. Cloud keys (OpenAI, Anthropic, Gemini, OpenRouter) work too if you prefer.
- **Makes beats in FL Studio:** type "make a chill 93 bpm beat" and Rocky builds it in FL through a MIDI bridge.
- **RockySynth VST3:** wavetable + 808 engine, 400 presets across 16 genres.
- **Live Home dashboard:** clock, CPU/RAM, model speed, activity log.
- **24 themes** that restyle the whole vault.
- **Galaxy graph:** your notes as a 3D galaxy. Click a star to open the note.
- **Expressive faces** that react as Rocky works.

| Home dashboard | Galaxy graph |
|---|---|
| ![Home dashboard](screenshots/home-hud.png) | ![Galaxy graph](screenshots/galaxy.png) |

| Starship view | 24 themes |
|---|---|
| ![Starship view](screenshots/starship.png) | ![24 themes](screenshots/themes.png) |

## Requirements

- **Windows 10 or 11 (64-bit).** macOS is not supported yet.
- **Obsidian** desktop 1.6+ with community plugins on (plus the free Dataview and Homepage plugins for the Home dashboard).
- **An AI model:** LM Studio or Ollama (free; a GPU with 8 GB+ VRAM is recommended), or your own cloud API key.
- **For music (optional):** FL Studio 21+ and the free loopMIDI. Without FL Studio, the installer skips the music parts.

## Honest notes

- **No telemetry.** Rocky only talks to the AI model you pick, web search when you ask, and a one-time licence check. If you're offline, it keeps working.
- **Windows SmartScreen** may warn on first run because the installer isn't signed yet. Click *More info → Run anyway*.
- Small local models sometimes get tool calls wrong. Bigger models (and more context) work better.
- 14-day refunds through the store if it doesn't work on your PC.

## Help and bug reports

Open an issue in the **Issues** tab. Please include:
- your Windows version and GPU
- your AI model (name and size)
- what you asked Rocky, and what happened

Don't post your licence key or API keys in an issue.

---
Works with Obsidian and FL Studio. Not affiliated with Obsidian or Image-Line.
