# 🐱 CopyCat

**Your clipboard, supercharged.**

CopyCat upgrades your clipboard from a single slot to a 10-slot persistent memory system. Save any selection into a numbered slot with a keyboard shortcut, then instantly paste from any slot — without switching windows or losing context.

---

## The Problem

The clipboard hasn't meaningfully evolved in 30 years — it's a single slot. Copy something new and the last thing is gone.

For power users copy-pasting code, snippets, addresses, or boilerplate across dozens of windows, this creates **thousands of invisible micro-interruptions every day**. The productivity tax is real; it's just never been measured.

Copy. Switch. Paste. Switch back. Copy the next thing. Switch again. Hundreds of times a day, and nobody thinks to question it.

CopyCat started as a personal frustration — deep in a coding session, constantly switching between a doc, a terminal, and an editor, losing the previous copy every time. The solution was obvious: **numbered slots with keyboard shortcuts**. No mouse. No menus. Just muscle memory.

---

## The Solution

CopyCat gives you **10 numbered clipboard slots** accessible entirely through keyboard shortcuts. A minimal HUD floats at the bottom-right of your screen, showing what's stored. Works on Mac and Windows.

### Workflow

1. **Copy text normally** (⌘C / Ctrl+C) in any app
2. **Save to a slot** — press ⌘⇧+1 (Mac) or Ctrl+Shift+1 (Windows)
3. **Recall from a slot** — press ⌘⌥+1 (Mac) or Ctrl+Alt+1 (Windows)
4. **Paste normally** (⌘V / Ctrl+V)

### Keyboard Shortcuts

| Action | macOS | Windows |
|--------|-------|---------|
| Save to slot N | ⌘+⇧+N | Ctrl+Shift+N |
| Recall slot N | ⌘+⌥+N | Ctrl+Alt+N |
| Toggle HUD | ⌘+⌥+⌃+Space | Ctrl+Alt+Space |

Slot numbers 1–9 map to slots 1–9. Key 0 maps to slot 10.

---

## How to Get It

| Platform | Status |
|----------|--------|
| Desktop (Mac & Windows) | ✅ Available |
| iOS | 🔜 Coming Soon |
| Android | 🔜 Coming Soon |
| Product Hunt | 🔜 Coming Soon |

---

## Technology Stack

Built with the same architectural thinking used in enterprise systems — chosen for scalability, maintainability, and developer velocity.

### Desktop Shell

| Technology | Role |
|------------|------|
| **Tauri 2** | Cross-platform desktop shell — packages a React UI inside a Rust-powered native app. Runs on Mac and Windows with near-zero memory footprint vs. Electron. |
| **Rust** | Backend logic: clipboard read/write, global shortcut registration, HUD window management, tray icon, and the inactivity timeout timer thread. |

### Frontend

| Technology | Role |
|------------|------|
| **React + TypeScript** | HUD UI layer — renders the numbered slot list inside the Tauri webview. Receives slot-update events over Tauri's event bridge. |
| **Tailwind CSS** | Utility-first styling for the frosted-glass HUD overlay. |
| **Vite** | Lightning-fast dev server and build tooling. |

### System Plugins

| Plugin | Role |
|--------|------|
| **tauri-plugin-global-shortcut** | Registers OS-level keyboard shortcuts that fire even when the app is not focused. Mac: ⌘+⇧+[0-9] / ⌘+⌥+[0-9]. Windows: Ctrl+Shift+[0-9] / Ctrl+Alt+[0-9]. |
| **tauri-plugin-clipboard-manager** | Reads from and writes to the system clipboard on both Mac and Windows. Used after each save/recall shortcut fires. |
| **Tauri Event Bridge** | `slot-update`, `slot-action`, `show-hud`, and `hide-hud` events pass state from Rust to the React HUD in real time — no polling, no REST layer. |

---

## Design Decisions

### Invisible Until You Need It

The entire design philosophy is: **get out of the way.**

The HUD appears only when it's relevant — when you save something or deliberately wake it — and disappears automatically after 3 seconds of inactivity. The persistent wake mode keeps it visible for 5 minutes for power sessions.

| Decision | Rationale |
|----------|-----------|
| **HUD position: bottom-right** | Follows OS notification conventions on both Mac and Windows. Never covers the primary work area. |
| **Slot labels use numbers (1–9, 0)** | Matches keyboard positions — zero cognitive load to learn. |
| **Frosted glass + dark background** | Legible on any desktop wallpaper, never jarring. |
| **Transient mode (3s) vs. Persistent mode (5min)** | Two distinct use patterns served by one shortcut. |
| **Content truncated to 10 chars in HUD** | Enough to recognize what's in each slot, never cluttered. |
| **Transparent, always-on-top, decoration-free window** | Disappears visually when slots are empty. |
| **Tray icon with menu** | Always accessible — Show HUD toggle and Quit option. Never lost. |

---

## Brand

### CopyCat

The cat silhouette on a copy-document icon is a playful visual pun on the product name. The black-and-white execution keeps it professional and icon-friendly at small sizes. The name "CopyCat" is intentionally memorable — a word everyone knows, repurposed to mean something precise.

| Element | Detail |
|---------|--------|
| **Tagline** | "Your clipboard, supercharged." |
| **Typography** | System font — matches the native OS feel on both Mac (San Francisco) and Windows (Segoe UI) |
| **Palette** | Primary Orange · Deep Orange-Red · Soft Peach · Cream Background |

---

## Business Model

| Dimension | Detail |
|-----------|--------|
| **Pricing** | One-time purchase ($9.99) for individuals. Potential team license tier for dev-heavy companies. |
| **Market** | Desktop power users on Mac and Windows: developers, designers, writers, researchers, PMs. Estimated 500M+ knowledge workers globally who copy-paste dozens of times a day. |
| **Moat** | Local-first with zero cloud dependency — no subscription, no data concerns. In a post-privacy-awareness world, that's a trust moat most productivity apps can't claim. |
| **Key Insight** | Every competing clipboard manager (Paste, ClipMenu, Pastebot, Raycast clipboard) is feature-bloated. They try to be a full snippet manager, a history browser, a search tool. CopyCat does **one thing**: numbered slots with instant keyboard access. The simplicity is the product. |

### Key Metrics to Track

- Slots used per session
- Daily shortcut fire count
- Paste-to-copy ratio (measures if users trust the tool)
- Word-of-mouth installs

---

## Privacy

CopyCat stores clipboard content **only in local memory**. No data is transmitted, collected, or stored persistently. Clipboard content is lost when the app is closed. No analytics, no tracking, no third-party services.

The app only reads the clipboard when the user explicitly triggers a save shortcut. It does **not** monitor or record the clipboard in the background.

---

## 🔭 Roadmap: Compute Slots

**From storage utility to workflow abstraction platform.**

The next evolution of CopyCat moves beyond storing text. By integrating a local LLM (Llama 3 or Mistral via Ollama), specific slots become **"Compute Slots"** — programmed with AI transforms that fire the instant you copy. Because the model runs locally, there's zero API cost and zero privacy risk. The transformation happens invisibly in the background before you ever paste.

### Planned Compute Slots

| Slot | Name | Copy In | Paste Out |
|------|------|---------|-----------|
| **7** | The Summarizer | A long article or document | A 3-bullet point summary — ready to paste anywhere |
| **8** | The Formatter | A messy CSV, log dump, or raw data | A clean, markdown-ready table |
| **9** | The Code Optimizer | A block of Python or any code | An optimized version or a full unit test suite |

> 🧠 This turns CopyCat into an **invisible AI layer** that sits between every app on your computer. You never open a browser. You never leave your current window. You just copy — and the right thing comes out the other side.

---

## Store Submission

For a detailed guide on publishing CopyCat to the Mac App Store and Microsoft Store, see the **[Store Submission Guide](./STORE_SUBMISSION_GUIDE.md)**.

---

## License

All rights reserved. © 2026 Kris Greenwald.
