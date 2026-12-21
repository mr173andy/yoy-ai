# YOY AI — **You Own Your AI**

### A free, open-source AI agent that actually runs your computer.

Not a chatbot. Not a search box. YOY lives on your machine — it clicks, types, browses,
controls your apps, builds real documents, and **finishes the job** while you do something else.

**Speaks 23 languages. Runs on macOS & Windows. Yours — not a subscription.**

[![Website](https://img.shields.io/badge/Website-yoyai.io-1a1a1a?style=for-the-badge)](https://yoyai.io)
[![Download](https://img.shields.io/badge/Download-Latest%20Release-2ea44f?style=for-the-badge)](https://github.com/yoy-ai/yoyai-app/releases/latest)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue?style=for-the-badge)](https://github.com/yoy-ai/yoyai-app/blob/main/LICENSE)
[![Platforms](https://img.shields.io/badge/macOS%20%7C%20Windows-Cross--platform-lightgrey?style=for-the-badge)](#-download)

---

## ⚡ What YOY is, in 15 seconds

Ask ChatGPT to file your invoices and it writes you a *guide*.
Ask YOY and it **opens your accounting app, finds the invoices, files them, and tells you it's done.**

That single difference — **from *telling* to *doing*** — is the whole product.

| | Typical AI assistant | **YOY** |
|---|---|---|
| Where it works | A chat window | **Your actual desktop** |
| Can it click a button? | No | **Yes** — real mouse, real keyboard |
| Can it use your apps? | No | **Yes** — Excel, VS Code, Figma, Slack, anything installed |
| Can it use your logged-in browser? | No | **Yes** — your sessions, your accounts |
| Does it finish long jobs? | No | **Yes** — runs tasks to completion, reports back |
| Works while you sleep? | No | **Yes** — scheduled tasks run unattended |
| Is it free and open source? | No | **Yes** — Apache-2.0, read every line |

---

## 🌍 Why this exists

**A handful of companies are trying to own the future of intelligence.**

Every big AI agent today sits behind someone else's cloud, someone else's price, someone
else's rules — and someone else's decision about which countries and which languages are
worth serving.

**We think that is the wrong direction for the world.**

We are a **small team** with a simple, stubborn idea:

> *A powerful AI agent should be something anyone on Earth can own.*
> *Not rent. Not be priced out of. Not have to ask permission for.*

So we built it that way:

- **Free.** Not a trial. Not a tier. Free.
- **Open source (Apache-2.0).** Read every line. Audit it. Fork it. Build on it.
- **Bring your own model key (BYOK).** Pay whoever you want, or run a local model. We don't take a cut of your intelligence.
- **Yours on disk.** Your memory, your files, your data — on your machine, not in a rented database.
- **23 languages, on day one.** English, 繁體中文, 简体中文, 日本語, 한국어, हिन्दी, العربية, Español, Français, Deutsch, Português, Русский, ไทย, Tiếng Việt, Türkçe, Українська, Bahasa Indonesia, Bahasa Melayu, Italiano, Nederlands, Polski, Filipino — and more coming.
- **Every country, not three of them.**

Technology this important should not be a monopoly. It should be **infrastructure** —
something people stand on, not something they report to.

---

## 🛠️ What YOY can do

Start simple. Go as deep as you need.

### 🖥️ Desktop automation — *it moves the mouse, not just the chat*

YOY controls your real computer: reads the screen, finds the right button, clicks it, types
into the right field, and verifies the result.

*Use it for:* filling the same form 40 times · renaming 300 files by one rule · driving a
legacy app that has no API.

*Why it works when others don't:* YOY reads the **accessibility tree first** (fast, exact,
no pixel guessing) and only falls back to vision when an app genuinely has no structured UI
— canvas apps, games, custom renderers.

### 🌐 Browser automation — *your logins, your tabs, your real browser*

YOY drives the browser you are **already signed into**. No sandbox. No re-login. No
"please authenticate again."

*Use it for:* data behind SSO · supplier forms · order status across five sites · batch
statement downloads.

*The detail that matters:* YOY checks **which** browser and **which** account it is acting
as *before* touching anything. Signed in personally but the task needs the company account?
It stops and tells you — it does not silently act as the wrong identity.

### 🧩 App control — *any app installed on your machine*

Excel, PowerPoint, Word, VS Code, Figma, Blender, LibreOffice, Final Cut, Numbers, Keynote —
YOY discovers what's installed and drives it through its **native** interface.

### 📄 Documents that look like a professional made them

Real `.docx`, `.xlsx`, `.pptx`, `.pdf` — tables, charts, diagrams, real photographs,
consistent typography, a design template. Not a wall of text dumped into a file.

### 🎬 Media, voice & vision

Generate images · edit video · **understand** video (YOY watches it: hears the audio *and*
sees the keyframes) · read a screenshot · transcribe audio · speak back.

### 🧠 What makes it hold together

Most agents are impressive on turn one and useless by turn twenty. YOY keeps working
context built in:

| System | What it actually does for you |
|---|---|
| **DCI Memory** | Layered long-term memory that survives context compaction — facts, daily context, semantic recall, learned lessons. |
| **Knowledge Base** | Drop in your files (PDFs, docs, notes) — hybrid keyword + semantic search feeds the right pages back to the model. |
| **Topics & Steering** | Long projects stay organised. You can steer mid-flight without restarting. |
| **Scheduler** | "Every Monday at 9am, check the pipeline and brief me." It runs without you. |
| **Dedup guard** | Stops the agent from generating the same report five times because it forgot it already did. |
| **Code Intelligence** | Reads and edits real codebases — impact analysis, tests, lint, git — not just single files. |
| **Extensions / Skills** | Pluggable capability packs. Add specialist skills without touching the core. |

### 🌐 Speaks your language

**23 languages built in** — interface, memory, documents and agent output:

> English · 繁體中文(香港) · 繁體中文(台灣) · 简体中文 · 日本語 · 한국어 · हिन्दी · العربية ·
> Español · Français · Deutsch · Italiano · Nederlands · Polski · Português · Русский ·
> Українська · Türkçe · ไทย · Tiếng Việt · Bahasa Indonesia · Bahasa Melayu · Filipino

A good AI agent should not require you to speak English to use it.

**Website in your language** — the yoyai.io site is localised into 23 languages:

| | |
|---|---|
| [English](https://yoyai.io/) | [繁體中文（香港）](https://yoyai.io/zh-hant/) |
| [繁體中文（台灣）](https://yoyai.io/zh-tw/) | [简体中文](https://yoyai.io/zh-hans/) |
| [日本語](https://yoyai.io/ja/) | [한국어](https://yoyai.io/ko/) |
| [हिन्दी](https://yoyai.io/hi/) | [العربية](https://yoyai.io/ar/) |
| [Español](https://yoyai.io/es/) | [Français](https://yoyai.io/fr/) |
| [Deutsch](https://yoyai.io/de/) | [Italiano](https://yoyai.io/it/) |
| [Português (Brasil)](https://yoyai.io/pt/) | [Русский](https://yoyai.io/ru/) |
| [Українська](https://yoyai.io/uk/) | [Türkçe](https://yoyai.io/tr/) |
| [ไทย](https://yoyai.io/th/) | [Tiếng Việt](https://yoyai.io/vi/) |
| [Bahasa Indonesia](https://yoyai.io/id/) | [Bahasa Melayu](https://yoyai.io/ms/) |
| [Polski](https://yoyai.io/pl/) | [Nederlands](https://yoyai.io/nl/) |
| [Filipino](https://yoyai.io/fil/) |  |

Each localised page speaks that market's language — including the product name,
pricing, download instructions and FAQ — so people can read about YOY in their own language.


---

## 🔒 Security & privacy posture

YOY runs **on your machine**, with **your** credentials. Your data is not shipped to a
third-party automation cloud.

- **Local-first execution** — the work happens where the files are.
- **Explicit gates** before destructive or commercial actions (delete, buy, pay, send).
- **Identity verification** before acting as you on a site.
- **No silent side effects** — you are told what it is about to do when it is irreversible.
- **BYOK** — bring your own AI provider keys. You control the model, and the bill.

---

## 📥 Download

| Platform | File | Notes |
|---|---|---|
| **macOS (Apple Silicon)** | `YOY-AI-<version>-arm64.dmg` | Signed & notarized (Apple Developer ID) |
| **macOS (Intel)** | `YOY-AI-<version>.dmg` | Signed & notarized (Apple Developer ID) |
| **Windows** | `YOY-AI-Setup-<version>.exe` | Installer available — code signing in progress, so SmartScreen may ask once ("More info → Run anyway") |

Grab the latest from the [**releases page**](https://github.com/yoy-ai/yoyai-app/releases/latest)
or from **[yoyai.io](https://yoyai.io)**.

**macOS first launch:** notarized by Apple — Gatekeeper opens it without the "unidentified
developer" warning. If you still see a prompt: right-click → Open.

### First five minutes

1. **Open YOY.** It asks for an AI provider — use your own key (BYOK) or a hosted option.
2. **Ask it to do one small real thing.** Not a question — an *action*. *"Open my browser, go to my bank, tell me my balance."*
3. **Watch it work.** You'll see it read the screen, act, and verify.
4. **Then give it something you've been putting off.** That's where it earns its place.

### System requirements

- **macOS** 12 (Monterey) or later · Apple Silicon or Intel
- **Windows** 10 (21H2) or later · x64
- **Disk** ~1 GB free (plus space for your own work)
- **AI provider** — your own API key (OpenAI, Anthropic, DeepSeek, Z.ai, local models, others)

---

## 📂 Where things live

| Repo | What it is |
|---|---|
| **[yoyai-app](https://github.com/yoy-ai/yoyai-app)** | The app — full source code, issues, discussions, releases |
| **[registry](https://github.com/yoy-ai/registry)** | Live model registry the app reads weekly (open data) |
| **yoy-ai** (this repo) | Profile README only — no source code here |

---

## 🔓 Open source

**Apache License 2.0** — permissive, patent-safe, business-friendly. You may use, modify
and distribute YOY, including commercially. If you modify it, keep the notice. That's it.

**Contributor License Agreement (CLA).** We ask contributors to sign a lightweight CLA
before a pull request is merged. You keep your copyright; you grant the project the rights
it needs to ship your contribution under Apache 2.0 now and in future versions.

**Trademark.** The **YOY AI** name, wordmark and logo are trademarks of YOY AI Limited.
Apache 2.0 grants rights to the *code*, not to our brand. Fork and build freely — just
don't ship under our name in a way that implies it's official.
Full policy: [`TRADEMARK.md`](https://github.com/yoy-ai/yoyai-app/blob/main/TRADEMARK.md)

---

## 🤝 Contributing

**We actively want contributors — and we mean it.** Bug reports, fixes, features, docs,
translations, accessibility mappings — all welcome. You don't need permission to care about
this project.

```bash
# Fork, then:
git clone https://github.com/<you>/yoyai-app.git
cd yoyai-app
# follow CONTRIBUTING.md for setup
```

**Before you open a PR:**
- Read [`CONTRIBUTING.md`](https://github.com/yoy-ai/yoyai-app/blob/main/CONTRIBUTING.md) — branch naming, commit style, test commands.
- Run the test suite for the area you touched.
- One logical change per PR. Small PRs get reviewed fast.
- Sign the CLA (a bot prompts you on your first PR).

**Good first contributions:** documentation gaps · platform-specific quirks (a Windows app
that misbehaves) · accessibility-tree mappings for a popular app · **translations** ·
model registry entries.

**Reporting a bug:** use the issue template and include your OS, YOY version, and what you
asked it to do. The more concrete, the faster it's fixed.

**Ideas and questions:** open a [discussion](https://github.com/yoy-ai/yoyai-app/discussions).

---

## 📣 Releases

Every release ships with notes describing what changed, what was fixed, and what to know
before upgrading. See the [releases page](https://github.com/yoy-ai/yoyai-app/releases).

**Auto-update:** YOY checks on launch and can install updates silently. You can also update
manually from the app menu.

---

## 🗺️ Roadmap

- **Deep app coverage** — richer native mappings for the top desktop apps
- **More languages** — community translations welcome
- **Multi-agent teams** — several specialists working one problem in parallel
- **Sharper local models** — smaller, faster on-device inference

---

## 💬 Contact

| | |
|---|---|
| **Email** | [info@yoyai.io](mailto:info@yoyai.io) |
| **Website** | [yoyai.io](https://yoyai.io) |
| **Bugs / features** | [Issues](https://github.com/yoy-ai/yoyai-app/issues) |
| **Questions / ideas** | [Discussions](https://github.com/yoy-ai/yoyai-app/discussions) |

---

<p align="center">
  <b>You Own Your AI.</b><br/>
  <sub>Built by a small team that thinks everyone on Earth deserves a real one.</sub>
</p>
