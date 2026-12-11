# KeyFlux

An advanced LSPosed/Xposed module to customize Google Keyboard (Gboard).

KeyFlux exposes selected hidden and experimental Gboard feature flags, improves clipboard retention and privacy, and injects its own settings into Gboard's native settings screen when the installed version supports it.

🔗 **Source code:** [https://github.com/NawafCode/KeyFlux](https://github.com/NawafCode/KeyFlux)

## Features

- **Feature flags** — toggles for selected Gboard flags: smart compose / inline suggestions, grammar checker, multilingual typing, floating & split keyboard, Emoji Kitchen, access-point redesign, metered downloads, TFLite engine, and the fast-access bar. At load time KeyFlux scans the installed Gboard and disables any toggle whose flags are missing from that version.
- **Privacy** — disable personalized learning (`IME_FLAG_NO_PERSONALIZED_LEARNING`), block telemetry and analytics, drop clearcut usage events, and keep the keyboard offline (airplane mode).
- **Clipboard** — configurable history size and retention (0 days = forever), sensitive-clip protection so passwords and OTPs are never stored, and a paste sanitizer that strips tracking parameters from links.
- **AMOLED theme** — deepens Gboard's dark surface colors to pure black.
- **Settings integration** — KeyFlux options are injected into Gboard's own settings, anchored near their related sections, with a status row showing what actually loaded and an in-app update check.
- **Text input** — `.date` shortcut, `;time`/`;dt`/`;dtt`/`;clip` macros, `;undo`/`;redo`, and per-app profiles.

## What KeyFlux does NOT do

- No AI assistant.
- No encryption — preferences are stored as plaintext in the module's own SharedPreferences.
- It does not force a real incognito session in Gboard; "Disable personalized learning" reflects exactly what `IME_FLAG_NO_PERSONALIZED_LEARNING` does.

## Compatibility

| Component | Notes |
|---|---|
| Target apps | Google Gboard (`com.google.android.inputmethod.latin`), Samsung Keyboard (`com.samsung.android.honeyboard`) |
| Hook frameworks | [Vector](https://github.com/NawafCode/Vector) recommended; LSPosed-compatible frameworks may work with varying behavior |
| Architecture | `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` |
| Android | 5.1 (API 22) and newer; LSPosed itself needs 8.1+ |

Some flags are controlled remotely by Google and may not activate even when forced on. On Samsung Keyboard only clipboard, AMOLED, privacy and the macros apply — the flag toggles disable themselves there.

## Installation

1. Install an LSPosed-compatible hook framework on a rooted device.
2. Download the latest KeyFlux APK from the release below.
3. Install the APK and enable the module in your hook manager.
4. Select **Gboard** as the module scope.
5. Force stop Gboard, then configure KeyFlux from Gboard's settings.

## License

MIT
