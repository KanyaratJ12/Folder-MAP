# BootStrappy

New versions of the **BootStrappy** VS Code extension by PMX-MORU-TEAM (check, combine and summarise PsN bootstrap results on your own computer). It was called Bootstrap Explorer before 1.4.5; the folder and file names stay the same so updates keep working. `media/` holds the demo picture shown on the extension's details page (made-up data). This folder is separate from Folder Map, whose versions are in this repository's Releases.

## Install (first time)

1. Download [Bootstrap-Explorer.vsix](Bootstrap-Explorer.vsix) (click it, then the download button).
2. In VS Code: Extensions view, the `...` menu, **Install from VSIX...**, pick the file.
3. Click the boot in the Activity Bar, then **New project** on the page. Open it in your browser (Chrome recommended) or in VS Code.

## Updates

About 30 seconds after VS Code opens, each time you open the app, and every 2 hours, BootStrappy reads `version.json` in this folder. If it names a newer version, the extension downloads `Bootstrap-Explorer.vsix`, installs it and offers to reload VS Code (save your project in the browser tab first). Nothing about your files or results is sent. You can also click **Check for a new version** under the boot, or choose **ask** / **off** in Settings (search "BootStrappy").

## Old copies (publisher PMXMORU)

Until 22 Dec 2026 the publisher was PMXMORU. Old copies (1.2.x) read `latest.json`, which points them to `Bootstrap-Explorer-switch.vsix` (1.2.3, a one-off switch build). It installs the PMX-MORU-TEAM version, which then removes the old copy. Keep `latest.json` and the switch file as they are. Copies older than 1.2.1 cannot update: uninstall them and install `Bootstrap-Explorer.vsix` by hand.

## Publishing a new version (maintainer)

1. Build the new `.vsix` with a higher version number.
2. Replace `Bootstrap-Explorer.vsix` here with it, and change `version` in `version.json` to the same number.
