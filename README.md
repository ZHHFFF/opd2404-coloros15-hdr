# OPD2404 ColorOS 15 HDR / ProXDR

## 中文

面向国行一加平板 Pro（OPD2404，ColorOS 15.0.0.1301）的 LSPosed 模块与实机验证记录。

### 文件

- [日常版 APK](OPD2404-HDR-1301-release.apk)
- [Kotlin 与 Gradle 源码包](lsposed_pad_hdr-source.zip)
- [实机分析与验证记录](ANALYSIS.md)

### 已验证功能

- 相册 Ultra HDR / Gainmap 显示、ProXDR 按住显示 SDR 并在松开后恢复 HDR。
- Hills HDR10 视频的 SDR 白点分离与停播回落。
- Hills Dolby Vision 使用硬件解码器输出 10-bit PQ，进入 Dolby 场景倍率。
- 场景倍率为照片 2.3×、杜比视界 2.0×、HDR10 / HLG 1.6×。20–90 nits 设定亮度间做黑位保护，380 nits 以上使用软拐点并逼近 540 nits 上限。
- release 构建关闭日常诊断日志。保留初始化状态和异常日志。

### 安装

1. 安装 APK。
2. 在兼容的 LSPosed 管理器启用模块，并勾选“系统框架”和“相册”。
3. 重启设备。

适用固件限定为 OPD2404 ColorOS 15.0.0.1301。源码包未包含签名密钥。该设备构建使用本地调试证书签名，更新安装时须沿用同一签名。

## English

An LSPosed HDR module and on-device verification notes for the China-market OnePlus Pad Pro (OPD2404, ColorOS 15.0.0.1301).

### Files

- [Release APK](OPD2404-HDR-1301-release.apk)
- [Kotlin and Gradle source archive](lsposed_pad_hdr-source.zip)
- [Device analysis and test record](ANALYSIS.md)

### Verified behavior

- Gallery Ultra HDR / Gainmap rendering and ProXDR press-and-hold SDR comparison, with HDR restored on release.
- SDR white-point separation during Hills HDR10 playback and brightness recovery after playback.
- Hills Dolby Vision hardware decoding with 10-bit PQ output and Dolby scene tier selection.
- Scene gains are 2.3× for photos, 2.0× for Dolby Vision, and 1.6× for HDR10 / HLG. A low-light protection curve applies from 20 to 90 nits. A soft knee above 380 nits approaches the 540-nit ceiling.
- The release build suppresses routine diagnostic traces while retaining hook startup and error logs.

### Installation

1. Install the APK.
2. Enable the module in a compatible LSPosed manager and select “System Framework” and “Gallery”.
3. Reboot the device.

This build targets OPD2404 running ColorOS 15.0.0.1301. The source archive excludes the signing key. The APK uses the local debug certificate for signature continuity during update installs.
