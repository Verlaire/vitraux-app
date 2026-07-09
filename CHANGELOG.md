# Changelog

All notable changes to Vitraux are published here. The canonical, always-current version lives at
**[vitraux.neuralward.com/guides/release-notes](https://vitraux.neuralward.com/guides/release-notes)**.

Vitraux follows a major-version model: **Standard includes free updates across the major version.**

## 1.2.3 — Current release

Vitraux 1.2.3 focuses on the viewer path, release delivery, and clearer settings for local AI modules.

### Viewer performance
- Direct image opens now show the requested file immediately instead of briefly showing the previous selection.
- Large files and RAW images get a fast cached preview while the full image finishes loading.
- Static image display skips an extra pixmap conversion path for faster handoff into the OpenGL viewer.
- Folder grids keep their initial top anchor instead of opening slightly scrolled down.

### Updates and release delivery
- The app checks Neuralward for the latest published version while comparing against its own compiled version.
- Windows updates now launch the stable online setup updater instead of attempting to run a release payload zip.
- The installer closes all running Vitraux instances before unpacking the new runtime, then replaces the files.

### Settings and AI modules
- Model storage controls moved into **My Modules**, with PRO-only visibility and lapsed-PRO disabled states.
- The About and settings footer now distinguish the installed version from the available version.
- The release uploader flow is version-based and no longer requires release JSON edits for app releases.

## 1.2.1

This release is where Vitraux comes together as a complete desktop media viewer — fast on cold
start, format-complete, and built to keep your whole workflow on one screen.

Detailed structured notes are available in [`docs/releases.json`](./docs/releases.json).

Older releases and the full, detailed notes are available on the
[release notes page](https://vitraux.neuralward.com/guides/release-notes).
