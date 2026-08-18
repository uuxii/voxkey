# VoxKey — Your Desktop Voice Input Assistant

> Hold to speak, release to write. No internet, no uploads — your voice stays yours.

Tired of typing? VoxKey lets your voice replace the keyboard. Press and hold a hotkey, speak naturally, release — and the text appears right at your cursor. Emails, forms, code comments… just say it.

And here's the best part: it works **completely offline**. No cloud server eavesdropping on your conversations. No audio traveling to who-knows-where. Everything runs on your machine. Privacy? Sorted.

![VoxKey Dashboard](screenshots/dashboard.png)

> Screenshot: The main dashboard view after launching VoxKey, showing the overall layout and feature navigation.

## What It Can Do

- **Voice-to-Text** — Hold a hotkey, speak, release. Your words appear at the cursor instantly. Typing speed can't keep up with your mouth? Not a problem anymore.

  ![Recording](screenshots/recording.png)

  > Screenshot: The floating indicator while holding the hotkey and recording audio.

- **Real-Time Streaming** — Text appears as you speak. No need to finish your sentence before seeing results. Perfect for long dictation sessions.
- **Knows Who's Talking** — Register your voiceprint, and VoxKey automatically distinguishes between different speakers. Great for shared setups.

  ![Speaker Identification](screenshots/voice-id.png)

  > Screenshot: The speaker management page, showing registered voiceprints and the recording UI.

- **Voice Commands** — Set up a command rule, speak a phrase, and watch programs launch or scripts run. Want to be lazy? Here's your chance.

  ![Voice Commands](screenshots/voice-command.png)

  > Screenshot: The voice command rules page, showing the command list and rule editor.

- **No More Misrecognized Names** — Add hot words and common phrases. Names, jargon, abbreviations — recognition accuracy gets a real boost.

  ![Hot Words](screenshots/hot-words.png)

  > Screenshot: The hot words and common phrases page, showing the word table and editor.

- **Post-Processing** — Recognition results can pass through custom rules before output: auto-replace, reformat, save yourself the second edit.
- **Works Everywhere** — Browser, chat app, code editor — multiple input methods adapt to any window. Text always finds its way in.

## Why VoxKey

- **Fully Offline, Zero Privacy Worries** — Works without internet. Recognition, detection, speaker verification — all local. Not a single byte of your voice leaves your device.
- **GPU Acceleration, Seriously Fast** — Got a GPU? Put it to work. DirectML acceleration makes recognition visibly faster. No GPU? Automatic CPU fallback — still runs smooth.
- **Swap Models Freely** — Built-in model manager. Download what you need, switch when you want, pick your precision. Don't waste space on models you're not using.

  ![Model Manager](screenshots/model-manager.png)

  > Screenshot: The model management page, showing installed models, download progress, and precision options.

- **Tiny Download** — The installer is just 21 MB. VAD models are bundled; speech models download on first use. Takes less time than making coffee.
- **Looks Good, Works Better** — Bilingual interface (Chinese / English), light / dark / custom themes. Tools should be nice to look at too.

  ![Dark Mode](screenshots/dark-mode.png)

  > Screenshot: The dashboard in dark mode, contrasting with the light theme to show theme switching.
- **MCP Protocol Built In** — Bundled MCP service process lets external clients invoke your speech recognition remotely. If you know, you know.

## Supported Models

| Model | Specialty | Languages |
|-------|-----------|-----------|
| SenseVoice | Speech Recognition | Chinese, Cantonese, English, Japanese, Korean |
| Paraformer | Speech Recognition | Chinese |
| Paraformer Streaming | Real-Time Recognition | Chinese |
| FireRedASR2S | Real-Time Recognition | Chinese |
| FSMN-VAD | Voice Activity Detection | — |
| FireRedVAD | Voice Activity Detection | — |
| CAM++ | Speaker Verification | — |
| ERes2NetV2 | Speaker Verification | — |

## Download

Visit the [Releases](../../releases) page to grab the latest installer. Double-click, done.

## Privacy

VoxKey uploads nothing. Your voice, transcripts, and config stay on your device. See [Privacy Policy](../PRIVACY.md).

## License

VoxKey is proprietary software. All rights reserved. Bundled open-source components retain their original licenses. See [LICENSE](../LICENSE) and [THIRD_PARTY_LICENSES.md](../THIRD_PARTY_LICENSES.md).
