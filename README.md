<div align="center">

# PicoUSB-Quiet

**Stop PICO OS from interrupting VR with "Exit current app" prompts and USB confirmation flashes whenever a USB device re-attaches.**

<p>
  <a href="https://github.com/WolalaQAQ/PicoUSB-Quiet/releases"><img src="https://img.shields.io/github/v/release/WolalaQAQ/PicoUSB-Quiet?include_prereleases&style=flat-square&label=Release" alt="Release"></a>
  <img src="https://img.shields.io/badge/Platform-PICO%20OS%20(Android%2010)-0078D4?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/Root-Magisk%2027%2B%20%7C%20Zygisk-00AF9C?style=flat-square" alt="Magisk">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License"></a>
  <a href="https://wolalaqaq.github.io/PicoEnhance/"><img src="https://img.shields.io/badge/Suite-PicoEnhance-0A24FF?style=flat-square" alt="PicoEnhance"></a>
</p>

<p>
  <strong>English</strong> · <a href="README_zh.md">简体中文</a>
</p>

<p>
  <a href="#the-problem-it-solves">Problem</a> ·
  <a href="#supported-apps">Supported Apps</a> ·
  <a href="#installation">Install</a> ·
  <a href="#customizing-rulestxt">rules.txt</a> ·
  <a href="#uninstall">Uninstall</a> ·
  <a href="#how-it-works">How It Works</a> ·
  <a href="#build-and-release">Build</a> ·
  <a href="#community">Community</a>
</p>

</div>

---

## The Problem It Solves

PICO 4 has a single USB-C port. When you use a USB dock and plug or unplug the charging cable, every USB device re-enumerates. Android launches any helper app registered for `USB_DEVICE_ATTACHED` (such as Cymple Link or Paper Tracker), triggering two interruptions in PICO OS:

1. **"Exit current app" dialog**: SystemExt treats the helper activity as a foreground app switch and asks you to leave your running VR app.
2. **Brief 2D panel flash (~0.2 s)**: Even without the exit prompt, PICO's `UsbConfirmActivity` flashes on every attach because it auto-confirms without saving "always use".

PicoUSB-Quiet eliminates both interruptions inside `system_server` with **no method hooks and no APK edits**.

| Layer | What It Does | Persistence |
|---|---|---|
| **Activity rule** | Sets `pico.vr.position` to a dialog window class (`system_dialog`, `global_dialog`, or `near_dialog`) in `PackageManagerService` memory so SystemExt quick-allows it without prompting to exit VR. | Memory only—removing the module and rebooting reverts to stock behavior. |
| **USB default rule** | On first attach of a matching USB device, registers the app as that device's default handler via Android's own `setDevicePackage` ("always use"), skipping `UsbConfirmActivity` on later attaches. | Standard Android USB settings (`/data/system/users/0/usb_device_manager.xml`). |

## Supported Apps

| App | Rules Included | Status |
|---|---|---|
| **Cymple Link** (`com.example.cymple_link`) | Activity + USB default (6 VID:PID pairs from its `device_filter.xml`) | **Verified** on PICO 4 Pro, PICO OS 5.13.7, Cymple Link 1.9.4 & 1.9.5 |
| **Paper eye-tracking dock** (`com.bridge.papertracker`) | Activity only | **Untested community rule.** Maintainers do not own Paper hardware. Package and activity names come from [hhhbwc/pico-paper-noplug-dialog](https://github.com/hhhbwc/pico-paper-noplug-dialog); the activity still starts normally without the exit prompt. No USB default rule is bundled because Paper's VID:PID is unknown. Feedback via issues is welcome. |

The Paper rule is enabled by default in `rules.txt` and is silently ignored if Paper is not installed. Delete its line to disable it.

## Requirements

- **PICO headset on Android 10** (`SDK 29`; verified on PICO 4 Pro / PICO OS 5.13.7). The helper refuses to run on other Android versions.
- Root with **Magisk 27+** and **Zygisk enabled** (`arm64`).

## Installation

1. Download `PicoUSB-Quiet-v<version>.zip` from [Releases](https://github.com/WolalaQAQ/PicoUSB-Quiet/releases) and verify its checksum against `SHA256SUMS.txt`.
2. Open **Magisk -> Modules -> Install from storage**, choose the ZIP, and **reboot**.
3. *(Optional)* Verify the helper started via ADB:
   ```sh
   adb logcat -s PicoUSB-Quiet
   ```
   Expected output:
   ```text
   PicoUSB-Quiet: started with 2 target(s), 1 usb rule(s)
   PicoUSB-Quiet: com.example.cymple_link/... position far -> system_dialog ok
   ```

> [!NOTE]
> The **first time** a matching USB device attaches, seeing one brief flash is normal while the module saves that device's default handler (`default handler for usb ...`). Every attach after that is silent. Because Android stores defaults per exact device (including serial number), a different hardware unit flashes once on first use.

## Customizing `rules.txt`

Rules live at `/data/adb/modules/pico_usb_quiet/rules.txt` on the headset, so you can add other USB helper apps without rebuilding the module. Reboot after editing.

```text
# Activity rule: <package> <activity class or .RelativeName> <position>
#   position = system_dialog | global_dialog | near_dialog
com.example.cymple_link com.example.cymple_link.UsbDeviceAttachedActivity system_dialog

# USB default rule: usb-default <package> <vid:pid> [<vid:pid> ...]   (decimal or 0x hex)
usb-default com.example.cymple_link 1027:24577 1155:22336 4292:60000 6790:29987 1204:516 12346:4097
```

- **Find an app's activity**: run `adb shell dumpsys package <package>` and locate the activity handling `android.hardware.usb.action.USB_DEVICE_ATTACHED`.
- **Find a device's VID:PID**: check the app's `device_filter.xml` (decimal values) or, as root while the device is attached, inspect `/sys/bus/usb/devices/*/idVendor` and `idProduct` (hex values—prefix with `0x`).
- **Upgrades**: installing a newer module version preserves your edited `rules.txt` and saves the newly shipped copy beside it as `rules.txt.new` when they differ.

## Uninstall

Remove **PicoUSB-Quiet** in Magisk and reboot. All in-memory activity changes vanish immediately. Any saved USB default handlers remain harmlessly in `/data/system/users/0/usb_device_manager.xml`; delete their `<preference>` entries or clear the app's defaults in Android settings if you also want to remove those.

---

## How It Works

```mermaid
flowchart LR
    Zygisk["Zygisk Loader (module.cpp)"] -->|system_server only| Boot["Wait for sys.boot_completed"]
    Boot -->|InMemoryDexClassLoader| Helper["QuietServer (1s loop)"]
    Helper --> PMS["PMS.mPackages -> pico.vr.position"]
    Helper --> USB["UsbService.setDevicePackage"]
    PMS --> Quiet1["No 'Exit current app' prompt"]
    USB --> Quiet2["No UsbConfirmActivity flash"]
```

- **`src/native/module.cpp`**: Zygisk loader that unloads itself immediately in every non-`system_server` process. Inside `system_server`, it reads root-owned `classes.dex` and `rules.txt`, waits for `sys.boot_completed=1`, loads `classes.dex` via `InMemoryDexClassLoader`, and calls `org.picousbquiet.QuietServer.start(rules)`.
- **`src/java/org/picousbquiet/QuietServer.java`**: Runs a 1-second daemon loop that (1) updates `pico.vr.position` via `IExtActivityInfo.updateAppFeature` (preserving existing `pico.vr.app.prop`) on matching activities in `PackageManagerService.mPackages`, and (2) calls `UsbService.setDevicePackage` once per newly seen matching USB device. Activity updates take effect within ~1 second after boot or app install/update. If expected firmware members are missing, the helper logs once and disables itself cleanly.

## Build and Release

Requires **PowerShell 7 (`pwsh`)**, **JDK 17**, and an **Android SDK** with `ndk;26.1.10909125`, `cmake;3.22.1`, `platforms;android-35`, and `build-tools;35.0.0`.

```powershell
$env:ANDROID_SDK_ROOT = 'C:\path\to\sdk'
$env:JAVA_HOME = 'C:\path\to\jdk17'
pwsh -File tools/build.ps1                                   # -> dist/PicoUSB-Quiet-v<version>.zip
pwsh -File tests/check-package.ps1 -ZipPath dist/PicoUSB-Quiet-v<version>.zip
```

To release, bump `version` and `versionCode` in [`module/module.prop`](module/module.prop), commit, and push tag `v<version>`. GitHub Actions (`.github/workflows/release.yml`) verifies tag/version alignment, builds and validates the deterministic ZIP, and publishes the ZIP alongside `SHA256SUMS.txt` (tags containing `-`, such as `v1.1.0-rc.1`, are marked as prereleases).

## Pico-Enhance Ecosystem

| Project | Purpose |
|---|---|
| [VD-PicoEnhance](https://github.com/WolalaQAQ/VD-PicoEnhance) | Hand tracking, passthrough, bitrate/resolution unlock, and QoL enhancements for Virtual Desktop on PICO |
| [PicoET-Enhance](https://github.com/WolalaQAQ/PicoET-Enhance) | Real pupil diameter, independent per-eye expressions, 90/90 Hz tracking, on-headset tuning & LAN camera streaming for PICO 4 Pro |
| [PicoFacialBridge](https://github.com/WolalaQAQ/PicoFacialBridge) | Headset-to-PC eye and face tracking bridge for PICO |
| [UnifiedPicoModule](https://github.com/WolalaQAQ/UnifiedPicoModule) | VRCFaceTracking module receiving PICO eye and face tracking on PC |
| [VRCFT-Enhance](https://github.com/WolalaQAQ/VRCFT-Enhance) | Low-latency polling and snapshot consistency patches for VRCFaceTracking |
| [PicoRegionSwitch](https://github.com/WolalaQAQ/PicoRegionSwitch) | Offline on-headset CN / Global app switcher with isolated dual-region data banks |
| **PicoUSB-Quiet** *(this repo)* | Suppresses PICO OS app-switch prompts and USB confirmation flashes on USB re-attach |

## Community

Join the Pico-Enhance community for help, discussion, and release announcements.

<a href="https://discord.gg/ueSEydeVD8"><img src="https://img.shields.io/badge/Discord-Join%20Pico--Enhance-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Join Pico-Enhance on Discord"></a>

**QQ group:** 1129699813. Scan the code below with QQ to join.

<img src="assets/community/qq-group-qr.png" alt="Pico-Enhance QQ group QR code" width="240">

## License

Licensed under the [MIT License](LICENSE). `src/native/zygisk.hpp` is vendored under its own license; see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

Part of the **[PicoEnhance](https://wolalaqaq.github.io/PicoEnhance/)** suite ([GitHub](https://github.com/WolalaQAQ/PicoEnhance)).
