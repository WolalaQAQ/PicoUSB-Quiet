<div align="center">

# PicoUSB-Quiet

**在 PICO OS（Android 10）上消除 USB 设备重新接入时的「退出当前应用」弹窗和 USB 确认面板闪烁。**

<p>
  <a href="https://github.com/WolalaQAQ/PicoUSB-Quiet/releases"><img src="https://img.shields.io/github/v/release/WolalaQAQ/PicoUSB-Quiet?include_prereleases&style=flat-square&label=Release" alt="Release"></a>
  <img src="https://img.shields.io/badge/Platform-PICO%20OS%20(Android%2010)-0078D4?style=flat-square" alt="Platform">
  <img src="https://img.shields.io/badge/Root-Magisk%2027%2B%20%7C%20Zygisk-00AF9C?style=flat-square" alt="Magisk">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-green?style=flat-square" alt="License"></a>
  <a href="https://wolalaqaq.github.io/PicoEnhance/"><img src="https://img.shields.io/badge/Suite-PicoEnhance-0A24FF?style=flat-square" alt="PicoEnhance"></a>
</p>

<p>
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

<p>
  <a href="#解决什么问题">解决什么问题</a> ·
  <a href="#支持的应用">支持的应用</a> ·
  <a href="#安装步骤">安装步骤</a> ·
  <a href="#自定义-rulestxt">rules.txt</a> ·
  <a href="#卸载">卸载</a> ·
  <a href="#工作原理">工作原理</a> ·
  <a href="#构建与发布">构建与发布</a> ·
  <a href="#社区">社区</a>
</p>

</div>

---

## 解决什么问题

PICO 4 只有一个 Type-C 接口。使用 USB 扩展坞时，每次插拔充电线都会触发所有 USB 设备重新枚举。系统会拉起为 `USB_DEVICE_ATTACHED` 注册了 Activity 的辅助应用（如 Cymple Link、Paper 眼追等），导致 PICO OS 产生两种打扰：

1. **「退出当前应用」确认框**：SystemExt 将辅助 Activity 判定为前台应用切换，要求你退出正在运行的 VR 应用。
2. **约 0.2 秒的 2D 面板闪烁**：即便消除了退出弹窗，PICO 自己的 `UsbConfirmActivity` 仍会在每次插入时闪现一下——它会自动点确认，但从不勾选「总是使用」。

PicoUSB-Quiet 在 `system_server` 内分两层消除这两种打扰，**不使用任何方法 hook，也不修改任何 APK**。

| 规则层级 | 作用 | 持久化位置 |
|---|---|---|
| **Activity 规则** | 在 `PackageManagerService` 内存中将目标 Activity 标记为对话框类窗口（`pico.vr.position` 设为 `system_dialog` / `global_dialog` / `near_dialog`），SystemExt 会直接放行，不再弹退出提示。 | 仅在内存中；卸载模块并重启后自动还原。 |
| **USB 默认规则** | 首次检测到匹配的 USB 设备时，通过系统自带的 `setDevicePackage` 将应用设为该设备的默认处理程序（「总是使用」），后续直接跳过 `UsbConfirmActivity`。 | 系统标准 USB 设置文件（`/data/system/users/0/usb_device_manager.xml`）。 |

## 支持的应用

| 应用 | 内置规则 | 状态 |
|---|---|---|
| **Cymple Link**（`com.example.cymple_link`） | Activity + USB 默认（来自其 `device_filter.xml` 的 6 组 VID:PID） | **已验证**（PICO 4 Pro、PICO OS 5.13.7、Cymple Link 1.9.4 / 1.9.5） |
| **Paper 眼追扩展坞**（`com.bridge.papertracker`） | 仅 Activity | **未实机测试**（维护者没有 Paper 硬件）。包名和类名参考自 [hhhbwc/pico-paper-noplug-dialog](https://github.com/hhhbwc/pico-paper-noplug-dialog)，让该 Activity 免弹窗正常启动；因缺少 Paper 的 USB VID:PID，未附带 USB 默认规则，欢迎通过 Issue 反馈实测情况。 |

Paper 规则在 `rules.txt` 中默认开启，未安装 Paper 时会被自动忽略；如需关闭，删除对应行即可。

## 使用要求

- **Android 10 的 PICO 头显**（`SDK 29`，已在 PICO 4 Pro / PICO OS 5.13.7 上验证）。在其他 Android 版本上助手会拒绝启动。
- 已 root，**Magisk 27+** 且**已开启 Zygisk**（`arm64`）。

## 安装步骤

1. 前往 [Releases](https://github.com/WolalaQAQ/PicoUSB-Quiet/releases) 下载 `PicoUSB-Quiet-v<版本>.zip`，并对照 `SHA256SUMS.txt` 校验文件。
2. 打开 **Magisk -> 模块 -> 从本地安装**，选择该 ZIP，安装完成后**重启头显**。
3. *（可选）*通过 ADB 确认模块已正常启动：
   ```sh
   adb logcat -s PicoUSB-Quiet
   ```
   正常会看到类似输出：
   ```text
   PicoUSB-Quiet: started with 2 target(s), 1 usb rule(s)
   PicoUSB-Quiet: com.example.cymple_link/... position far -> system_dialog ok
   ```

> [!NOTE]
> **第一次**接入匹配的 USB 设备时，面板仍可能闪一次——模块正是在这时学习该设备并写入默认处理应用（日志显示 `default handler for usb ...`），之后每次插拔就会完全安静。系统按具体设备（含序列号）保存默认设置，更换另一块硬件时首次接入同样会闪一次。

## 自定义 `rules.txt`

规则文件位于头显 `/data/adb/modules/pico_usb_quiet/rules.txt`，添加其他 USB 辅助应用无需重新编译模块，编辑后重启生效。

```text
# Activity 规则：<包名> <Activity 类名或 .相对名> <position>
#   position = system_dialog | global_dialog | near_dialog
com.example.cymple_link com.example.cymple_link.UsbDeviceAttachedActivity system_dialog

# USB 默认规则：usb-default <包名> <vid:pid> [<vid:pid> ...]   （十进制或 0x 十六进制）
usb-default com.example.cymple_link 1027:24577 1155:22336 4292:60000 6790:29987 1204:516 12346:4097
```

- **查找应用的 Activity**：运行 `adb shell dumpsys package <包名>`，查找声明了 `android.hardware.usb.action.USB_DEVICE_ATTACHED` 过滤器的 Activity。
- **查找设备的 VID:PID**：查看应用的 `device_filter.xml`（十进制），或在设备接入时用 root 读取 `/sys/bus/usb/devices/*/idVendor` 与 `idProduct`（十六进制，写入时加 `0x` 前缀）。
- **模块升级**：升级新版时会自动保留你编辑过的 `rules.txt`；若新版默认规则有变化，会另存为同目录的 `rules.txt.new`。

## 卸载

在 Magisk 中移除 **PicoUSB-Quiet** 并重启即可，所有内存中的 Activity 修改都会随之还原。已经写入系统的 USB 默认处理应用会无害地保留在 `/data/system/users/0/usb_device_manager.xml` 中；若想一并清理，可删除其中的对应 `<preference>` 项，或在系统设置中清除该应用的默认设置。

---

## 工作原理

```mermaid
flowchart LR
    Zygisk["Zygisk 加载器（module.cpp）"] -->|仅限 system_server| Boot["等待 sys.boot_completed"]
    Boot -->|InMemoryDexClassLoader| Helper["QuietServer（每秒轮询）"]
    Helper --> PMS["PMS.mPackages -> pico.vr.position"]
    Helper --> USB["UsbService.setDevicePackage"]
    PMS --> Quiet1["不再弹出「退出当前应用」"]
    USB --> Quiet2["不再闪现 UsbConfirmActivity"]
```

- **`src/native/module.cpp`**：Zygisk 模块在非 `system_server` 进程中会立即自我卸载。在 `system_server` 内读取 root 拥有的 `classes.dex` 与 `rules.txt`，等待 `sys.boot_completed=1` 后通过 `InMemoryDexClassLoader` 加载并调用 `org.picousbquiet.QuietServer.start(rules)`。
- **`src/java/org/picousbquiet/QuietServer.java`**：后台守护线程每秒巡检一次：(1) 通过反射调用 `IExtActivityInfo.updateAppFeature` 修改 `PackageManagerService.mPackages` 中匹配 Activity 的 `pico.vr.position`（同时保留原有的 `pico.vr.app.prop`）；(2) 对新接入的匹配 USB 设备调用一次 `UsbService.setDevicePackage`。Activity 修改在开机或应用安装/更新后约 1 秒生效；若固件中缺少预期反射成员，助手会记录一次日志并自动停用。

## 构建与发布

需要 **PowerShell 7（`pwsh`）**、**JDK 17**，以及装有 `ndk;26.1.10909125`、`cmake;3.22.1`、`platforms;android-35`、`build-tools;35.0.0` 的 **Android SDK**。

```powershell
$env:ANDROID_SDK_ROOT = 'C:\path\to\sdk'
$env:JAVA_HOME = 'C:\path\to\jdk17'
pwsh -File tools/build.ps1                                   # -> dist/PicoUSB-Quiet-v<版本>.zip
pwsh -File tests/check-package.ps1 -ZipPath dist/PicoUSB-Quiet-v<版本>.zip
```

发布时，更新 [`module/module.prop`](module/module.prop) 中的 `version` 和 `versionCode`，提交后推送标签 `v<版本>`。GitHub Actions（`.github/workflows/release.yml`）会自动校验标签与版本号一致、构建并检查确定性 ZIP，然后随 `SHA256SUMS.txt` 一并发布到 Release（带 `-` 后缀的标签，例如 `v1.1.0-rc.1`，会标记为预发布）。

## Pico-Enhance 生态

| 项目 | 作用 |
|---|---|
| [VD-PicoEnhance](https://github.com/WolalaQAQ/VD-PicoEnhance) | PICO 端 Virtual Desktop 手追、透视、码率与分辨率解锁及多项体验增强 |
| [PicoET-Enhance](https://github.com/WolalaQAQ/PicoET-Enhance) | PICO 4 Pro 真实瞳孔、左右眼独立表情、90/90 Hz 追踪、头显端后处理调节与局域网相机广播 |
| [PicoFacialBridge](https://github.com/WolalaQAQ/PicoFacialBridge) | PICO 头显到 PC 的眼动与面部追踪数据桥接 |
| [UnifiedPicoModule](https://github.com/WolalaQAQ/UnifiedPicoModule) | PC 端接收 PICO 眼追与面捕数据的 VRCFaceTracking 模块 |
| [VRCFT-Enhance](https://github.com/WolalaQAQ/VRCFT-Enhance) | VRCFaceTracking 低延迟轮询与完整快照一致性补丁 |
| [PicoRegionSwitch](https://github.com/WolalaQAQ/PicoRegionSwitch) | PICO 头显离线国区 / 全球区应用切换与双区数据隔离 |
| **PicoUSB-Quiet**（本仓库） | 消除 PICO 扩展坞 USB 重连时的退出应用弹窗与确认框闪烁 |

## 社区

使用求助、交流和版本更新通知，欢迎加入 Pico-Enhance 社区。

<a href="https://discord.gg/ueSEydeVD8"><img src="https://img.shields.io/badge/Discord-Join%20Pico--Enhance-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="加入 Pico-Enhance Discord"></a>

**QQ 群：** 1129699813，用 QQ 扫描下方二维码即可加入。

<img src="assets/community/qq-group-qr.png" alt="Pico-Enhance QQ 群二维码" width="240">

## 许可证

采用 [MIT 许可证](LICENSE)。`src/native/zygisk.hpp` 按其自身许可证引入，详见 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

---

属于 **[PicoEnhance](https://wolalaqaq.github.io/PicoEnhance/)** 开源增强套件（[GitHub](https://github.com/WolalaQAQ/PicoEnhance)）。
