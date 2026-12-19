# Woyken Patches

Personal [Morphe](https://morphe.software) patches for Android apps.

<a href="https://morphe.software/add-source?github=Woyken/woyken-morphe-patches">
  <img src="https://raw.githubusercontent.com/MorpheApp/morphe-patches-template/main/.github/assets/add-to-morphe.svg" alt="Add to Morphe" height="48">
</a>

## Reolink

Patches for the Reolink Android app (`com.mcu.reolink`), built against
**4.65.4.20261130** (versionCode 801).

| Patch | What it does |
| --- | --- |
| **Hide Cloud Events** | Removes the Cloud Events shortcut and its red dot from the live view bottom bar. Cloud recording itself is untouched. |
| **Hide Tap to Talk** | Removes the large Tap to Talk microphone and label from the live view. |
| **Hide alarm bell** | Removes the manual-alarm bell button from the PlayerV2 live view top bar. |
| **Keep awake in PiP** | Sets `keepScreenOn` on the PiP activity layout, so the screen does not time out while the floating window exists. |
| **Fix PiP after lock** | Stops the PiP activity from tearing down its stream on `ACTION_SCREEN_OFF`, and keeps `mIsNeedToGoPreview` true in `onStop()`, so expanding after an unlock reopens the live player instead of dismissing it. |

Notes:

- The Reolink patches target the exact version above. The player classes
  (`com.android.bc.*`) are not obfuscated, but other code is, so a new Reolink
  release needs a fresh check.
- Patching changes the APK signature, so Android requires uninstalling the
  official app before installing the patched build. That removes the app's
  local login state; sign in again afterwards.

## Phone by Google

Package: `com.google.android.dialer` (Google Phone / Google Dialer).
The patch is a resource-string edit and is not pinned to a specific version.

| Patch | What it does |
| --- | --- |
| **Remove call recording announcements** | Replaces the spoken "recording started" and "recording stopped" announcements with silence. Recording availability, the Record button and everything else in the app are unchanged. |

Notes:

- This does not enable call recording where Google hides it; the Record button
  must already be available for you.
- Recording calls is regulated in many places. You are responsible for
  complying with the consent rules where you and the other party are.
- Adapted from [Taknok/revanced-patches](https://github.com/Taknok/revanced-patches)
  (GPL-3.0); see [NOTICE](NOTICE).

## Build

Requirements: JDK 17+ (21 works) and the Gradle wrapper included here.

```bash
./gradlew buildAndroid
```

The bundle is written to `patches/build/libs/patches-*.mpp`. Use it with Morphe
Desktop/Manager, or patch an APK/APKM bundle directly:

```bash
java -jar morphe-desktop-*-all.jar patch \
  -p patches/build/libs/patches-1.1.0.mpp \
  reolink-4.65.4.20261130.apkm
```

Personal use. Not affiliated with or endorsed by Reolink, Google, or Morphe.
