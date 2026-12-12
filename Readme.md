<div align="center">

# Whisper by Remskill

### Hold a key. Talk. It's typed where your cursor is.

**Voice typing for Windows and Mac, in any app. Speech runs on your computer; the AI that tidies your words is your own.**

[![Latest version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fwhisper.remskill.com%2Fapi%2Freleases%2Flatest&query=%24.version&prefix=v&label=Latest&style=for-the-badge&color=2ea44f)](https://whisper.remskill.com/download)
[![Platform](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS%20Apple%20Silicon-lightgrey?style=for-the-badge)]()
[![Built with Tauri](https://img.shields.io/badge/Built%20with-Tauri%20v2-24C8DB?style=for-the-badge&logo=tauri&logoColor=white)](https://tauri.app/)
[![Try it](https://img.shields.io/badge/7%20days%20free-no%20card-2ea44f?style=for-the-badge)](https://whisper.remskill.com/pricing)

[![Download for Windows](https://img.shields.io/badge/Download%20for-Windows-0078D6?style=for-the-badge&logo=windows&logoColor=white)](https://whisper-releases.remskill.com/latest/Whisper-by-Remskill-setup.exe)
[![Download for macOS](https://img.shields.io/badge/Download%20for-macOS%20Apple%20Silicon-111111?style=for-the-badge&logo=apple&logoColor=white)](https://whisper-releases.remskill.com/latest/Whisper-by-Remskill-mac.dmg)

[Website](https://whisper.remskill.com) · [Docs](https://whisper.remskill.com/docs) · [Pricing](https://whisper.remskill.com/pricing) · [Watch the 2-minute film](https://www.youtube.com/watch?v=iTZDqUdEG2U) · [Report a bug](https://github.com/Remskill/whisper/issues/new/choose)

</div>

---

Hold **Ctrl+Space** (Mac: **Cmd+Option**), talk, let go. Your words are typed at the cursor in any app: Word, Gmail, Slack, VS Code, Notion, the terminal, your browser.

## Issues, bugs, feature requests

**File anything here:** [github.com/Remskill/whisper/issues](https://github.com/Remskill/whisper/issues)

This repo is the public bug tracker and download page for the Whisper desktop app. The source code is private.

For billing or account questions, email [whisper@remskill.com](mailto:whisper@remskill.com).

---

## What it does

- **Dictate in any app.** One hotkey, any text box.
- **Ears: speech to text.** Local models run on your computer and work offline: NVIDIA Parakeet (the default), Whisper Large v3 Turbo and others. Or OpenAI in the cloud, with your ChatGPT plan or an API key.
- **Brain: the AI that tidies and answers.** You connect the one you already have: your ChatGPT plan (through Codex), Claude Code, Gemini, OpenRouter, Ollama, or any local OpenAI-style server.
- **Ask.** Hold **Ctrl+Shift+Space** (Mac: **Cmd+Option+Shift**) and ask a question, about something current (it checks the web) or about what's on your screen. The answer is typed at your cursor.
- **Skills.** Select text and press **Ctrl+1** to **Ctrl+9** (Mac: **Cmd**) to rewrite it in your style: official, friendly, casual, or your own.
- **Dictionary.** Fix a misheard name once and it's right from then on.
- **History.** Everything you dictated, kept on your computer.

---

## Pricing

- **7 days free** for every new account. No card needed.
- Then **$12 a month** or **$100 a year**. One plan, everything included.
- One account works on up to 3 computers.
- Team plans for 5, 10 and 20 people.

[Current pricing →](https://whisper.remskill.com/pricing)

---

## Privacy, exactly

| What | Where it goes |
|---|---|
| Your voice, with **Local** speech recognition | Nowhere. It stays on your computer |
| Your voice, with **Cloud** | OpenAI |
| Your text, when the Brain tidies or answers | The Brain you chose. With Ollama it stays on your computer |
| Your screen | The Brain, only when you ask with Ctrl+Shift+Space |
| History and API keys | Stay on your computer |
| Dictionary | Your Whisper account |

Whisper also receives which pages and buttons are used, how many words you dictated, and crash reports with your account email. Never what you say.

[Privacy policy →](https://whisper.remskill.com/privacy)

---

## Platforms

| Platform | Status | Hotkey | Installer |
|---|---|---|---|
| **Windows 10/11** (x64) | Supported | Ctrl+Space | `.exe` |
| **macOS** (Apple Silicon) | Supported | Cmd+Option | `.dmg` |
| macOS (Intel) | Not built | — | — |
| Linux | Not supported | — | — |

The app updates itself: releases are signed and checked against a per-platform manifest.

---

## Built with Tauri v2 💜

Whisper by Remskill is a **native desktop app built with [Tauri v2](https://tauri.app/)**.

Tauri is the backbone of this product. Instead of shipping a heavyweight Electron bundle, Tauri v2 gives us a **Rust core behind the system webview** — which is exactly why Whisper installs small, starts fast, runs offline with local speech recognition, and stays light on memory. Our entire local transcription pipeline runs **in-process in Rust** through Tauri's command and plugin system, and the features that make the app feel native lean directly on Tauri v2:

- **Global hotkey** (push-to-talk from anywhere) — Tauri global-shortcut plugin
- **Paste-at-cursor** in any app — Tauri clipboard + OS integration
- **Recording overlay** as a separate always-on-top window — Tauri multi-window
- **Auto-updates** against a signed per-platform manifest — Tauri updater
- **Single-instance, deep links, system tray** — Tauri core + plugins
- **Secure IPC** between the React UI and the Rust backend — Tauri commands

**A huge thank-you to the [Tauri](https://tauri.app/) team and the entire community.** 🙏 Tauri v2 is a genuinely outstanding framework — secure by default, beautifully documented, and a joy to build on. The performance, the tiny installer, and the security model we're able to offer our users are a direct result of the work the Tauri maintainers and contributors pour into the project. We're proud to be part of the ecosystem and grateful for everything you build. 💜

### Full stack

- [**Tauri v2**](https://tauri.app/) — Rust core + system webview: tiny secure installer, global hotkey, clipboard, multi-window, auto-updater
- [transcribe.cpp](https://crates.io/crates/transcribe-cpp) on ggml — local Whisper, Parakeet and other speech models, no Python
- [React](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/) — the in-app UI
- [OpenAI](https://platform.openai.com/) — optional cloud speech recognition
- The Brain: ChatGPT (via Codex), Claude Code, Gemini, OpenRouter, [Ollama](https://ollama.com/) or any local OpenAI-style server
- [Supabase](https://supabase.com/) — auth, account, device registration

The marketing site, account portal, and billing API are a separate Next.js app deployed at [whisper.remskill.com](https://whisper.remskill.com).

---

## Support

- **Bugs / feature requests:** [github.com/Remskill/whisper/issues](https://github.com/Remskill/whisper/issues)
- **Billing, account, sales:** [whisper@remskill.com](mailto:whisper@remskill.com)
- **Live chat:** [whisper.remskill.com/contact](https://whisper.remskill.com/contact)
- **Security disclosures:** [security@whisper.remskill.com](mailto:security@whisper.remskill.com)
- **FAQ:** [whisper.remskill.com/faq](https://whisper.remskill.com/faq)

---

## License

Proprietary software. All rights reserved. See [Terms of Service](https://whisper.remskill.com/terms).

This repository contains the public README and release artifacts only. The desktop app source and the marketing site source live in private repositories.

---

<div align="center">

**[Download Whisper by Remskill](https://whisper.remskill.com/download)** — voice and web answers, at the cursor, in any app.

Made by [Remskill](https://remskill.com)

</div>
