# chromium-snapshot

<p>
  <a href="https://github.com/AcideFluorhydrique/chromium-snapshot/releases">
    <img src="https://raw.githubusercontent.com/mmlado/GapSign/main/assets/badges/badge_github.png" alt="Get it on GitHub" height="70" />
  </a>
  <a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/AcideFluorhydrique/chromium-snapshot/releases">
    <img src="https://raw.githubusercontent.com/mmlado/GapSign/main/assets/badges/badge_obtainium.png" alt="Get it on Obtainium" height="70" />
  </a>
</p>

Every day, this repository republishes Google's official **Chromium trunk snapshots** as one GitHub Release. Each Release carries these six builds:

| Platform | Bucket | Download |
| --- | --- | --- |
| Android arm64 | `Android_Arm64` | `chromium-<version>-r<revision>-android-arm64.apk` |
| Linux x64 | `Linux_x64` | `chromium-<version>-r<revision>-linux-x64.zip` |
| macOS Intel | `Mac` | `chromium-<version>-r<revision>-mac-x64.zip` |
| macOS Apple Silicon | `Mac_Arm` | `chromium-<version>-r<revision>-mac-arm64.zip` |
| Windows x64 | `Win_x64` | `chromium-<version>-r<revision>-win-x64.zip` |
| Windows Arm64 | `Win_Arm64` | `chromium-<version>-r<revision>-win-arm64.zip` |

> This repository does **not** build Chromium. Every file is an official snapshot artifact. The Android APK is extracted from Google's zip; each desktop zip is renamed and uploaded unchanged.

## Why this exists

Official snapshots live in the `chromium-browser-snapshots` bucket. A build is addressed by a revision number, the bucket sends no "new version" notice, and the latest file for each platform sits in its own directory.

This repository checks those six directories once a day. When the Android APK `versionName` is new, it publishes the latest finished snapshot of each platform as a single GitHub Release.

## What one Release means

A public Release contains all six files. The workflow uploads them to a draft first and publishes only after every file is attached. If any download fails, no new Release appears; the next run tries again and keeps whatever already uploaded for that version.

Release tags use the **real version number read from the APK** (for example `v161.0.8203.0`), not the revision or the date. This way [Obtainium](https://github.com/ImranR98/Obtainium) doesn't mistake the same version for a new one, so you don't get false update notifications. Once a Release is published, later runs do not edit it.

Desktop filenames use `chrome/VERSION` at that snapshot's commit. The version number usually matches the tag. The revision often does not: each platform has its own `LAST_CHANGE`, so one Release commonly holds files a few revisions apart. The filename carries that file's version and revision.

`LAST_CHANGE` moves only after Google has uploaded a finished archive. The file we mirror is the latest completed snapshot in that directory.

## Download and run

Open the [Releases](https://github.com/AcideFluorhydrique/chromium-snapshot/releases) page and take the file for your platform. Inside the desktop zips:

| Platform | Run this |
| --- | --- |
| Linux x64 | `chrome-linux/chrome` |
| macOS Intel and Apple Silicon | `chrome-mac/Chromium.app` |
| Windows x64 and Arm64 | `chrome-win/chrome.exe` |

Pick the macOS and Windows file that matches the machine: Intel or Apple Silicon, x64 or Arm64.

### Android arm64

Install `*-android-arm64.apk`. Android will ask you to allow installs from this source.

The package name is `org.chromium.chrome`. It is signed with the public debug key that ships in the Chromium source tree:

```
32a2fc74d731105859e5a85df16d95f102d85b22099b8064c5d8915c61dad1e0
```

That key is public, so anyone can sign an APK with it. A matching signature shows that this APK carries the same certificate as Chromium's official Android snapshots. It does not show who uploaded the file here. Compare it with the object in the official bucket if you want to check provenance yourself.

Android refuses to install this APK over the Play Store build of Chrome or Chromium, or over any build signed with a different key. Uninstall that app first.

### Linux, macOS, and Windows

Unzip the archive and start the browser with the path in the table above. Keep the whole extracted folder. The program will not start if you move only `chrome` or `chrome.exe`.

These desktop builds are unsigned. macOS Gatekeeper and Windows SmartScreen warn on first launch. On macOS, open `Chromium.app` from the context menu, or drag that app out of `chrome-mac` into Applications. On Windows, use the SmartScreen prompt's option to run the app anyway.

## Updates

None of these builds checks this repository by itself. A newer snapshot appears only as a new GitHub Release. A new Release is published when the Android APK `versionName` changes. The desktop files on that Release are the latest snapshots available at publish time.

### Android: Obtainium

Each Release contains one APK, so Obtainium does not need a file-name filter. The desktop files are zips and are left alone.

Tap the Obtainium badge above, or in Obtainium tap **Add App** and paste:

```
https://github.com/AcideFluorhydrique/chromium-snapshot/releases
```

New Releases are tracked automatically. The tag is the APK version, so the same version is not reported as a new update.

### Linux, macOS, and Windows

Replace the previous folder with the new zip. On macOS, replace `Chromium.app`.

Two other kinds of tool can download that zip for you.

**Apps that read GitHub Releases directly.** Point one of them at `https://github.com/AcideFluorhydrique/chromium-snapshot` and select the asset for that machine: `linux-x64.zip`, `mac-x64.zip`, `mac-arm64.zip`, `win-x64.zip`, or `win-arm64.zip`. The revision in the filename changes from release to release, so match that suffix instead of the whole filename. After a download, keep the whole extracted folder together. On macOS, Gatekeeper still applies to the unsigned `Chromium.app`.

- [Obtainit](https://github.com/Shantil-K/Obtainit): Windows and Linux. Current builds are x64. It can unpack the zip into a folder and check for new Releases in the background.
- [git-updater](https://github.com/TeeJS/git-updater): Windows, Linux, and macOS on Apple Silicon. It can replace a portable folder.
- [Updainium](https://github.com/livrasand/Updainium): Windows, macOS, and Linux, including Intel Macs. It notifies you of a new Release and downloads the file after you confirm. Unpack the zip and replace the previous folder yourself. On macOS, replace `Chromium.app`.

**Homebrew and winget.** Either one can download a file attached to a GitHub Release, but neither watches a repository by itself. Each needs its own package manifest: a Homebrew cask or formula, or a winget manifest. That manifest stores the version and which file to download. `brew update` only refreshes those manifests. `brew upgrade` and `winget upgrade` install a new build only after the manifest's version changes. This repository does not publish a Homebrew tap or a winget package, so those commands do not see these snapshots.

When a manifest exists, the commands are:

```bash
brew update && brew upgrade
```

```text
winget upgrade
```

winget is Windows only. On macOS the package would be a cask; on Linux, a Homebrew formula. These builds are unsigned, and the official Homebrew cask list disables apps that fail Gatekeeper. A custom tap can still download the zip. Homebrew leaves the quarantine flag in place, so the first launch needs the same Gatekeeper approval as a manual install. A manifest cannot build the download URL from the version alone, because the revision in the filename is different every time. It has to pick the asset by its suffix.

## How it works

The pipeline is [`.github/workflows/publish_release.yaml`](.github/workflows/publish_release.yaml). It is scheduled for 05:23 UTC each day. GitHub often starts that job later. You can also start it from **Actions → Publish Chromium snapshots → Run workflow**.

1. Read `Android_Arm64/LAST_CHANGE`, download `chrome-android.zip`, and extract `ChromePublic.apk`. `aapt2` reads `versionName`. `apksigner` reads the certificate SHA-256. A mismatch with the key above aborts the run, and nothing new is published.
2. For Linux x64, macOS Intel, macOS Apple Silicon, Windows x64, and Windows Arm64, read that platform's `LAST_CHANGE`, download `chrome-linux.zip`, `chrome-mac.zip`, or `chrome-win.zip`, and compare its MD5 with the bucket. The asset name includes the version at that revision.
3. Upload any missing file to a draft Release tagged `v<version>`. Publish the draft only when all six files are present.
4. Keep the 20 newest published Releases and delete older ones, tags included. A draft from an older version that never collected all six files is deleted once a complete Release is published.

No extra secrets are required. The workflow uses the built-in `github.token`.

## Things to know

- **These are trunk snapshots, not a stable channel.** They change every day and can be buggy, unstable, or unfinished. They are a poor choice for your only browser, and a poor place to sign in to sensitive accounts.
- **This repository is not affiliated with Google or the Chromium project.** It republishes publicly available build artifacts.
- **Twenty Releases are kept.** Older Releases and their tags are deleted. A Release holds the APK plus about 1.5 GB of desktop zips.

## Forking

After forking, enable the workflow on the Actions tab. The six platforms are the list in [`.github/workflows/publish_release.yaml`](.github/workflows/publish_release.yaml).
