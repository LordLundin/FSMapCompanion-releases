# FS Map Companion

A spoken world map for blind flight-sim pilots, used with a screen reader such as NVDA. It runs on
its own beside Microsoft Flight Simulator 2020 and 2024.

This page holds the downloads only. The app is in an early test (alpha): expect rough edges.

## Install

1. Open Releases and pick the newest app release (its tag starts with `v`).
2. Download `FSMapCompanionApp-win-Portable.zip` and unzip it into any folder you like.
3. Run `FS Map Companion.exe` in that folder. Windows may warn that the app is unknown: choose
   More info, then Run anyway.
4. The app says no map is installed and opens a window that offers it. Choose Download. It
   fetches the map (about 4 GB, and it needs about 12 GB free while it installs), says how far it
   is, and restarts with the map when it is done. A download that is stopped or broken goes on
   where it stopped: Help menu, Download map.

The app updates itself: Help menu, Check for updates. It also looks for an update when it starts.
Your settings and the map stay where they are. When a newer map comes out, the app says so at
start.

## When something goes wrong

The app writes a log file each time it runs. Help menu, Log folder opens the folder. Send the
file from the run where the problem happened.

## Licences

The app is free software under the GPL-3.0. Map data © OpenStreetMap contributors, under the
ODbL; borders and coastlines from Natural Earth. Placeholder sounds by Kenney (CC0).
