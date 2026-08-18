# Installation & Quick Start

This guide explains how to install WoWInterpreter and perform your first translation.

## Requirements

- Windows 10 or Windows 11.
- World of Warcraft Classic Era.
- Internet access when the translation model needs to be obtained.
- WoWInterpreter 2.2.0 or later.

You do **not** need to install Python when using the official Windows installer.

## 1. Download WoWInterpreter

Go to the latest WoWInterpreter GitHub Release.

For version 2.2.0, download:

```text
WoWInterpreter-2.2.0-Setup.exe
```

For normal installation, do **not** download the GitHub source ZIP.

The Setup executable contains the packaged Windows application and the WoW addon required by WoWInterpreter.

## 2. Run the installer

Launch:

```text
WoWInterpreter-2.2.0-Setup.exe
```

During installation, WoWInterpreter will ask you to select your World of Warcraft Classic Era:

```text
Interface\AddOns
```

directory.

Make sure you select the AddOns directory belonging to the Classic Era installation that you actually use.

This is especially important if you have multiple World of Warcraft installations.

The installer installs:

- the WoWInterpreter Windows application;
- the WoWInterpreter addon;
- the required runtime components;
- the user documentation.

## 3. Verify the addon

Start or restart World of Warcraft Classic Era after installation.

At the character selection screen, open the addon list and verify that:

```text
WoWInterpreter
```

is enabled.

If WoW was already running while the addon was installed, restart the game before testing WoWInterpreter.

## 4. Start WoWInterpreter

Launch **WoWInterpreter** from the Windows Start menu.

A **WI** icon should appear in the Windows notification area.

Depending on your Windows configuration, the icon may initially appear under the hidden notification-area icons.

WoWInterpreter intentionally does **not** start the translation engine immediately when the tray application opens.

Right-click the **WI** icon and select:

**Start translator**

This starts the Windows Bridge and loads the translation environment.

## 5. Translation model loading

WoWInterpreter uses:

```text
facebook/nllb-200-distilled-600M
```

for translation.

The model is loaded on demand after **Start translator** is selected.

The first startup or first translation can therefore take longer.

The diagnostic log should eventually contain:

```text
[BRIDGE] Loading NLLB model: facebook/nllb-200-distilled-600M
[BRIDGE] NLLB ready.
```

Once the model is ready, subsequent translations should be considerably faster.

## 6. Perform your first translation

Enter World of Warcraft and type:

```text
/wi this is a test
```

The WoWInterpreter addon sends the request to the Windows Bridge.

The translated result should appear in the WoWInterpreter overlay.

For English input, the result will normally be Simplified Chinese.

For supported Chinese input, WoWInterpreter translates in the opposite direction.

## 7. WoWInterpreter commands

| Command | Purpose |
| --- | --- |
| `/wi <text>` | Translate text directly |
| `/wi last` | Work with the latest captured message |
| `/wi list` | Show recent captured messages |
| `/wi manual` | Enable manual incoming translation mode |
| `/wi auto` | Enable automatic incoming translation mode |
| `/wi off` | Disable automatic incoming translation |
| `/wi help` | Display command help |

## 8. Translation modes

### Manual mode

Use:

```text
/wi manual
```

Incoming supported messages are remembered without automatically translating every message.

You can then use:

```text
/wi last
```

or:

```text
/wi list
```

to work with recent messages.

This is useful when you want control over which messages are translated.

### Automatic mode

Use:

```text
/wi auto
```

Supported incoming chat messages are automatically sent to the Windows Bridge for translation.

This is useful when actively communicating with players who speak the other supported language.

### Off

Use:

```text
/wi off
```

to disable automatic incoming translation.

Direct translation through:

```text
/wi <text>
```

remains available as appropriate.

## 9. Supported communication

WoWInterpreter is designed for normal player communication including:

- whispers;
- party;
- raid;
- say;
- yell;
- guild;
- direct `/wi` translation.

The addon also keeps recent messages for the manual-selection workflow.

## 10. The translation overlay

Translations are displayed in a scrollable Windows overlay.

The overlay is managed by the Windows Bridge and automatically stays clear of the visual transport when required.

During some transport acquisition or relocation operations, the overlay can temporarily disappear.

This is expected behavior.

It prevents the overlay itself from covering the pixels that WoWInterpreter needs to capture.

Once a valid transport geometry has been acquired, the overlay is safely restored.

## 11. Fullscreen and Windowed mode

WoWInterpreter 2.2.0 supports both Fullscreen and Windowed operation.

The transport can automatically relocate when:

- the WoW window moves;
- the WoW window is resized;
- the display mode changes;
- the effective UI geometry changes.

WoWInterpreter monitors the WoW window and reacquires the transport when necessary.

You should not need to manually recalibrate the transport during normal operation.

## 12. The visual grid

You may briefly notice a small colored or grayscale grid generated by the WoW addon when a message is published.

This is normal.

The grid is the visual transport used by the in-game addon to communicate with the local Windows Bridge.

Current WoWInterpreter versions use the **KT08** transport.

The visual transport is not the translation result itself.

The actual translated text is displayed in the Windows overlay.

## 13. Tray controls

Right-click the **WI** notification-area icon to access the application controls.

The available actions include:

- **Start translator**
- **Stop translator**
- **Status**
- **Open diagnostic log**
- **Exit**

Use **Stop translator** when you do not want the Bridge or translation engine running.

## 14. Closing the overlay

Closing the translation overlay stops the translator.

The tray application detects that the Bridge process has exited and returns to the stopped state.

This prevents the translation engine from continuing to run invisibly after the overlay has been closed.

## 15. Updating WoWInterpreter

When installing a newer WoWInterpreter release, make sure both components are updated:

1. the Windows application;
2. the World of Warcraft addon.

Using a new Windows Bridge with an old addon can cause WoWInterpreter to use its legacy compatibility path instead of the current transport.

Restart World of Warcraft after updating the addon.

## Problems?

If WoWInterpreter does not translate correctly, continue with:

➡️ **[Troubleshooting](Troubleshooting)**

To understand how the transport and Windows Bridge work:

➡️ **[How WoWInterpreter Works](How-WoWInterpreter-Works)**