# 一加平板 Pro OPD2404 · ColorOS 15.0.0.1301 HDR 分析

## 实机结论

- 设备为国行 OPD2404，项目号 23927，SM8650，Android API 35，显示版本 `OPD2404_15.0.0.1301(CN01)`。内屏 2120 × 3000，物理 ID `4630946941668558211`。
- SurfaceFlinger 的 HWC dump 已上报 Dolby Vision、HDR10、HLG、HDR10+，与 DisplayManager 的 `[1, 2, 3, 4]` 一致。HDR 亮度元数据为最大 **540.0**、最大平均 **270.10236**、最小 **0.2047 nits**。系统屏蔽类型列表为空。基线画面下实际送给合成器的目标亮度和 SDR 白点都是 **133.57 nits**。
- 540 nits 是固件当前上报的 HDR 亮度元数据。厂商背光 LUT 末级 2047 对应约 846.09 nits，框架 HBM 另有 900 与 950 nits 环境光目标。三种数据来自不同路径，标称约 900 nits 不能据此直接写入 HDR 能力元数据。需要测光和原生配置消费者才能确认应改的亮度值。
- 当前系统相册为已更新的 **16.32.38 / 16032038**。预装相册 **15.75.3 / 15075003** 另行拉取，混淆符号不同。模块相册 Hook 绑定实际运行版。
- 上次手机方案验证过 Dolby EDR 名单与普通 HDR 名单是两条路线。本次复用精确签名、构建身份校验、事件驱动和逐层验证的方法，并从此前本地 `corner-exo-source` 工程借鉴 legacy LSPosed 元数据、`compileOnly` 和独立打包结构。所有下述点位取自本平板。

## 提取和复核

当前工作区的 `extracted/` 保存了完整 getprop、185 份匹配文件名的 XML、额外的 Dolby codec XML、两份相册 APK、`oplus-framework.jar`、`oplus-services.jar`、`services.jar`、`framework.jar`、屏幕基线 dump 和可读的显示 HAL 库。拉取范围包含指定的三个目录，并扩展到承载 ColorOS 显示策略的 `/my_product/vendor/etc` 等目录。ADB shell 对部分无关 SELinux/工程配置和两个原生可执行体的读取受限。分析对实机 DEX 做了方法级反汇编与调用链核对，另用 aapt2 核对相册资源。

| 实机文件 | SHA-256 |
| --- | --- |
| Gallery3d.apk | `20d0fa5cf80a54205ea30267e6748bb1c300ee83bd0042360c00be9a064b9487` |
| Gallery3d-factory.apk | `5ccdc4fe6f6e9c22ad3bc22eef17b55bc2113921535ec54f8bbecafd7aa94441` |
| oplus-framework.jar | `e3e5a7ed0ad55dbf560af7c0b38573deec2f9b68eb490fab76e06339891280b3` |
| oplus-services.jar | `2c259d1535fb2f1c7c2596ee1c57b2fb6814b67f7bd1a18584016d96df968651` |
| services.jar | `a75512e9317389f01ebede39612ba1047f245440d9ab46cf9fc9a433e1e50d60` |
| framework.jar | `6c1d9ea5b3c1c2cb8f0136f6082be2362ee8f9304bd4907f24d89d1277d02c65` |

## 属性和 XML

| 键或文件 | 1301 的证据 |
| --- | --- |
| `ro.surface_flinger.has_HDR_display` | 已为 `true`。`libSurfaceFlingerProp.so` 包含此属性，无需再写。 |
| `ro.vendor.oplus.dolby_vision_dpu` | 已为 `1`，HWC 的 DV 声明已经存在。 |
| `vendor.display.disable_sdr_dimming` | 已为 `0`。未找到它控制 540 nits 元数据的证据。 |
| `vendor.display.enable_hdr10_gpu_target`、`vendor.display.force_tonemapping` | 当前为 `0`、`1`。涉及渲染策略，未找到它们能修正元数据的证据。 |
| `ro.surface_flinger.enable_sdr_dimming` | 属性访问层有符号，getprop 无该键。该事实不能证明当前 1301 的合成器执行相同的属性分支。 |
| `persist.sys.feature.localhdr_version`、`persist.sys.feature.uhdr.support`、`persist.sys.feature.dolby_vision_app` | getprop 均未列出。分别由 `com.oplus.view.OplusEdrUtils.getLocalHdrVersion(): int`、`isUHDRSupport(): boolean`、`getDolbyEdrVersion(): int` 读取，缺省为 0 / false / 0。它们门控 OEM API 或应用路径，设置这些键无法证明 HWC 实现对应场景。另有 `persist.sys.feature.localhdr_secondary_display_support`，它还要求折叠屏开关。 |
| `debug.camera.proxdr.supported.forced` | 相册 `rw9$p2.invoke(): Boolean` 所读调试项，默认 false。相机功能与显示解码应独立验证。 |
| `/my_product/etc/permissions/oplus.product.display_features.xml` | 有 `oplus.software.display.screen_gloablehbm_support`、`local_hbm_support`、`dolby_enhance_v1_rm_support`、`peak_brightness_test_support`、`lhdr_only_dimming_support`。提取的同类文件未发现显式的 `oplus.software.display.hdr_enhance_brightness_support` 或 `oplus.software.display.dolby_enhance_v1_support`。 |
| `oplus.product.feature_video_unique.xml` | 已宣告 `oplus.video.hdr10_support`、`oplus.video.hdr10plus_support`，也出现在 `pm list features`。 |
| `/my_product/vendor/etc/display_brightness_app_list.xml` | 版本 20250805，没有 `hdr_enhance_method`。框架仍含解析代码及 RUS 更新入口 `multimedia_display_brightness_app_list`。保留文件现有温控、相册亮度与其他策略。 |
| `/my_product/vendor/etc/multimedia_display_feature_config.xml` | 版本 20250717。存在画质、帧率等策略，未找到上次手机使用的 `OplusDolbyVision` feature。文件含 `disableHdrScreenshot`，与播放资格不同。 |
| `/odm/etc/media_codecs_dolby_vision.xml` | 声明 `c2.qti.dv.decoder` 与 `c2.qti.dv.decoder.secure`。具体 Profile、播放器选轨与流媒体发流资格仍需用样片验证。 |
| `/vendor/etc/displayconfig/` | 三份 `display_id_*.xml` 均不匹配当前物理 ID。DisplayManager 实际加载 `<config.xml>`，`mHbmData`、`mSdrToHdrRatioSpline` 和 `mHdrBrightnessData` 均为 null。其他面板 XML 的 `sdrHdrRatioMap` 不能移植到此屏。 |
| `display_brightness_config_csot-novatek.xml`、QDCM NT36532 JSON | 原机 Java 亮度配置含 LCD 的实机曲线。QDCM 含 HDR/HBM color-mode 标定，未验证它是 `desiredMaxLuminance=540` 的配置源。 |

## 相册的精确点位

相册内部 `com.oplus.aiunit.vision.kpb.J6(String, boolean): java.lang.Boolean` 是接口。实现是 `com.oplus.aiunit.vision.xo5.J6(String, boolean): java.lang.Boolean`，由 `yo5.c(String, boolean, boolean): boolean` / `yo5.d(String, boolean, int): boolean` 间接调用。设置页 `com.oplus.gallery.settingpage.SettingsHdrImageActivity$ProXDRFragment.onCreatePreferences(android.os.Bundle, String): void` 也直接查询该接口。

- `feature_is_support_camera_proxdr` 是设置/预览调用方实际查询的键，底下另有相机能力存储键 `is_camera_proxdr_supported`。部分设置代码另读平板/布局相关的 `qw9.a` 与 `rw9.Z1`，没有找到一个可全局改写且仅影响 HDR 的机型开关。
- `feature_is_support_local_hdr` → `nug.s0(): boolean` → `nug$s1.invoke(): Boolean` → `t98.d(): int` → `OplusEdrUtils.getLocalHdrVersion(): int`。局部 HDR 能力取决于版本值大于 0。
- `feature_is_support_ultra_hdr` → `nug.E3(): boolean` → `nug$m9.invoke(): Boolean` → Android 15 分支调用 `OplusEdrUtils.isUHDRSupport()`。`feature_is_support_local_hdr_only` → `nug.F0(): boolean`，用于将 OEM LHDR-only 与 UHDR 分开。`feature_is_support_hdr_image_only_dimming` → `nug.B2(): boolean`，核对的是产品里的 `lhdr_only_dimming_support` 路径。
- `local_hdr_switch_read` / `local_hdr_switch` 是现有增强开关的查询和通知键。`feature_is_support_brighten_compare` 控制附加比较 UI。
- `com.oplus.gallery.photo_page.ui.section.brighten.PhotoBrightenSection.X(PhotoBrightenSection): void` 取当前照片 Drawable，经 `u17.a(Drawable): Bitmap`、`et2.i(Bitmap): Gainmap` 和 `f0b.a(Gainmap): float` 读 headroom。它用相册自身的比值范围，调用 `android.view.Window.setDesiredHdrHeadroom(float): void`。`bk1.b(): boolean` 在 SDK > 34 时为真。`PhotoBrightenSection$m.b(): void` 是退出高亮回调。
- 相册现有 Android Gainmap 通路可作为独立验证目标。JPEG Ultra HDR 实图应保持 Bitmap 上的 Gainmap。旧私有 ProXDR 文件可能要求 OEM LHDR，需另拿兼容样片验证。

## 视频的精确点位

以下类均来自本机 `oplus-services.jar`，包前缀是 `com.android.server.display`。

| 方法 | 作用 |
| --- | --- |
| `OplusSmartBrightnessController.updateSupportedFeatureState(): void` | 经 `com.oplus.content.OplusFeatureConfigManager.hasFeature(String): boolean` 读取 `oplus.software.display.hdr_enhance_brightness_support`，保存至 `mEnhanceHDRBrightnessSupport`。 |
| `OplusFeatureHDREnhanceBrightness.getAppPkgs(OplusDisplayBrightnessConfig): java.util.List` | 从 `mEnhanceHDRBrightnessInfoList` 汇总各项 `mAppList`。RUS 更新时同样调用。 |
| `OplusFeatureHDREnhanceBrightness.existInHdrAppList(String): boolean` | 对 `mAppPkg` 执行包名匹配。 |
| `OplusFeatureHDREnhanceBrightness.onAppEnter(String): void` / `onAppExit(String): void` | 进入时依包名取各应用的 factor 和阈值，保存状态并检查实际 HDR。退出时结束提亮。 |
| `OplusFeatureHDREnhanceBrightness.checkIsPlayingHDR(): void` | 通过 SurfaceFlinger 原有 Binder 事务 21012 查询 HDR 状态。原厂判定要求 HDR 状态为 1、命中应用、剩余电量 >20%、节能模式关闭。 |
| `OplusSmartBrightnessController.getHDRBrightness(int, int, int): int` | 经 feature 字段与拦截点决定是否使用 `OplusFeatureHDREnhanceBrightness.enhanceBrightness(int, int, int): boolean`。 |
| `OplusFeatureEdrEnhanceBrightness.calculateDolbyVisionEnhanceFactor(float, float): float` | Dolby EDR 亮度算法的候选点位，以实机方法表复核为准。算法入口无法替代上游 HDR 识别或 native 包策略。 |

在 `services.jar` 中，`LocalDisplayAdapter$LocalDisplayDevice` 从 `SurfaceControl.DynamicDisplayInfo.hdrCapabilities` 接收 HWC 能力，再经 `DisplayDeviceInfo` 到 `DisplayInfo`。实机 `framework.jar` 的 `Display.getHdrCapabilities(): Display.HdrCapabilities` 依据当前 mode 和用户手动禁用类型列表构造返回，当前方法里没有播放器包名判断。现有上报和实际 HDR 提亮应分别验证。

## 修改边界

可在 Java 侧验证的是普通 HDR 增亮门槛与相册 Android Gainmap 分支。固件现有 HWC 已宣告所有四种格式。尚未证实一个可安全修改的 HDR peak 属性，也未定位这版受限的 SurfaceFlinger / HWC 原生可执行体里的独立 Dolby EDR 包过滤点。因此保留 540 nits 的真实固件返回，Magisk / KernelSU 目录留空属性集，Java 模块独立测试。普通 HDR 与 SDR 白点能否分离、Dolby 播放实际表现、旧私有 ProXDR 兼容性需要在平板启用模块后逐项测量。

参考 [Android 混合 SDR/HDR 合成](https://source.android.com/docs/core/display/mixed-sdr-hdr)、[Android 15 SurfaceFlinger](https://android.googlesource.com/platform/frameworks/native/+/refs/heads/android15-release/services/surfaceflinger/SurfaceFlinger.cpp) 与 [LSPosed 默认作用域](https://github.com/LSPosed/LSPosed/wiki/Module-Scope)。

## 按手机工程结构对齐

补充消息里路径仍是占位符。附件目录下定位到 `gt5-pro-hdr-home-aevin-documents/work/corner-exo-source`。实际参考了根级 Gradle 插件声明、app 级 Android 配置、`assets/xposed_init`、`xposedscope`、`HookEntry` 和手机 HDR 类的作用域/构建身份校验及单次诊断日志。手机源码用 `XposedBridge.log` 内联输出，没有独立的通用 OplusFeature/AppFeature 工具类。平板工程沿用日志写法，将其归到 `ModuleLog`，并以 `HookSupport` 封装精确签名解析和单 Feature 键覆盖。项目仍保留 Android 35、Kotlin 和平板专用签名。

相册设置入口 `SettingsActivity$SettingFragment.onCreatePreferences(Bundle, String): void` 接受 `feature_is_support_local_hdr` 或 `feature_is_support_ultra_hdr` 任一为真。平板实现选择后一条原厂路径。照片页 `akh.invoke(): Boolean` 为 `ijh.t(): boolean` 读同一键。实际颜色模式经过 `hj5.p7(Window, boolean): boolean`，模块只在 `PhotoBrightenSection$m.c(): boolean` 和 `photo_page.ui.section.brighten.b.invoke(): void` 的已确认调用中拦截无 Gainmap 的 HDR 请求。退出回调 `PhotoBrightenSection$m.b(): void` 与 `PhotoBrightenSection.O(): void` 负责恢复。

普通视频 Hook 在 `onAppEnter(String)` 扩展 `mAppPkg` 资格，保留原厂列表项及各自策略。额外应用使用测试系数 **1.25** 和厂商类初始温度阈值 **40**。这是对原厂普通 HDR 算法的输入，不是面板标定值。系统端仍用原厂 HDR 状态检测和各项亮度限制。LCD 的 846.09 nits LUT 末级、约 900 nits 目标与 540 nits 声明的区别见首节。

## 初版 0.1 交付验证

测试 APK 实际以 Kotlin 2.1.20 编译并打包，`apksigner` 验证 v3 签名通过。核对了 APK 里的 `HookEntry`、legacy 元数据、14 项推荐作用域及 API 35 清单。主机测试确认新增包名判定保留原厂项，也覆盖 B 站和 Hills。SHA-256 为 `635c6a0cfa685c975986167c503c812fe779ac283c587d3cbc790366fe694f75`。此次只进行了 ADB 读取和本机构建，平板安装、LSPosed 激活、样片播放和亮度测量均未执行。

## 0.2 测前验证

2026-11-20 用 Gradle Wrapper 8.11.1、JDK 17、SDK 35 执行 `:app:assembleDebug` 成功。构建使用原调试签名，APK v2 签名通过校验。已在 OPD2404 上通过 `adb install -r` 安装 0.2（versionCode 2），设备端与本地 APK 的 SHA-256 同为 `74b5116eef270768e1333829055f36b9fba46f3e77f0d9aa6c9f5000b91b14be`。待在 LSPosed 启用模块并重启。

安装后、激活前的 HDR 数据见 `OPD2404-preactivation-HDR.txt`。SurfaceFlinger 当前目标亮度与 SDR 白点均为 133.57 nits。亮度模式已经为手动，读数为 868 / 1798，约为手动范围的 48%。ColorOS 拒绝 shell 直接写入 `screen_brightness_mode`，归一化亮度命令执行后读数也仍为 868。DCIM 下 MP4 为 H.264 BT.709 SDR，JPEG 未检测到标准 Gainmap。

## 0.2 激活后的实机遥测

- 重启后 `sys.boot_completed=1`，进程 `lspd` 正在运行。手动亮度维持 868 / 1798，桌面显示目标和 SDR 白点均为 133.57 nits。
- **相册 Ultra HDR**。用户看到局部高光提亮。LSPosed 同次开机的相册进程记录了 `feature_is_support_ultra_hdr` 被开启以及 `Gainmap headroom 4.0` 请求。确认采样时系统相册在前台，5 份采样中的显示目标和 SDR 白点均为 133.57 nits，未见独立 PQ 图层。相册曾记录低质量 Gainmap 缓存被清理。视觉现象与应用层 Gainmap 渲染相容，但 headroom 请求是比值，不能据此认定面板背光上升。
- **MX Player**。原片的 HEVC SPS 确认为 BT.2020 / PQ，含 Mastering Display Colour Volume。MX 的实际输出是 `RGBA_8888_UBWC / 0x08810000`，包名命中 `whiteApp=true`，普通 HDR 状态为 0。播放窗口设置 `screenBrightnessOverride=734.20306`，显示目标和 SDR 白点降到约 102.85 nits。此轮可用于定位 MX 的输出路径，无法用于衡量提亮系数。
- **Hills ExoPlayer HDR10**。将相同片段无损转成普通 MP4 后，10 份采样抓到 `Y_CBCR_420_TP10_UBWC / 0x11c60000`。18:22:18，ColorOS 仍报 `isPlayingHDR=0 whiteApp=true battery=95`。18:25 用户自己的 HDR10 片源也复现，确认轮 10/10 份均为相同的 10 位 PQ 图层。两轮显示目标和 SDR 白点都维持 133.57 nits。用户无法仅凭肉眼确认视频局部高光是否分离。
- **Dolby Vision Profile 5 测试片**。本地文件确认为 `dvh1`，含 RPU。Hills 一度初始化 `c2.qti.dv.decoder`，随后 ExoPlayer 退出、切回 mpv。用户报告这段测试片播放卡顿。17 份采样中的显示目标与 SDR 白点均为 133.57 nits，播放面稳定后为 8 位 `RGBX_8888_UBWC / 0x08810000`。这一轮没有获得持续的 Dolby HDR 输出。用户随后切到自己的杜比片源，Hills ExoPlayer 持续启用 `c2.qti.dv.decoder`（3832 × 1600），SurfaceFlinger 持续收到 `Y_CBCR_420_TP10_UBWC / 0x11c60000`。采样时屏幕目标与 SDR 白点仍都为 133.57 nits，未测到独立 EDR 提亮。解码器日志实际读取 `/odm/etc/dolby/dolby_vision.cfg`，它和 `/odm/etc/dolby/display/dolby_vision.cfg` 都声明 OPD2404 的 Dolby 色调映射目标 `Tmax=570`。该值与 HWC 的 540 nits 元数据、厂商背光 LUT 和实际测光分别记录。

**下一处 Hook 的实机依据**。优先定位 `com.android.server.display.OplusFeatureHDREnhanceBrightness.checkIsPlayingHDR(): void` 的信号输入。1301 的原生事务 21012 返回 0 时，真实 10 位 PQ 图层仍在 HWC 输出。可先挂只读诊断，实测内屏 `DisplayControl.getPhysicalDisplayToken(long): IBinder` → `SurfaceControlHdrLayerInfoListener.register(IBinder): void` → `onHdrInfoChanged(IBinder, int, int, int, int, float): void`。只有确认回调能稳定反映 HDR 图层进入和退出之后，才把它接到普通 HDR 检测的备用输入，保留前台、低电量、节能、温控和退出恢复。1.25 系数暂缓修改。本次正常 PQ 轮次还没有跨过内容检测门槛，暂时无法判断提亮后 SDR 白点是否会与面板目标分离。

**Hook 验证**。平板导出的 LSPosed 模块日志确认系统框架和相册的 Hook 均安装成功。系统提亮开关字段写入、前台包名放行、相册 Feature 及 Gainmap headroom 请求均有命中日志。没有发现本模块的异常记录。其他未单独打点的回调（如离开照片时恢复 headroom）不能逐个确认。摘录见 `OPD2404-stage2-hooks.txt`。

## 0.3 实现与安装

- 内屏物理 ID `4630946941668558211` 由 `DisplayControl.getPhysicalDisplayToken(long): IBinder` 转为 token，在 `OplusFeatureHDREnhanceBrightness.init(OplusSmartBrightnessController): void` 后注册 `SurfaceControlHdrLayerInfoListener`。回调提供图层数、最大图层尺寸、flags 和 ratio。视频信号要求正的数量、宽度和高度，照片信号要求有限且大于 1 的 ratio。状态进入和退出通过厂商 Handler 安排一次检测与亮度重算，沿用原厂 `enterEnhanceBrightness()`、`exitEnhanceBrightness()` 和会合并消息 11 的 `sendUpdateBrightness()`。
- 1301 的 `checkIsPlayingHDR(): void` 通过 `mIsPlayingHDR` 保存结果。补充信号仅在原生字段为 0、命中前台应用、交互状态有效、电量大于 20%、未开启省电且没有触发系统或厂商温控时提交。亮度计算仍走原厂算法、温控上限和动画。当前 1.25 系数只用于未配置原厂增益的额外应用，未绕过 HWC 限值或写入绝对 nits。
- 相册的设置入口查询 `feature_is_support_brighten_compare`，`ijh.v()` 更新对比控件的可见性，`ijh.j(): boolean` 判断焦点图像能否比较，`BrightenCompareComponent$c.onTouch(View, MotionEvent): boolean` 将按下、抬起和取消传给 `PhotoBrightenSection$k.invoke(int): void`。0.3 开启对应能力并将缺省比较设置置为开启，保留原厂页面、内容与省电判断。按下时请求 headroom 1.0，抬起或取消则恢复照片原有范围。
- 私有 LHDR 区域解码由 `kkd$a.invoke(): Boolean` 允许进入，`kkd.request()` 仍检查图片的 LHDR 位再构造 `yjd`。原厂 `yjd.e(Rect, BitmapFactory.Options, boolean)` 读取掩模及元数据，`ttb.c(Bitmap, Bitmap, byte[]): Gainmap` 调用 `UHdrConverter.localHdrToUltraHdr`。成功时记录转换日志。
- Gradle `:app:assembleDebug` 成功，信号判定六种主机用例通过。新版 APK 的签名证书与平板原装 0.2 一致，隐藏 API 声明及 Xposed API 未打入 APK。ADB 已确认平板安装 **0.3 / versionCode 3**，设备 APK 与本地 SHA-256 一致，安装前后 boot ID 和 system_server PID 相同。等待用户重启后测内屏回调、物理目标亮度和退出回落。

## 0.3 重启后验证

- 2026-11-20 22:24，新 system_server PID 3354。此轮手动亮度原值是 777，桌面显示目标及 SDR 白点均为 111.43 nits。
- 22:24:19，Hills ExoPlayer 的 10 位 PQ 测试片触发一层 HDR，尺寸 2997 × 2120、flags 0、ratio 为 Infinity，走图层计数条件。厂商查询仍报 0，0.3 的替代输入命中后 `OplusSmartBrightnessController` 把背光等级从 777 改到 888。播放期间 10 个样本均记录显示目标及 SDR 白点为 **138.95 nits**，约高 24.7%。22:24:50 播放结束，收到零图层事件，重算并回到 **111.43 nits**。这组数据验证了背光目标升降，两路亮度目标在 HDR 期间仍相等。采样值来自 SurfaceFlinger，未使用外部测光仪。
- 22:25:26 与 22:25:28，相册样张分别触发 1 层、3000 × 2120、ratio 4.0，替代输入和重算均有命中，退出时状态清零。3 秒间隔采样中截获一次 **126.75 / 126.75 nits**，其余为基线 **111.43 / 111.43 nits**。未确认持续提亮或按压时的亮度变化。
- 用户确认相册「ProXDR 效果对比」开关已开，照片页仍无按钮。冷启动相册确认 `Gallery hooks ready`、Ultra HDR 功能键命中，暂无对比按压日志。继续验证 `PhotoBrightenSection.P(View)` 是否实例化按钮，以及 `ijh.v()` 的可见性结果如何经 `w43.invoke(Boolean)` 分派给 `BrightenCompareComponent`。仅设置能力键和缺省开关未覆盖实际测试入口。此轮未更换版本，未复测私有 LHDR 样张或独立 Dolby EDR。

## 0.4 实现与安装

- 相册原厂 `PhotoBrightenSection.P(View)` 在初始化阶段先看 `ijh.p()`，随后还会按外部查看入口和参数决定是否创建 `BrightenCompareComponent`。`ijh.v()` 另按 `U` 开关、焦点资源、呈现状态、节能和交互状态更新可见性，由 `w43.invoke(Boolean)` 分派。已确认是多层入口和时序判断，0.3 现场未单独采到具体挡住该样张的分支。已核对的两段方法没有按 LCD、OPD2404 型号或仅私有 LHDR 的条件直接排除按钮。
- 0.4 在照片页绑定真实焦点媒体与 `jth.i()/o` 的已解码 Gainmap，用内容、页面和焦点事件维持会话。开关已开启时，待图像就绪再用 `vs_proxdr` 补建原生控件。布局没有可用原生入口时，备用按钮复用 `PhotoBrightenSection$k.invoke(int)` 的比较动作。按压使用 1.0 headroom，释放恢复图像原有范围，失焦或离开恢复此前窗口值。私有 LHDR 继续走 1301 相册解码器及原厂转换，转换成功的有效 Gainmap 进入同一路径。
- `OplusSmartBrightnessController.getBrightness(int,int,int,int): Pair` 可内联 `getHDRBrightness(int,int,int): int`。0.4 在精确亮度调用方反优化且输出 Hook 安装完成后才让新放行应用使用 **1.8×**，否则保留 1.25×。用实际基准和原厂光度映射对 HDR 新增亮度做 **540 nits** 钳制，当前未提亮值用作 SDR 锚点。原厂后续亮度限制保持生效。
- `LocalDisplayAdapter$BacklightAdapter.setBacklight` 会根据映射和标志选择紧凑下发或显式亮度重载。0.4 仅在当前 HDR 内屏、具备显式 `SDR level/nits, panel level/nits` 参数且两路原本近似相等时，尝试写入当前基准 SDR nits。紧凑下发保留原厂流程。没有把 111.43 nits 固定写入，也没有凭 LCD 类型推定 HWC 是否接受分离。实机 `mSdrToHdrRatioSpline=null`，这一点解释了为何普通路径没有 AOSP 的映射支撑，但不能证明厂商重载必然合并。参考 [AOSP 混合 SDR/HDR 合成](https://source.android.com/docs/core/display/mixed-sdr-hdr)。
- `OplusFeatureEdrEnhanceBrightness$EdrListener.onEdrInfoChanged(...)` 和 `calculateDolbyVisionEnhanceFactor(float,float): float` 确认是独立 Dolby 分支。第二个浮点参数由原厂 `getNitFromBrightness` 流入，返回值再乘以该基准 nits。对实际已进入的杜比分支，在安全条件下将较弱的原厂因子补到 1.8× 或新增 540 nits 上限中较低者。原厂已有更高因子时保留其结果。独立 EDR 活动期间抑制普通备用增益以避免叠加。只输出 PQ 的 Dolby 播放仍可走已验证的普通图层入口。未强开杜比厂商特性或修改配置。
- `:app:assembleDebug` 成功，7 个亮度钳制和 Dolby 增益主机用例通过。APK 签名与实机原装 0.3 相同，设备已安装 **0.4 / versionCode 4**，设备 APK 与本地 SHA-256 均为 `4bb5b497a290cd481603847d575f1a2878ffcf13142a0818133e1dbbb1cff945`。安装前后 boot ID 和 system_server PID 一致。等待重启后验证照片会话、两路亮度值和独立 Dolby EDR。

## 0.4 重启后验证与相册修订

- 2026-11-20 22:44，system_server PID 3358，手动亮度 777，显示目标和 SDR 白点基线均为 **111.43 nits**。同一段 Hills HDR10 使用 10 位 PQ。代码记录原厂普通 HDR 查询仍为 0，内屏备用信号命中后，厂商背光等级由 777 升到 1094，显式亮度下发收到当前 SDR 基准。稳定期 9 次采样均为 **199.92 / 111.43 nits**（显示目标 / SDR 白点，约 1.79×）。停播后经过动画回到 **111.43 / 111.43 nits**。这两项都是 SurfaceFlinger 目标值。
- 初版 0.4 的照片会话可以维持 **199.92 / 111.43 nits**。但用户报告仍无按钮，ADB 界面树和截图也均未找到。原生 `BrightenCompareComponent` 的显示请求日志不能证明它实际绘制出来。
- 同版相册修订（`versionCode=5`）仅改为在照片窗口挂载可见的 **PROXDR** 按钮，沿用相册原生长按回调。Gradle 构建、同证书验签、ADB 更新、设备 APK 哈希核对通过。只重载相册进程，系统亮度 Hook 与运行中的 system_server 保持原状。
- 实机界面树确认右下角按钮可点击。ADB 自动长按 6 秒，松开后继续采样，再退出。按前 **199.92 / 111.43 nits**，按住两份采样均为 **111.43 / 111.43 nits**，松开后的两份采样恢复为 **199.92 / 111.43 nits**，退出回到 **111.43 / 111.43 nits**。实测样张触发真正的 Android Gainmap，未单独验证私有 LHDR 解码源。

- 22:50:48，Hills 在用户自己的杜比视界片源上启用 `c2.qti.dv.decoder`（3832 × 1600），HWC 合成层为 10 位 PQ。进入时普通图层备用信号命中，稳定期的采样为 **199.92 / 111.43 nits**。本轮未看到独立 Dolby EDR 因子命中日志，验证的是杜比硬解输出及普通 HDR 提亮。
- 相册修订 APK 的 SHA-256 为 `61b47e35ad49c35e8b1330cefd389c91559b142bc119561b1b1e6cf5c882e812`。对应的 APK、源码和运行证据已在 outputs 更新。

## 0.4 场景曲线版（versionCode 6）

- 复用已实测分离的 SDR 白点下发、原厂温控以及相册 PROXDR 长按。照片依据大于 1 的有限 Gainmap ratio 归入 2.3×。视频图层配合前台活跃杜比解码归入 2.0×。其余 HDR10/HLG 视频归入 1.6×。图层离开时回到 1.0×，在适用的下发重载中继续使用当前未提升的光度作为 SDR 白点。
- 基准不高于 20 nits 使用 1.2×，20 至 90 nits 线性插值，90 nits 起使用本档倍率。原始目标大于 380 nits 时使用 `380 + 160 * (1 - exp(-(raw - 380) / 160))`。用 1301 原厂光度映射在安全范围内找整数背光等级，并保留原厂后续限制。若基准已经高于曲线输出，则保留基准亮度。曲线控制面板目标和 headroom，像素级滚降交给系统原生 tone mapper。参考 [AOSP 混合 SDR/HDR 合成](https://source.android.com/docs/core/display/mixed-sdr-hdr)。
- 以原生媒体资源观察器的 busy/idle、前台变化和 HDR 图层事件合并触发一次读取。只用 `media.resource_manager` 当前进程段中、由前台 PID 持有的 `c2.qti.dv.decoder[.secure]` 且带活跃视频资源的记录。历史指标和设备静态支持能力均不用于分档。资源观察器不可用时使用 HDR 图层与资源授予事件触发读取。无定时轮询。参考 [Android 15 媒体资源服务实现](https://android.googlesource.com/platform/frameworks/av/+/refs/heads/android15-release/services/mediaresourcemanager/ResourceManagerService.cpp) 与 [媒体资源观察器的冻结接口](https://android.googlesource.com/platform/frameworks/av/+/f0d367c52c89a78378ee14b36259b5a71c938eff/services/mediaresourcemanager/aidl_api/resourceobserver_aidl_interface/1/android/media/IResourceObserverService.aidl)。
- 主机通过场景优先级、暗部端点、软拐点、1,617 组上限检查及杜比前台资源筛选。`:app:assembleDebug` 成功，经 `adb install -r` 安装到 OPD2404。设备端签名与本地及上一版相同，实机 APK 与本地 SHA-256 同为 `5f868db575809eeca253c7e19e35e50ee12a7de201b0a44fbc91797e972e11f7`。已核对仍为同一次开机。场景识别、白点关系、光度曲线与视觉效果待重启后共同验证。

## 0.4 场景曲线版重启后验证

- 2026-11-20 23:16，设备实际安装 `versionCode=6`，system_server PID 3303。媒体资源服务确认已注册安全和非安全视频 codec 的 busy/idle 观察器。手动亮度 777，SDR 基线 **111.43 nits**。
- Hills 已知 HDR10 样片输出 10 位 PQ，日志命中 VIDEO，曲线目标约 178.29 nits，SurfaceFlinger 稳定期为 **178.22 / 111.43 nits**（显示目标 / SDR 白点）。停播后回到 **111.43 / 111.43 nits**。
- 同一张带 Gainmap 的相册样张命中 PHOTO，稳定为 **255.84 / 111.43 nits**。界面树检出可点的 PROXDR 按钮。ADB 长按后 **111.43 / 111.43 nits**，松开恢复 **255.84 / 111.43 nits**，退出再次回到基线。
- Hills 用户片源的当前前台 PID 持有在用的 `c2.qti.dv.decoder`，媒体资源段含 `battery/hw-video-codec`。开始时先命中 VIDEO，约 42 毫秒后解码快照确认为 DOLBY，曲线目标约 222.86 nits。确认轮的稳定采样为 **222.76 / 111.43 nits**，合成为 10 位 PQ。独立 Dolby EDR 因子本轮未命中，2.0× 是普通 HDR 路径中由活跃解码会话选出的档位。
- 本轮没有修改平板亮度设置、模块 APK 或固件。20–90 nits 暗部段及 380 nits 上方的软拐点仍是主机曲线验证，本轮未以不同基准亮度在平板遍历，也未使用物理亮度计。

## 日常封版 0.5

- 对日常播放和看图过程的 `traceOnce` 诊断日志改为仅 debug 构建输出。release 构建仍保留模块和子系统 Hook 初始化成功、Hook setup 失败、原生监听注册失败等日志。
- Gradle release 变体关闭 `debuggable`、关闭调试日志并保持未混淆的反射 Hook 类。APK 使用测试期间的本地调试证书签名，以便覆盖更新而不重置 LSPosed 作用域。证书未打包进源码归档。
- `assembleRelease` 成功。输出为 `OPD2404-HDR-1301-release.apk`，versionName 0.5 / versionCode 7。安装前后签名证书 SHA-256 为 `a411dbf2f766d4833f74691987c0dc54a9773d814814847b64386d0d2c5b9aac`。ADB 更新成功，设备端文件 SHA-256 与工作站输出一致，均为 `a3c6f1cbe346ce69f0526332057fcf58a71a4de2f55a9fec97c32f2e62391188`。
- 这轮封版没有重启，也没有再改动 HDR 状态算法。
