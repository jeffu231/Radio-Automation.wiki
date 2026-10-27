# Getting Started

## Install

Use the installer (MSI) from the [latest release](https://github.com/jeffu231/Radio-Automation/releases/latest). It is also published to Winget as `JTDev.RadioAutomation`.

## First-run checklist

1. **Options > Preferences** - choose the **Primary Output Device** (see [Preferences](Preferences)).
2. Build a playlist with the **Edit** menu (see [Playlists](Playlists)) and save it with **File > Save**. The last playlist is reloaded at startup.
3. Optional: set the Time/Temp folder and Weather Underground details for announcements (see [Time and Temperature Files](Time-and-Temperature-Files) and [Weather](Weather)).
4. Optional: define events with **Edit > Events** (see [Scheduler and Events](Scheduler-and-Events)) and save the schedule. The last schedule is reloaded at startup.
5. Optional: set the MQTT broker for MQTT triggers or song publishing (see [MQTT](MQTT)).
6. Press **Play**.

## The main window

| Section | Shows |
|---|---|
| **Now Playing** | Current track info, elapsed/remaining time, end time, left/right level meter and the volume control |
| **Up Next** | The next track, the current time, and the current temperature/humidity |
| **Events** | Events due to run in the next 5 minutes, and whether each is Immediate or Delayed |
| **Playlist** | The whole playlist with the current track highlighted. Right-click a track and choose **Remove** to remove it |

## Menus

| Menu | Items |
|---|---|
| **File** | New, Open, Import Zara Playlist, Import M3U Playlist, Save, Save As, Exit |
| **Edit** | Add File, Add Folder, Add Internet Stream, Events |
| **Options** | Preferences |
| **Help** | View Help (opens this wiki), About |

Playlist files and event schedule files (`.evs`) are plain JSON saved wherever you choose. Preferences are stored in your user AppData folder.
