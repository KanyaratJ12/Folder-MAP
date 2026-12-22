# Bootstrap Explorer

New versions of the **Bootstrap Explorer** VS Code extension by PMXMORU (explore PsN bootstrap results on your own computer). This folder is separate from Folder Map, whose versions are in this repository's Releases.

## Install (first time)

1. Download [Bootstrap-Explorer.vsix](Bootstrap-Explorer.vsix) (click it, then the download button).
2. In VS Code: Extensions view, the `...` menu, **Install from VSIX...**, pick the file.
3. Click the boot in the Activity Bar, then **Open Bootstrap Explorer**. It opens in your browser (Chrome recommended).

## Updates

From version 1.2.1, about 30 seconds after VS Code opens and every 4 hours, Bootstrap Explorer reads `latest.json` in this folder. If it names a newer version, the extension downloads `Bootstrap-Explorer.vsix`, installs it and offers to reload VS Code (save your project in the browser tab first). Nothing about your files or results is sent. You can also click **Check for a new version** under the boot, or choose **ask** / **off** in Settings (search "Bootstrap Explorer").

## Publishing a new version (maintainer)

1. Build the new `.vsix` with a higher version number.
2. Replace `Bootstrap-Explorer.vsix` here with it, and change `version` in `latest.json` to the same number.
