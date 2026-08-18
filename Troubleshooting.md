# Troubleshooting

This page covers the most common WoWInterpreter problems and explains what information is useful when reporting a bug.

## Quick checklist

Before investigating further, verify:

1. WoWInterpreter is installed.
2. The **WI** icon is visible in the Windows notification area.
3. **Start translator** has been selected.
4. The WoWInterpreter addon is enabled in World of Warcraft Classic Era.
5. WoW has been restarted after installing or updating the addon.
6. `/wi this is a test` has been tried.
7. The translation model has finished loading.

## The WI icon is not visible

WoWInterpreter runs primarily from the Windows notification area.

Windows may place the **WI** icon inside the hidden-icons menu.

Check the notification-area overflow before assuming that WoWInterpreter failed to start.

If the icon is present, right-click it and select:

**Status**

or:

**Start translator**

as appropriate.

## WoWInterpreter is open but translation is not running

Opening the tray application does not automatically start the translation engine.

Right-click the **WI** notification-area icon and choose:

**Start translator**

WoWInterpreter intentionally keeps the Bridge and NLLB engine stopped until the user explicitly starts them.

## The first translation takes a long time

This can be normal.

WoWInterpreter loads the NLLB translation model on demand.

The diagnostic log should eventually contain:

```text
[BRIDGE] Loading NLLB model: facebook/nllb-200-distilled-600M
[BRIDGE] NLLB ready.
```

The first model load can use significantly more CPU and take longer than normal translation.

Once the model has loaded, subsequent translations should be much faster.

## Nothing happens when I use `/wi`

First verify that the translator is running from the WI tray icon.

Then try:

```text
/wi this is a test
```

If nothing appears, open:

**WI tray icon → Open diagnostic log**

Look for:

- model loading errors;
- transport acquisition failures;
- addon/Bridge version mismatches;
- unexpected Bridge termination.

Also verify that the WoWInterpreter addon is enabled in the Classic Era installation you are actually running.

## The addon is not visible in WoW

Verify that the installer was pointed to the correct:

```text
Interface\AddOns
```

directory.

If you have multiple World of Warcraft installations, there may be several different AddOns directories.

Restart World of Warcraft after installing or updating the addon.

## The visual grid appears but there is no translation

The visual grid is the addon-to-Bridge transport.

Current WoWInterpreter versions normally use **KT08**.

A successful initial acquisition may produce a log entry similar to:

```text
[KT08] Client-relative initial geometry locked
```

If the transport is visible but does not validate, the Bridge may generate diagnostic information describing the stage at which validation failed.

Do not manually resize, crop or edit diagnostic screenshots before attaching them to a bug report.

The original pixels are important for diagnosing transport geometry.

## The overlay disappears temporarily

This can be intentional.

The WoWInterpreter overlay is itself a Windows window.

On some systems, a screen capture can include the overlay even when layered-window exclusion is requested.

If the overlay covered the transport, it could replace transport pixels and make decoding impossible.

For this reason, WoWInterpreter can temporarily suppress the overlay during:

- initial transport acquisition;
- transport relocation after a native window/display change.

The Bridge waits until the UI thread confirms that the overlay is hidden before capturing the protected region.

Once a valid current transport geometry has been acquired, the overlay is positioned safely and restored.

## Problems after moving the WoW window

WoWInterpreter monitors native WoW window/display geometry.

When the WoW window moves, existing absolute transport coordinates may no longer be valid.

WoWInterpreter enters relocation and attempts to acquire the transport relative to the new client area.

During this process:

- the overlay can temporarily disappear;
- the transport may remain pending while no payload is visible;
- the Bridge waits for a valid current-generation frame;
- old relocation results cannot overwrite newer window positions.

Once the new geometry validates, normal translation resumes.

If translation never resumes, collect the diagnostic log and any generated relocation diagnostics.

## Problems after resizing WoW

Resizing can change the physical rasterization of the visual transport.

KT08 derives its geometry from physical pilot markers rather than assuming a fixed integer pixel size.

This is designed to handle fractional rasterization and different horizontal/vertical effective pitches.

If a resize still causes a persistent failure:

1. leave WoW at the failing size;
2. send one test message;
3. wait several seconds;
4. open the diagnostic log;
5. preserve any generated PNG/TXT diagnostic files;
6. report the exact window/display configuration.

## Problems when switching Fullscreen and Windowed

WoWInterpreter 2.2.0 supports transport reacquisition after display-mode changes.

If a problem occurs:

1. leave WoW in the failing display mode;
2. do not repeatedly switch modes;
3. send one test message;
4. wait several seconds;
5. open the diagnostic log;
6. preserve the generated diagnostic files.

Repeatedly changing the window while diagnostics are being collected can make the original failure harder to reproduce.

## The transport is not visible yet

During relocation or initial acquisition, there may temporarily be no active transport frame.

This is not automatically treated as corruption.

WoWInterpreter can remain in a pending state until a later payload becomes visible.

During sensitive relocation states, the overlay may remain suppressed so that a later transport frame can be captured without being physically covered.

## High CPU usage immediately after Start

Model loading can temporarily use considerably more CPU than normal idle operation.

This is expected during NLLB initialization.

After the model has loaded and the application becomes idle, CPU usage should drop substantially.

If you do not want the translation engine running, select:

**WI tray icon → Stop translator**

This stops the Bridge and translation engine.

## High CPU usage while idle

Persistent high CPU usage after initialization is not expected.

When reporting this problem, include several consecutive `[PERF]` and `[CPU]` lines from the diagnostic log.

These lines help identify whether the time is being spent in:

- screen capture;
- transport acquisition;
- relocation;
- decoding;
- model processing;
- another part of the Bridge.

## KT08 acquisition failure

KT08 validates much more than the presence of colored pixels.

The Bridge must establish valid pilot geometry and then validate the complete binary frame.

Depending on the failure, diagnostics may identify stages related to:

- missing pilots;
- inconsistent pilot geometry;
- invalid MAGIC;
- invalid version;
- invalid flags;
- invalid length;
- truncated frame;
- sequence mismatch;
- CRC failure;
- invalid UTF-8.

A failure at one of these stages means WoWInterpreter intentionally rejected the frame instead of emitting potentially corrupted text.

## KT08 and KT07

WoWInterpreter 2.2.x uses **KT08** as the primary transport.

KT07 remains available as a legacy compatibility fallback.

The dispatch policy is intentionally conservative:

```text
KT08 identified
    → validate as KT08

KT08 not identified
    → KT07 fallback may be attempted

KT08 identified but invalid
    → reject
    → do NOT reinterpret as KT07
```

This prevents damaged KT08 data from accidentally being accepted through the legacy KT07 decoder.

## Diagnostic files

Depending on the failure, WoWInterpreter may create diagnostic PNG/TXT files.

These files can contain information about:

- the captured transport pixels;
- acquisition geometry;
- pilot candidates;
- validation stage;
- window/display snapshot;
- relocation generation;
- CRC;
- sequence values;
- UTF-8 validation;
- other transport diagnostics.

They exist to preserve evidence from real failures.

Do not edit the PNG before reporting the issue.

## Diagnostic log

Use:

**WI tray icon → Open diagnostic log**

The log contains information about:

- tray and Bridge lifecycle;
- NLLB loading;
- transport acquisition;
- KT08/KT07 behavior;
- overlay protection;
- window/display changes;
- relocation;
- performance;
- CPU usage;
- failures.

When reporting a problem, include the relevant section beginning before the failure and continuing until after the failure is visible.

## What to include in a bug report

Please include:

- WoWInterpreter version;
- Windows version;
- World of Warcraft Classic Era version if relevant;
- Fullscreen or Windowed mode;
- screen resolution;
- approximate WoW window size if Windowed;
- whether WoW was moved or resized;
- whether the display mode changed;
- whether the problem occurred from startup or during relocation;
- exact steps required to reproduce it;
- relevant `WoWInterpreter.log` lines;
- matching diagnostic PNG/TXT files, if generated.

If the issue only occurs at a particular window size or display configuration, do not change that configuration until the diagnostic files have been collected.

## Reinstalling

If the Windows application appears current but the transport behaves like an older version, verify that the addon was updated too.

Check the Classic Era AddOns directory used by your current installation.

A reinstall can help when the Windows application and addon were accidentally installed to different WoW installations.

## Closing the overlay stops translation

This is intentional.

Closing the translation overlay causes the Bridge to exit.

The tray application detects the child-process exit and returns to the stopped state.

This prevents the NLLB/PyTorch translation process from remaining active invisibly.

## Translation quality

Machine translation is not authoritative.

WoWInterpreter is intended to help players communicate across English and Simplified Chinese language barriers.

Translations can contain mistakes, especially with:

- game-specific terminology;
- abbreviations;
- slang;
- names;
- incomplete sentences;
- highly contextual messages.

Do not treat translations as certified or authoritative translations.

## Reporting a bug

Use the GitHub Issues page for the WoWInterpreter repository.

Before reporting a bug, reproduce it with the current release whenever possible and collect the diagnostics described above.

## More information

➡️ **[Installation & Quick Start](Installation-and-Quick-Start)**

➡️ **[How WoWInterpreter Works](How-WoWInterpreter-Works)**

➡️ **[Home](Home)**