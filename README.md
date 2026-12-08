# Rolltop downloads

Rolltop is a native Mac browser. A shortcut opens a small launcher from anywhere;
what you type opens in a throwaway window, a quick window for one page that you
can simply close, or keep by moving it into a drawer.

Website: <https://rolltopbrowser.com>

This repository holds the downloadable builds. Get the latest from the
[Releases](../../releases) page.

## Requirements

- A Mac with Apple silicon
- macOS 15.4 or later

## Installing a pre-release build

Pre-release builds are not yet notarised by Apple, so macOS will not open them
straight from the download.

1. Download `Rolltop-<version>.zip` from [Releases](../../releases) and unzip it.
2. Move `Rolltop.app` to your Applications folder.
3. Remove the quarantine flag once, in Terminal:

   ```sh
   xattr -dr com.apple.quarantine /Applications/Rolltop.app
   ```

4. Open Rolltop. Settings ▸ General ▸ Version shows which build is running.

## Status

Pre-release. Rolltop is under active development; expect rough edges. There are
no automatic updates yet, so check back here for newer builds.
