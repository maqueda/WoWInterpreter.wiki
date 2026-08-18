Welcome to the WoWInterpreter wiki!
# WoWInterpreter Wiki

Welcome to the official WoWInterpreter documentation.

**WoWInterpreter** is an English ↔ Simplified Chinese communication assistant for **World of Warcraft Classic Era**.

It combines a World of Warcraft addon with a Windows application to translate player communication and display the result in a lightweight overlay.

## Current version

**WoWInterpreter 2.2.0**

Version 2.2.0 introduces the new **KT08 visual transport**, improving reliability across Fullscreen, Windowed mode, window movement, resizing, display-mode changes and fractional UI scaling.

## Quick navigation

### [Installation & Quick Start](Installation-and-Quick-Start)

Download, install and perform your first translation.

### [Troubleshooting](Troubleshooting)

Solutions for common problems and information to include when reporting an issue.

### [How WoWInterpreter Works](How-WoWInterpreter-Works)

An overview of the addon, KT08 transport, Windows Bridge, translation engine and overlay.

## Main features

- English → Simplified Chinese translation.
- Simplified Chinese → English translation.
- Designed for World of Warcraft Classic Era.
- Support for whispers, party, raid, say, yell and normal player communication.
- `/wi <text>` direct translation.
- Recent-message selection with `/wi list` and `/wi last`.
- Manual and automatic translation modes.
- Scrollable translation overlay.
- Fullscreen and Windowed operation.
- Automatic transport relocation after window moves, resizes and display-mode changes.
- Automatic overlay protection during transport acquisition and relocation.
- Windows notification-area controls.
- Self-contained Windows installer.
- No separate Python installation required when using the release installer.

## Basic architecture

```text
WoW chat / /wi
      ↓
WoWInterpreter Addon
      ↓
KT08 visual transport
      ↓
Windows Bridge
      ↓
NLLB translation
      ↓
Scrollable overlay
```

KT08 is the primary transport in WoWInterpreter 2.2.x.

KT07 remains available as a safe legacy fallback for compatibility with older addon versions.

## Getting started

New users should continue with:

➡️ **[Installation & Quick Start](Installation-and-Quick-Start)**

If something does not work:

➡️ **[Troubleshooting](Troubleshooting)**

If you want to understand the architecture:

➡️ **[How WoWInterpreter Works](How-WoWInterpreter-Works)**

## Translation model

WoWInterpreter uses:

`facebook/nllb-200-distilled-600M`

The model is loaded on demand when the translator is started.

The first translation may therefore take longer than subsequent translations.

Translation is performed locally after the model has been obtained.

## Documentation

The Wiki focuses on installation, normal usage, troubleshooting and a high-level explanation of the architecture.

Developers looking for protocol layouts, state machines, testing, fixtures, performance considerations and build instructions should see:

`Documentation/DEVELOPMENT.md`

in the main repository.

## Project status

WoWInterpreter is an independent community project.

It is not affiliated with, endorsed by, or sponsored by Blizzard Entertainment, Meta, Hugging Face, or their affiliates.

World of Warcraft and related marks belong to their respective owners.

## License

The original WoWInterpreter source code is released under the MIT License.

Third-party libraries and the NLLB translation model retain their own licenses.

See `LICENSE` and `THIRD_PARTY_NOTICES.md` in the repository for details.