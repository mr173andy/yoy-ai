# YOY AI

**The AI that actually runs your computer.**

Not a chatbot. Not a search box. YOY is an AI agent that lives on your machine — it clicks, types, browses, builds documents, controls your apps, and finishes the job while you do something else.

[Website](https://yoyai.io) · [Download](https://yoyai.io/#download) · [Docs](#-getting-started) · [Contributing](#-contributing)

---

## Why YOY exists

Every AI assistant today stops at the same wall: **it can tell you what to do, but it can't do it.**

Ask ChatGPT to file your invoices and it writes you a guide. Ask YOY and it opens your accounting app, finds the invoices, files them, and sends you the confirmation.

That difference — **from *telling* to *doing*** — is the only thing YOY does. Everything below exists to make that reliable.

### The 30-second pitch

| | Typical AI assistant | **YOY** |
|---|---|---|
| Where it works | A chat window | **Your actual desktop** |
| Can it click a button? | No | **Yes** — real mouse, real keyboard |
| Can it use your apps? | No | **Yes** — Excel, Figma, VS Code, Slack, anything installed |
| Can it use your logged-in browser? | No | **Yes** — your sessions, your accounts |
| Does it finish long jobs? | No | **Yes** — runs tasks to completion, reports back |
| Works while you sleep? | No | **Yes** — NightShift |

---

## What YOY can do

Start simple. Go as deep as you need.

### 🖥️ Desktop automation — *it moves the mouse, not just the chat*

YOY controls your real computer. It reads the screen, finds the right button, clicks it, types into the right field, and verifies the result.

**When you'd use it:** filling the same web form 40 times, renaming 300 files by a rule you can describe in one sentence, clicking through a legacy app that has no API.

**Why it works when others don't:** YOY reads the accessibility tree first (fast, exact, no guessing from pixels), and only falls back to pixel vision when the app genuinely has no structured UI — canvas apps, games, custom renderers.

### 🌐 Browser automation — *your logins, your tabs, your real browser*

YOY drives the browser you're already signed into. No separate sandbox. No re-login. No "please authenticate again."

**When you'd use it:** pulling data from a dashboard behind SSO, submitting a supplier form, checking an order status across five sites, batch-downloading statements.

**The detail that matters:** YOY checks *which* browser and *which* account it's acting as **before** touching anything. If you're signed in as your personal account but the task needs the company one, YOY stops and tells you — it does not silently act as the wrong identity.

### 🧩 App control — *any app installed on your machine*

Excel, PowerPoint, Word, VS Code, Figma, Blender, LibreOffice, Final Cut, Numbers, Keynote — YOY discovers what's installed and drives it through its native interface.

**When you'd use it:** "Add a summary slide to last quarter's deck", "convert these 60 videos", "recolour every layer in this Figma file".

### 📄 Documents that look like a professional made them

Real `.docx`, `.xlsx`, `.pptx`, `.pdf` — with tables, charts, diagrams, real photographs, consistent typography, and a design template. Not a wall of text dumped into a file.

**When you'd use it:** client reports, board packs, proposals, audits — anything you'd be embarrassed to hand over looking rough.

### 🎬 Media, voice, and vision

Generate images. Edit video. Understand what's inside a video (YOY watches it — hears the audio *and* sees the keyframes). Read a screenshot. Transcribe audio. Speak back.

**When you'd use it:** "what does this 40-minute webinar actually say — give me the five decisions", "make me a hero image for this landing page", "read this scanned invoice".

### 🧠 What makes it hold together

Most agents are impressive for one turn and useless by turn twenty. YOY has memory and orchestration built in:

| System | What it actually does for you |
|---|---|
| **AME** — Autonomous Mission Engine | Breaks a big goal into units, runs them in dependency order, survives a crash, resumes where it stopped. You say "get the site launch-ready" — it works the list. |
| **DCI Memory** | Remembers your projects, decisions, preferences, and past mistakes — across sessions, not just this chat. Stops repeating the same failure twice. |
| **NightShift / Daybreak** | You sleep 8 hours, YOY works 8 hours, you wake up to a report of what got done and what needs you. |
| **Topics & Steering** | Long projects stay organised into topics. You can steer mid-flight without restarting. |
| **Scheduler** | "Every Monday at 9am, check the pipeline and brief me." It runs without you. |
| **Dedup guard** | Stops the agent from generating the same report five times because it forgot it already did. |
| **Code Intelligence** | Reads and edits real codebases — impact analysis, tests, lint, git — not just single files. |
| **Extensions / Skills** | Pluggable capability packs. Add specialist skills without touching the core. |

### 🔒 Security posture

YOY runs **on your machine**, with **your** credentials. Your data doesn't get shipped to a third-party automation cloud.

- **Local-first execution** — the work happens where the files are.
- **Explicit gates** before destructive or commercial actions (delete, buy, pay, send).
- **Identity verification** before acting as you on a site.
- **No silent side effects** — you get told what it's about to do when it's irreversible.
- **BYOK** — bring your own AI provider keys. You control the model, and the bill.

---

## Getting started

### Download

| Platform | File | Notes |
|---|---|---|
| **macOS (Apple Silicon)** | `YOY-AI-<version>-arm64.dmg` | Signed & notarized (Developer ID) |
| **macOS (Intel)** | `YOY-AI-<version>.dmg` | Signed & notarized (Developer ID) |
| **Windows** | `YOY-AI-Setup-<version>.exe` | Signed installer |

Grab the latest from the [releases page](../../releases/latest), or from [yoyai.io](https://yoyai.io).

**macOS first launch:** the app is notarized by Apple, so Gatekeeper opens it without the "unidentified developer" warning. If you still see a prompt, right-click → Open.

**Windows first launch:** SmartScreen may ask once for confirmation on a new publisher. Click "More info" → "Run anyway".

### First five minutes

1. **Open YOY.** It asks for an AI provider — use your own key (BYOK), or a hosted option.
2. **Ask it to do one small real thing.** Not a question — an action. *"Open Safari, go to my bank, and tell me my balance."*
3. **Watch it work.** You'll see it read the screen, act, and verify.
4. **Then give it something you've been putting off.** That's where it earns its place.

### System requirements

- **macOS** 12 (Monterey) or later · Apple Silicon or Intel
- **Windows** 10 (21H2) or later · x64
- **Disk** ~1 GB free (plus space for your own work)
- **AI provider** — your own API key (OpenAI, Anthropic, DeepSeek, Z.ai, local models, or others)

---

## Open source

YOY is **open source** — you can read every line, audit it, run it, and build on it.

### Licence

**Apache License 2.0** — permissive, patent-safe, business-friendly.

You may use, modify, and distribute YOY, including commercially. If you modify it, keep the notice. That's it.

### Contributor License Agreement (CLA)

We ask contributors to sign a lightweight CLA before a pull request is merged. This keeps the project's licensing coherent — it does **not** take your work away from you. You keep your copyright; you grant the project the rights it needs to ship your contribution under Apache 2.0 now and in future versions.

### Trademark

The **YOY AI** name, wordmark, and logo are trademarks of YOY AI Limited. Apache 2.0 grants you rights to the *code* — not to our brand. You're very welcome to fork and build; please don't ship it under our name or marks in a way that implies it's official.

Full policy: [`TRADEMARK.md`](TRADEMARK.md).

### What we hold back

Some things stay in the hosted/commercial build and are **not** in this repository:

- Managed cloud AI capacity (you can BYOK instead — the local engine is fully open)
- Our production signing keys and release credentials (obviously)
- Customer data and internal operations tooling

The **engine** — agents, automation, memory, orchestration, desktop and browser control — is open. That's the part that matters.

---

## Contributing

We actively want contributors. Bug reports, fixes, features, docs, translations — all welcome.

```bash
# Fork, then:
git clone https://github.com/<you>/yoy-ai.git
cd yoy-ai
# follow CONTRIBUTING.md for setup
```

**Before you open a PR:**
- Read [`CONTRIBUTING.md`](CONTRIBUTING.md) — branch naming, commit style, test commands.
- Run the test suite for the area you touched.
- One logical change per PR. Small PRs get reviewed fast.
- Sign the CLA (a bot will prompt you on your first PR).

**Good first contributions:** documentation gaps, platform-specific quirks (a Windows app that misbehaves), accessibility-tree mappings for a popular app, translations.

**Reporting a bug:** use the issue template and include your OS, YOY version, and what you asked it to do. The more concrete, the faster it's fixed.

---

## Releases

Every release ships with notes describing what changed, what was fixed, and what to know before upgrading.

| Version | Date | Highlights |
|---|---|---|
| **1.7.1** | 2026-12 | Signed & notarized macOS builds (arm64 + Intel); Windows installer pipeline |
| 1.7.0 | 2026-11 | AME mission engine; NightShift reports |
| 1.6.x | 2026-10 | DCI memory consolidation; code intelligence |

See [CHANGELOG.md](CHANGELOG.md) and the [releases page](../../releases) for full history.

**Auto-update:** YOY checks for updates on launch and can install them silently. You can also update manually from the app menu.

---

## Roadmap

- **Deep app coverage** — richer native mappings for the top 100 desktop apps
- **Multi-agent teams** — several specialists working one problem in parallel
- **Sharper local models** — smaller, faster on-device inference
- **Community skill marketplace** — install capability packs in one click

Priorities are set by real user friction. If something blocks you, open an issue — that's how the list gets reordered.

---

## Who's behind it

**YOY AI Limited** — built by a small team that got tired of AI that talks instead of works.

We ship on macOS and Windows, we use it every day, and we're opening it up because the interesting parts should be inspectable.

---

## Links

- 🌐 **Website** — [yoyai.io](https://yoyai.io)
- ⬇️ **Download** — [yoyai.io/#download](https://yoyai.io/#download)
- 🐛 **Issues** — [github.com/yoy-ai/yoy-ai/issues](../../issues)
- 💬 **Discussions** — [github.com/yoy-ai/yoy-ai/discussions](../../discussions)

---

<sub>YOY AI — the AI that actually runs your computer. Apache-2.0. © YOY AI Limited.</sub>
