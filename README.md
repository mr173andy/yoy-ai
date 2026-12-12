<p align="center">
  <img src="assets/icon-512.png" width="110" alt="YOY AI" />
</p>

<h1 align="center">YOY AI</h1>

<p align="center">
  <strong>You Own Your AI.</strong><br/>
  A free, open-source AI agent that works <em>your</em> real computer ‚Äî your browser, your apps, your files ‚Äî not a sandbox in the cloud.
</p>

<p align="center">
  <a href="https://yoyai.io"><img alt="Website" src="https://img.shields.io/badge/website-yoyai.io-0f172a?style=flat-square"></a>
  <a href="https://github.com/yoy-ai/yoyai-app/releases/latest"><img alt="Download" src="https://img.shields.io/badge/download-macOS%20%C2%B7%20Windows-2563eb?style=flat-square"></a>
  <img alt="Licence" src="https://img.shields.io/badge/licence-Apache--2.0-16a34a?style=flat-square">
  <img alt="Price" src="https://img.shields.io/badge/price-free-brightgreen?style=flat-square">
</p>

---

## üëã What is YOY?

**YOY** means **You Own Your AI**.

Most AI agents live in the cloud. YOY lives on **your** computer. It sees your screen, moves your mouse and keyboard, and works inside the sites you are **already logged into** ‚Äî without you ever handing over a password. It remembers you across every conversation, and **you** choose which AI model is behind it.

| | YOY | Typical cloud assistant |
|---|---|---|
| Where it runs | **Your own desktop** | Someone else's server |
| Your logged-in sessions | **Uses them directly** | Cannot reach them |
| Your files & apps | **Real, full control** | Sandbox only |
| Memory | **Local, layered, yours** | Cloud, resets, compacted away |
| Model choice | **Bring your own key ‚Äî 300+ models, 35 providers** | Locked to one model |
| Price | **Free. No subscription, no seat count, no feature gate** | Monthly cap, then upsell |

---

## üñ±Ô∏è It works your real computer

YOY takes control of your actual browser ‚Äî Chrome, Safari or Edge ‚Äî and works inside every website and cloud app you are already signed in to: clicking, typing, filling forms, finishing tasks end to end. It also drives your desktop and the apps on it, right in front of you. You watch it work.

Cloud agents are trapped in a headless sandbox: they can read a page, but they cannot touch your real desktop, your real files, or the session you are actually signed into.

## üß† Memory that actually remembers you

YOY's **DCI Memory Architecture** layers long-term knowledge, daily context, semantic recall and learned lessons into one living memory that keeps learning about you.

- **92.73%** long-term memory accuracy on the LoCoMo benchmark
- No context-compaction amnesia
- Point YOY at your existing folders and documents ‚Äî instantly searchable
- **Export and import anytime.** Memories stay on your machine. Bring memories in from ChatGPT, Claude or Gemini and use them immediately.

## üîë Bring your own key ‚Äî 300+ models, 35 providers

Use your preferred provider and your own key, paying them directly at **wholesale API rates** ‚Äî not the retail markup a chat app charges. Save multiple keys and let YOY follow your preferred order when a route is unavailable.

**No lock-in.** YOY never forces you onto a model, and never proxies your key through YOY servers.

## üõ°Ô∏è Local-first and permission-aware

- Memories, work and data stay **on your computer**
- **No inbound ports** opened
- Grant or revoke any permission at any time
- Keys stored in OS-encrypted storage (macOS Keychain / Windows DPAPI)

## üîå Extensions that add real reach

Gmail, Calendar, Notion, GitHub, Figma, Shopify, Blender, AutoCAD ‚Äî and **170+ official MCP apps**. Tell YOY "install Notion" and it is connected.

## üéôÔ∏è Built-in voices, 60+ languages

Natural voice in the box ‚Äî no setup, no extra apps. Speak to YOY and hear it answer back across 60+ languages.

---

## üîÑ The two update systems

YOY keeps itself current through **two independent systems**, both automatic.

### 1. The AI model registry ‚Äî one source of truth

Every provider, model, capability and price lives in a single published registry ‚Äî **[`yoy-ai/registry`](https://github.com/yoy-ai/registry)** ‚Äî the *only truth* for what YOY can connect to.

- **Registry feed** ‚Äî the model catalogue is published as a versioned production file. YOY reads it, so a new model or a changed endpoint reaches every install without shipping a new app.
- **API key tab** ‚Äî you add and manage your own provider keys per provider, kept in OS-encrypted storage.
- **Specialty tab** ‚Äî routes specialised work (vision, transcription, image, video, music) to the model best suited for it.
- **Internal resolution** ‚Äî when the app asks for a model, the internal layer resolves it against the registry, applies your key order, and falls back cleanly when a route is unavailable.

Because the registry is separate from the app build, the catalogue can be corrected the same day a provider changes something ‚Äî no waiting for a release.

### 2. The release feed ‚Äî the app updates itself

Every build is published to this account's release feeds and signed for its platform.

- **macOS** builds are signed and **notarized by Apple**, published to [`yoy-ai/yoyai-app` releases](https://github.com/yoy-ai/yoyai-app/releases), with a separate update feed for the ZIP channel.
- **Windows** builds are published to their own release feed.
- On launch, YOY **checks the release feed, verifies the signature, and installs in the background**. You can also check manually in **Settings ‚Üí About ‚Üí Check for updates**.
- The check runs **once per session**, so it never nags and never fights itself.

---

## ‚¨áÔ∏è Download

| Platform | Download |
|---|---|
| **macOS** (Apple Silicon & Intel) | **[Latest release](https://github.com/yoy-ai/yoyai-app/releases/latest)** |
| **Windows** | **[Latest release](https://github.com/yoy-ai/yoyai-app-windows/releases/latest)** |

YOY is **free**. There is no subscription, no seat count and no feature gate. You pay only your own AI provider for the tokens you use, at their wholesale rate.

### macOS first launch

YOY is signed and notarized by Apple. On first launch macOS asks for the permissions YOY needs ‚Äî **Accessibility** (mouse & keyboard), **Screen Recording** (to see the screen) and **Microphone** (for voice). Each one is optional and revocable at any time in **System Settings ‚Üí Privacy & Security**.

---

## üß± How it is built

| Layer | What it does |
|---|---|
| **Desktop shell** | Electron app for macOS and Windows ‚Äî tray, windows, permissions, updates |
| **Model registry** | Single published catalogue of providers, models, capabilities and prices |
| **Runtime** | Tool dispatch, browser control (CDP + native), desktop control, app control |
| **Memory** | DCI architecture ‚Äî long-term facts, daily logs, semantic recall, lessons |
| **Creative** | Documents, spreadsheets, charts, diagrams, images, video, music, voice |
| **Extensions** | MCP client plus 170+ packaged app connections |

Source layout, platform build notes and contribution rules live in **[`yoy-ai/yoyai-app`](https://github.com/yoy-ai/yoyai-app)**.

---

## üìö Repositories

| Repository | What it is |
|---|---|
| **[yoyai-app](https://github.com/yoy-ai/yoyai-app)** | The YOY AI Agent ‚Äî macOS & Windows desktop app (Apache-2.0) |
| **[registry](https://github.com/yoy-ai/registry)** | The only-truth AI provider & model registry (production feed) |
| **[yoy-ai](https://github.com/yoy-ai/yoy-ai)** | This page ‚Äî who we are |

---

## ü§ù Community & contributing

YOY is large, fast-moving, and will never be finished. Bug reports, ideas and pull requests are genuinely welcome ‚Äî that is how this gets better.

- üêû **Found a bug?** [Open an issue](https://github.com/yoy-ai/yoyai-app/issues)
- üí¨ **Question or idea?** [Discussions](https://github.com/yoy-ai/yoyai-app/discussions)
- üîß **Want to fix something?** Read [CONTRIBUTING.md](https://github.com/yoy-ai/yoyai-app/blob/main/CONTRIBUTING.md) ‚Äî a one-time [CLA](https://github.com/yoy-ai/yoyai-app/blob/main/CLA.md) is required before your first PR is merged
- üîê **Security issue?** **Do not open a public issue** ‚Äî email **security@yoyai.io**

---

## üìÑ Licence

The source code is licensed under the **Apache License 2.0**. You may use, modify and redistribute it, including commercially, as long as the notices stay intact.

**The YOY name and logo are not covered by the code licence.** See [TRADEMARK.md](https://github.com/yoy-ai/yoyai-app/blob/main/TRADEMARK.md).

`Copyright 2026 YOY AI Limited.`

---

<p align="center">
  <strong>YOY ‚Äî You Own Your AI.</strong><br/>
  <a href="https://yoyai.io">yoyai.io</a>
</p>
