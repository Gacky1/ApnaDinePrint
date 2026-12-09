# ApnaDine Print

Official Windows portable downloads for ApnaDine kitchen printing.
**This is a release-only repository. Application source code is maintained privately.**

## Download
[ApnaDine Print 0.2.1 — Windows x64 pilot](https://github.com/Gacky1/ApnaDinePrint/releases/tag/print-v0.2.1)

The release includes a self-contained portable ZIP and SHA-256 checksums. Windows printer drivers must already be installed. This is an unsigned portable pilot, not a Microsoft Store/MSIX installation.

## Update 0.2.1
- Fixed overlapping heading/status text and allowed long messages to wrap.
- Red unpaired/error status, green connected status and amber paused/reconnecting states.
- Readable primary, hover, pressed and disabled button styles.
- Added a manual Check for updates button using this repository's published release assets.

A source-code push is not an app update. The checker requires a print-vX.Y.Z release with the matching Windows ZIP and checksum asset. No restaurant login, pairing token, counter name or printer list is sent to GitHub. It checks release metadata; it does not download, replace or silently install the app. Review the ZIP checksum before using it.

## Install / replace a portable copy
1. On the old app, pause printing, review unresolved/uncertain jobs, then use its tray menu to Quit.
2. Extract the new ZIP into a permanent folder. Do not overwrite a running EXE.
3. Run ApnaDine.Print.exe. Saved pairing and the print journal remain in the existing Windows user's LocalAppData folder. Do not delete them.
4. If login startup was enabled for an old folder, turn startup off and back on from the new app so Windows points to the new EXE.
5. Start printing when ready. Keep the old PowerShell connector stopped; do not run both connectors.

## Requirements and limits
Requires an ApnaDine restaurant workspace, internet connection, compatible installed Windows printer drivers and a Windows x64 computer. ApnaDine Print is a connector, not a standalone billing/POS app. The website owns printer/category assignments and supported ticket layouts.

Closing the normal window keeps it in the tray. Quit stops this counter's connector. A Windows spool submission does not prove physical paper printed. Review uncertain jobs before making copies; updates do not replay them automatically.

The 0.2.1 checks cover synthetic protocol/update tests and native preview renders, including scaling stress checks. No new physical-printer run was performed for this UI patch. Microsoft Store identity, packaging/startup integration and Store certification remain separate work.

[ApnaDine website](https://apnadine.com)
