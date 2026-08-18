# How WoWInterpreter Works

WoWInterpreter combines a World of Warcraft Classic Era addon with a local Windows translation application.

The project is designed to move player communication from the restricted World of Warcraft addon environment to a local translation process without requiring external communication from the addon itself.

The high-level pipeline is:

```text
World of Warcraft chat or /wi command
              ↓
WoWInterpreter addon
              ↓
KT08 visual transport
              ↓
Desktop screen capture
              ↓
WoWInterpreter Windows Bridge
              ↓
Validated UTF-8 payload
              ↓
NLLB translation
              ↓
Scrollable translation overlay
```

## Main components

WoWInterpreter consists of three main runtime components.

### World of Warcraft addon

The addon:

- listens to supported chat events;
- provides the `/wi` commands;
- stores recent messages;
- supports manual and automatic translation modes;
- publishes translation requests;
- publishes ChatFrame geometry metadata;
- encodes data into the visual transport.

### Windows Bridge

The Bridge:

- observes the WoW window;
- captures the visual transport;
- acquires KT08 geometry;
- validates KT08 frames;
- retains KT07 as a legacy fallback;
- suppresses duplicate publications;
- runs translation;
- manages the translation overlay;
- records diagnostics and performance information.

### Tray application

The Windows tray application owns the Bridge lifecycle.

It provides:

- Start translator;
- Stop translator;
- Status;
- diagnostic log access;
- Exit.

The translation engine remains stopped until the user explicitly starts it.

## Why a visual transport?

World of Warcraft addons execute inside the game environment while the translation model runs in an external Windows process.

WoWInterpreter therefore needs a way to move a small UTF-8 payload from the addon to the local Windows Bridge.

It does this through a visual transport.

The addon draws a precisely structured visual frame.

The Windows Bridge captures a bounded screen region, reconstructs the frame and validates the payload.

The visual grid that can briefly appear during a request is therefore expected behavior.

## KT08

WoWInterpreter 2.2.x uses **KT08** as its primary visual transport.

KT08 was introduced to make transport acquisition deterministic and robust across different physical rasterizations and window configurations.

The high-level receive path is:

```text
RGB/YCM presence hint
        ↓
Bounded screen capture
        ↓
Four physical pilot detection
        ↓
Analytical X/Y geometry
        ↓
Binary data sampling
        ↓
MAGIC / version / flags / length
        ↓
Sequence validation
        ↓
CRC32
        ↓
UTF-8 validation
        ↓
Tracker / duplicate suppression
        ↓
Translation
```

## Presence anchor

The addon exposes a small RGB/YCM presence pattern.

This is used as a cheap indication that a transport may currently be visible.

Presence alone is **not** enough to accept a message.

The Bridge does not derive trusted KT08 geometry merely from the presence anchor.

It must still locate the KT08 pilots and validate the complete binary frame.

## Physical pilots

KT08 uses four colored physical pilot markers representing the transport corners:

```text
TL ------------------------- TR
|                             |
|                             |
|            DATA             |
|                             |
|                             |
BL ------------------------- BR
```

Conceptually:

- TL identifies the top-left pilot;
- TR identifies the top-right pilot;
- BL identifies the bottom-left pilot;
- BR verifies both projections.

The Bridge measures the physical centers of these pilots.

Horizontal pitch can then be derived from the relationship between TL and TR.

Vertical pitch can independently be derived from TL and BL.

BR provides a consistency check for the resulting two-dimensional geometry.

## Why physical pilots matter

A logical WoW UI unit does not necessarily correspond to an exact integer number of physical screen pixels.

Depending on:

- UI scaling;
- window size;
- display mode;
- Windows scaling;
- rasterization;
- resize state;

logical cells can produce alternating physical widths or heights.

For example, a logical sequence can rasterize into cells whose physical sizes alternate rather than remaining perfectly uniform.

KT08 therefore does not assume that every cell must have an integer pixel size.

Instead, the Bridge derives geometry from the measured physical pilot positions.

This allows horizontal and vertical pitch to be:

- fractional;
- different from each other;
- dependent on the current physical rasterization.

## Analytical geometry

KT08 does not perform an exhaustive desktop-wide search for possible payload geometries.

The four pilots provide enough information to derive the candidate geometry analytically.

Conceptually:

```text
TL + TR → horizontal pitch
TL + BL → vertical pitch

TL + pitch_x + pitch_y → data origin

predicted BR ↔ measured BR → geometry consistency
```

Only geometries satisfying the physical protocol constraints proceed to strict frame validation.

## Binary frame

KT08 transports a binary frame.

All multi-byte integer values are unsigned big-endian.

The frame is conceptually:

```text
MAGIC[4]
VERSION[1]
FLAGS[1]
SEQUENCE_START[2]
PAYLOAD_LENGTH[2]
PAYLOAD[N]
SEQUENCE_END[2]
CRC32[4]
```

The current protocol uses:

```text
MAGIC   = "KT08"
VERSION = 1
FLAGS   = 0
```

Payload length is bounded.

The payload itself contains UTF-8 data.

## Strict validation

Finding plausible colored pilot components does not mean a message is valid.

Before emitting a KT08 payload, WoWInterpreter validates the complete protocol.

This includes:

- pilot topology;
- physical geometry consistency;
- MAGIC;
- version;
- flags;
- payload length;
- frame completeness;
- matching sequence values;
- CRC32;
- UTF-8 validity.

If any required validation fails, the frame is rejected.

This is intentional.

WoWInterpreter prefers dropping a corrupted frame over displaying incorrect text.

## CRC32

KT08 uses CRC-32/IEEE for frame integrity.

The CRC covers the protocol data required by KT08, including the sequence information.

This provides much stronger corruption detection than visual plausibility alone.

A bit-level or sampling error that changes the frame should therefore result in a CRC failure rather than an incorrect translation being emitted.

## Sequence numbers

KT08 publications contain a 16-bit sequence number.

The sequence increments for each logical publication and wraps when necessary.

The frame contains the sequence at both the beginning and end of the logical data.

Both values must match.

This helps detect partially captured or inconsistent publications.

The tracker also uses protocol/sequence identity for duplicate suppression.

Repeated screen captures of the same publication do not cause repeated translations.

However, the same text with a new sequence is still considered a new publication.

## Double buffering

The addon uses double buffering when publishing KT08.

Conceptually:

```text
Build hidden buffer
        ↓
Write complete frame
        ↓
Finish header, payload, sequence and CRC
        ↓
Hide previous visible buffer
        ↓
Show completed new buffer
```

The addon does not intentionally expose a buffer while it is still being constructed.

This reduces the possibility of the Windows Bridge capturing a partially written frame.

## Initial acquisition

When the Bridge starts, it does not yet know the trusted physical transport geometry.

Initial acquisition therefore performs a bounded capture and attempts to locate and strictly validate KT08.

A geometry is only committed after a complete frame has validated.

Once KT08 is locked, normal decoding can use the trusted geometry efficiently.

## The overlay problem

The translation overlay is itself a Windows window.

During development it was demonstrated that Windows screen capture can include the layered Tk overlay even when layered-window exclusion is requested.

That means an overlay positioned over the transport can physically replace the transport pixels in the captured image.

WoWInterpreter therefore does not rely solely on capture flags to exclude its own overlay.

## Overlay suppression

During sensitive acquisition and relocation operations, WoWInterpreter coordinates capture with the Tk UI thread.

The conceptual lifecycle is:

```text
visible
   ↓
suppression requested
   ↓
suppressed
   ↓
capture / validation
   ↓
restore requested
   ↓
visible
```

The worker does not manipulate Tk widgets directly.

The Tk UI thread owns operations such as:

- hiding the overlay;
- restoring the overlay;
- changing overlay geometry;
- processing the corresponding UI updates.

Capture is allowed only after the matching suppression generation has been acknowledged.

## Why generations are necessary

The WoW window can move or resize while a transport acquisition is in progress.

Without generation tracking, an old capture could finish after a newer window movement and incorrectly publish obsolete coordinates.

WoWInterpreter associates relocation/acquisition work with native generations.

Conceptually:

```text
Generation N
    ↓
capture
    ↓
WoW moves
    ↓
Generation N+1
    ↓
result from N arrives
    ↓
discard result from N
```

Only results belonging to the current generation can commit transport geometry or restore the overlay.

## Window movement and resizing

WoWInterpreter observes the native WoW window/display geometry.

When the relevant geometry changes, existing absolute transport coordinates may no longer be trustworthy.

The Bridge enters relocation.

Conceptually:

```text
WoW geometry changes
        ↓
Create new generation
        ↓
Suppress overlay
        ↓
Wait for matching UI acknowledgement
        ↓
Capture client-relative transport
        ↓
Attempt KT08 first
        ↓
Validate complete frame
        ↓
Confirm generation is still current
        ↓
Commit absolute geometry
        ↓
Position overlay safely
        ↓
Restore overlay
```

This allows WoWInterpreter to recover after:

- moving a Windowed WoW client;
- resizing the client;
- switching display modes;
- effective physical rasterization changes.

## Long idle periods

A transport frame is not permanently visible.

There can be long periods where no translation request is being published.

If relocation is pending and no valid transport is currently visible, WoWInterpreter can remain waiting.

It does not need to accept speculative geometry just because the transport is temporarily absent.

When a later payload becomes visible and validates, the current geometry can be committed.

## Fullscreen

In Fullscreen operation, WoWInterpreter uses bounded acquisition rather than scanning the entire desktop for arbitrary geometry.

KT08 pilots provide the physical information required to establish the transport.

Once the geometry is locked, normal decoding is lightweight.

## Windowed mode

Windowed acquisition is performed relative to the WoW client area.

After successful validation, the client-relative geometry is converted to the required absolute screen geometry.

Coordinate offsets must only be applied once.

The same generation rules protect against committing coordinates belonging to an older window position.

## KT08 ambiguity handling

A screen can contain unrelated pixels with colors similar to the pilot colors.

WoWInterpreter therefore does not blindly trust the first colored component found.

Candidate pilot combinations are filtered using physical topology and geometry.

Candidates that survive those checks are subjected to strict KT08 frame validation.

If only one logical frame validates, that frame can be selected.

If multiple incompatible frames were ever to validate strictly, WoWInterpreter rejects the situation as ambiguous instead of guessing.

## KT07 legacy fallback

KT07 is the previous WoWInterpreter visual transport.

It remains available as a safe compatibility fallback for older addon versions.

KT07 uses a different acquisition and validation strategy and has historical limitations that KT08 was designed to avoid.

The dispatch policy is deliberately conservative:

```text
KT08 identified
    ↓
Validate as KT08

KT08 not identified
    ↓
KT07 fallback may be attempted

KT08 identified but invalid
    ↓
Reject frame
    ↓
Do NOT reinterpret it as KT07
```

This prevents corrupted KT08 data from accidentally being accepted through a different protocol.

## Translation pipeline

Once a transport payload has been strictly validated, the Windows Bridge can process the request.

The translation pipeline is conceptually:

```text
Validated UTF-8 payload
        ↓
Bridge message handling
        ↓
Language direction / normalization
        ↓
facebook/nllb-200-distilled-600M
        ↓
Translated text
        ↓
Scrollable overlay
```

WoWInterpreter currently focuses on:

**English ↔ Simplified Chinese**

## Translation model

The translation model is:

```text
facebook/nllb-200-distilled-600M
```

It is loaded on demand when the translator starts.

The model is not included under WoWInterpreter's MIT license.

It is distributed separately under its own terms.

See `THIRD_PARTY_NOTICES.md` in the repository for additional information.

## Local translation

After the translation model has been obtained, translation processing is performed locally.

The screen capture is used to read the small visual transport generated by the WoWInterpreter addon.

The application does not treat translations as authoritative or certified translations.

## Performance

KT08 is designed so that normal locked decoding does not require repeating expensive geometry discovery.

There are conceptually different runtime states:

### Initial acquisition

Find and validate the physical transport geometry.

### Locked operation

Use the trusted geometry for normal transport decoding.

### Relocation

Reacquire geometry after a native WoW window/display change.

### Idle

Avoid unnecessary decoding work while no transport publication is active.

This separation keeps the normal locked path significantly cheaper than initial acquisition or relocation.

## Diagnostics

WoWInterpreter records diagnostics for exceptional transport states.

Depending on the failure, diagnostics can preserve:

- the original captured pixels;
- pilot components;
- candidate geometry;
- native window information;
- coordinate-space information;
- validation stage;
- MAGIC;
- version;
- flags;
- sequence values;
- payload length;
- CRC information;
- UTF-8 validation;
- relocation generation.

Successful ordinary translations should not require diagnostic screenshot generation.

## Tray lifecycle

The tray application owns the Bridge child process.

Conceptually:

```text
WoWInterpreterTray
       |
       +-- Start translator
       |       ↓
       |    Bridge process
       |
       +-- Stop translator
       |
       +-- Status
       |
       +-- Open diagnostic log
       |
       `-- Exit
```

Closing the translation overlay causes the Bridge to exit.

The tray detects this and returns to the stopped state.

This prevents NLLB/PyTorch from remaining active invisibly.

## Privacy

WoWInterpreter uses local screen capture to read the visual transport generated by its own addon.

Translation processing is local after the model has been obtained.

The NLLB model itself is obtained through Hugging Face infrastructure.

Users should review the relevant third-party terms and privacy policies.

## Summary

The key design principles of WoWInterpreter 2.2.x are:

- KT08-first transport.
- Physical pilot-based geometry.
- Fractional rasterization support.
- Strict binary validation.
- CRC32 integrity checking.
- Sequence-based publication identity.
- Double-buffered addon publication.
- Bounded screen capture.
- Efficient locked decoding.
- Native window generation tracking.
- Safe overlay suppression during acquisition and relocation.
- KT07 legacy compatibility without unsafe protocol reinterpretation.
- Local NLLB translation.
- Diagnostic evidence instead of speculative recovery.

## Developer documentation

This Wiki page intentionally explains the architecture at a high level.

Developers working on the implementation should use:

```text
Documentation/DEVELOPMENT.md
```

in the WoWInterpreter repository.

That document contains the detailed architecture, protocol behavior, runtime lifecycle, debugging information, testing requirements, performance considerations, Windows build process and release workflow.

## Related Wiki pages

➡️ **[Installation & Quick Start](Installation-and-Quick-Start)**

➡️ **[Troubleshooting](Troubleshooting)**

➡️ **[Home](Home)**