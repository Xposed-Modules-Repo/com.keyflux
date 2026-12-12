# KeyFlux

An LSPosed/Xposed module for customizing Google Keyboard (Gboard).

KeyFlux exposes selected hidden and experimental Gboard feature flags, expands clipboard history and retention, adds privacy and typing tools, and injects its settings into Gboard's own settings screen.

**Source code:** [https://github.com/NawafCode/KeyFlux](https://github.com/NawafCode/KeyFlux)

## Features

- **Feature flags** — toggles for selected Gboard flags: Smart Compose / inline suggestions, grammar checker, multilingual typing, floating & split keyboard, Emoji Kitchen, proactive Emoji Kitchen, access-point redesign, metered downloads, TFLite engine, and the fast-access bar. On first load of each build, KeyFlux runs one cached DexKit scan and disables any toggle whose flags are missing.
- **Privacy & offline** — disable personalized learning (`IME_FLAG_NO_PERSONALIZED_LEARNING`), privacy & analytics flags, Clearcut telemetry blocking, and Airplane Mode (blocks `URL`, `Socket`, `SocketChannel`, and Cronet traffic inside Gboard).
- **Clipboard & paste** — configurable history size (1–1000) and retention (`0` days = forever), clipboard protection against passwords/OTPs/cards (including `SemClipboardManager` on Samsung ROMs), and a paste sanitizer that strips tracking links, shortens Amazon URLs, and cleans extra whitespace.
- **Typing tools** — `.date`, `;dt`, `;dtt`, `;time`, `;clip`, and custom `;name` macros via the Macro Manager, `;undo`/`;redo`, and Per-App Profiles with live per-app toggles and flag overrides.
- **AMOLED theme** — deepens Gboard's dark surface colors (including `ColorStateList` selectors) to pure black in dark mode.
- **Settings & diagnostics** — injected under dedicated `KeyFlux` and `AI & Experimental Features` headers with a Feature Status report, supported versions list, and in-app update check (skipped in Airplane Mode).

## What KeyFlux does NOT do

- No AI assistant.
- No preference encryption — settings are stored as plain text in the module's SharedPreferences inside Gboard.
- Clipboard protection covers Gboard only; other apps reading the system clipboard directly are outside Gboard's process.
- "Disable personalized learning" sets `IME_FLAG_NO_PERSONALIZED_LEARNING` rather than a full incognito session, and Gboard disables voice typing while it is active (use Per-App Profiles for sensitive apps).

## Compatibility

| Component | Notes |
|---|---|
| Target app | Google Gboard (`com.google.android.inputmethod.latin`) |
| Hook frameworks | [Vector](https://github.com/NawafCode/Vector) recommended; LSPosed-compatible frameworks may work with varying behavior |
| Architecture | `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` |
| Android | 5.1 (API 22) and newer; LSPosed itself needs 8.1+ |
| Gboard | Measured on `18.8.3.1022711984`; other versions use live DexKit scanning |

Some flags are controlled remotely by Google and may not activate even when forced locally.

## Installation

1. Install an LSPosed-compatible hook framework on a rooted device.
2. Download the latest KeyFlux APK from the release below.
3. Install the APK and enable KeyFlux in your hook manager.
4. Select **Gboard** in the module scope.
5. Force stop Gboard, then open Gboard settings and configure **KeyFlux**.

## License

MIT
