# TV launcher: releases

Install files for a clean, fast home screen for Google TV. This repository only holds releases;
the launcher checks it for updates.

## Install

**On the TV, with a downloader app:** open this address and install the file:

```
https://github.com/nestar88/tvlauncher-releases/releases/latest/download/tvlauncher.apk
```

**From a computer:**

```sh
adb connect <tv-ip-address>
adb install tvlauncher.apk
```

Android asks once for permission to install apps from the downloader app or from the launcher itself.

## Updates

The launcher checks here at most once a day, when it opens, and shows "Update available".
Install it from Settings › Updates. You can turn the check off there too.

Every release is signed with the same key. Android refuses an update signed with any other key.
