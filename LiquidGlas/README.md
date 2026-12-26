# LiquidGlas - iOS Control Center Liquid Glass Effect

## ✨ Features

- 🌊 **Liquid Glass Effect** - Stunning glassmorphism on Control Center panel
- ⚙️ **Customizable Settings** - Adjust opacity, blur, gloss level, corner radius
- 🎨 **Color Tint Support** - Customize the glass color appearance
- 💎 **Smooth Animations** - Fluid transition effects
- 🔢 **Volume / Brightness Percentage** - Live percentage on Control Center sliders

## 📥 Installation

### Method 1: Cydia Saurik Repository

apt-get install liquidglas

### Method 2: Direct Installation

1. Download .deb package from GitHub Releases
2. Install using Cydia Impactor or Sileo
3. Reboot your device after installation

## ⚙️ Configuration Settings

| Setting | Description | Default Range |
|---------|-------------|---------------|
| 启用液态玻璃效果 | 开启或关闭玻璃效果 | 开 / 关 |
| 玻璃透明度 | 控制透明度 | 0 - 100% |
| 玻璃模糊度 | 控制背景模糊强度 | 0 - 50px |
| 高光强度 | 控制玻璃表面反射强度 | 0 - 100% |
| 圆角大小 | 调整控制中心面板圆角 | 0 - 100px |
| 玻璃色调 | 设置玻璃自定义颜色 | #2563eb（蓝色） |

## 🔢 音量 / 亮度百分比显示

控制中心音量、亮度滑条上会叠加实时百分比（`LGPercentageDisplay.m`）：

- 数值取自公开 API：`AVAudioSession.outputVolume` 与 `UIScreen.mainScreen.brightness`，拖动时即时刷新；读不到时回退到滑块自身的 `value`。
- 通过运行时类名识别 CC 滑块，不依赖私有头文件、不 hook 私有方法，兼容 iOS 15~18 的不同类名。
- 0.4s 低频刷新 + 系统通知即时刷新；控制中心不可见时几乎零开销，不会持续占 CPU。
- 竖条显示在顶部内嵌，横条显示在右侧；白色半粗体 + 轻阴影，不拦截触摸事件。

新增设置项（偏好域 `com.wang7799.liquidglas`）：

| 设置 | Key | 默认 |
| --- | --- | --- |
| 音量和亮度百分比总开关 | `showPercentage` | 开 |
| 音量百分比 | `showVolumePercentage` | 开 |
| 亮度百分比 | `showBrightnessPercentage` | 开 |
| 找不到滑条时的保底浮层 | `showFallbackHUD` | 开 |
| 百分比字号 | `percentageFontSize` | 12 (9~24) |
| 音量图标颜色 | `volumeIconColor` | `#007AFF` |
| 亮度图标颜色 | `brightnessIconColor` | `#FFD60A` |

> 百分比模块由 macOS CI 编译。推送源码后，`.github/workflows/build-percentage.yml` 会将 universal dylib 合入 payload 并产出 deb 构建产物；不要用仓库里旧的 `extra/` 模块发布新功能。
>
> 图标颜色独立于百分比开关；可输入 `#RRGGBB`。旧的 `sliderIconColor` 仍兼容，只有在未单独设置颜色时才作为统一回退色。

### v1.0.3 修复：百分比不显示

- 窗口枚举改为 `UIWindowScene.windows` + `keyWindow` + 旧 `windows` 去重 —— iOS 15+ 的控制中心常挂在 scene 上，旧的 `UIApplication.windows` 拿不到它的视图。
- 亮度/音量变化通知到达时立即重新扫描视图树（拖动滑条必然触发），不再等定时器。
- 放宽滑条识别：类名继承链、无障碍标签、父视图链、尺寸启发式。
- 完全找不到滑条时，在最上层窗口显示 1.2 秒的「音量/亮度 xx%」浮层作为保底；看到浮层即说明模块已被注入。
- 日志前缀 `[LiquidGlas]`，可用 `idevicesyslog` / `oslog` 查看 `loaded, windows=...`、`found volume slider: ...`、`fallback HUD: ...`。

**安装后必须 respring（或 ldrestart）**，dylib 的 constructor 只在进程加载时执行一次。

### v1.0.5 性能与可见性

- 去掉 0.5 秒整棵视图树轮询，改为事件驱动 + **2 秒轻量心跳**；扫描用 `class_getName` + `strcasestr` 做 C 字符串匹配，不再为每个视图分配 `NSString`、不再对无关视图做 KVC 异常探测；扫描深度 12、节点预算 3000、事件扫描 1 秒节流。
- 浮层从 `UIVisualEffectView`（实时模糊）换成普通半透明 `UIView`，去掉持续 GPU 模糊开销 —— 这是发热的主要来源之一。
- 控制中心可见期间**常驻显示**「音量 xx% / 亮度 xx%」浮层（8 秒生命周期，控制中心可见时持续延长），不再依赖识别私有滑条类名或先拖动滑条；识别到滑条时仍额外叠加数字。
- 保留 respring 后的「LiquidGlas 已加载 ✓」横幅，用于判断注入是否成功。日志前缀 `[LiquidGlas]`。

### v1.0.6 修复真正的根因 + 彩色图标

v1.0.2~1.0.5 的代码其实**从未在正确的进程里执行**：filter plist 只注入 `com.apple.springboard` / `SpringBoard`，而 iOS 17+ 的控制中心滑条属于独立的 `com.apple.controlcenter` 进程；constructor 里还有一道 bundle 判断把它挡掉。这版：

- filter plist 与 `AxsLiquidGlas.plist` 同时注入 `com.apple.springboard` + `com.apple.controlcenter`；模块不再按 bundle id 自我拦截（只跳过 chronod / WidgetRenderer / ClockAngel 这类扩展进程）。
- 用 `NSClassFromString` + `class_replaceMethod` 事件驱动 hook `CCUIContinuousSliderView` 的 `layoutSubviews` / `setValue:`，取代整棵视图树轮询；1 Hz 的 `dispatch_source` 只做有预算的类名发现，且在主队列。
- 数值以 `AVAudioSession.outputVolume` / `UIScreen.brightness` 为准，私有 `value` 只作 `@try` 保护的回退，并用 `maximumValue` 区分 0..1 与 0..100 量程。
- **彩色图标**：`LGGlyphScore` 在滑条子树里定位 glyph，`colorizeSliderIcons` 控制染色，私有颜色 setter 全部 `respondsToSelector` + `@try` 保护；`UIView + masksToBounds` 的填充层被排除，轨道/填充永不上色，避免鬼影描边。
- 领域模型：`LGSliderDescriptor` 表 + `LGPercentageController` 单一状态所有者（NSMapTable），新增第三种滑条只需加一行表项和一个设置单元。

新增设置：`colorizeSliderIcons`（默认开）和旧版统一颜色 `sliderIconColor`。v1.2.3 起可分别设置 `volumeIconColor`、`brightnessIconColor`；未设置单独颜色时仍兼容旧的统一颜色。日志 `[LiquidGlas]`。

### v1.1.1 降低发热与中文界面

- 设置面板中的主要选项已统一为中文。
- 滑条识别完成后停止发现心跳；后续数值变化由系统通知和滑条事件驱动。
- 低功耗模式或设备进入严重/危急温度状态且控制中心未显示时暂停发现计时器。
- 发现心跳由 1 秒调整为 2 秒，在未识别到滑条时仍只执行有预算的轻量扫描。

### v1.1.2 修复百分比未显示

- 控制中心显示时，即使 SpringBoard 处于 inactive 或低功耗/高温状态，也继续执行必要的滑条发现。
- 不再过滤非普通级别的窗口，兼容控制中心使用独立浮层窗口的系统版本。
- 没有控制中心窗口时仍暂停发现，滑条识别完成后停止计时器。

### v1.1.3 百分比总开关

- 在控制中心设置面板增加“显示音量和亮度百分比”开关，默认开启。
- 关闭后同时隐藏滑条百分比与未识别滑条时的保底浮层；重新开启后恢复显示。

### v1.1.4 保底显示与图标颜色

- 只有启用的百分比标签确实附加并可见时才隐藏保底浮层；未显示的类型改由系统音量/亮度值补充显示。
- 音量图标默认蓝色，亮度图标默认红色。

### v1.1.5 查找独立控制中心窗口

- 控制中心窗口类名无法直接识别时，有预算地扫描所有可见窗口，兼容 RootHide 下使用独立高层窗口的控制中心。

### v1.1.6 适配独立控制中心进程

- 在 `com.apple.controlcenter` 进程中直接使用可见应用窗口进行百分比发现，不再依赖系统窗口/视图类名；保留 SpringBoard 中的有预算扫描。

### v1.1.7 修复 RootHide 架构兼容

- 百分比模块同时包含 arm64 和 arm64e 架构切片，匹配 RootHide 插件并避免在 arm64e 设备上无法注入。
- 打包时校验两个架构切片，缺失时停止生成 deb。

### v1.1.8 修复 SpringBoard 低电量状态崩溃

- 改为从 `NSProcessInfo` 读取低电量状态，避免向 `SpringBoard` 发送不支持的 selector 并触发安全模式。

### v1.1.9 调整通透玻璃材质默认值

- 保留 Clear 通透模式，适度加强边缘折射与高光、降低背景扩散，并小幅提高取样质量。
- 只修改偏好设置默认值，不覆盖用户已保存的材质偏好。

### v1.2.0 侧边音量 HUD 百分比

- 按机身侧边音量键时，在系统音量 HUD 旁显示当前音量百分比；控制中心内原有的滑块百分比保持不变。
- 百分比放在弹性动画滑块外，避免改动或遮挡系统 HUD 的动画层级。
- 仅在系统音量变化时进行有预算的 HUD 查找，并短暂显示读数；不增加常驻轮询。
- 控制中心音量图标默认为蓝色、亮度图标默认为红色，轨道和填充色不受图标染色影响。

### v1.2.1 修复侧边音量 HUD

- 在 SpringBoard 的弹性音量滑块事件上直接识别音量 HUD，避免只依赖控制中心视图发现流程。
- 延长短时、有次数上限的 HUD 查找，兼容音量弹层的入场动画。
- 在音量 HUD 背后添加原生超薄材质和浅色边缘，并让百分比徽标也使用半透明模糊材质。
- 材质仅在 HUD 出现时创建，不启用常驻扫描。

### v1.2.2 音量 HUD 圆角

- 将连续圆角和裁切应用到弹性音量 HUD 容器，让原有底色、填充和材质都遵循相同圆角。
- 优先选择符合音量条尺寸的最小弹性容器，避免影响更大的父视图。

### v1.2.3 图标独立配色与稳定材质默认值

- 增加音量、亮度图标独立十六进制颜色设置；原有统一颜色设置继续兼容，单独颜色优先。
- 图标配色不再依赖百分比总开关，关闭数字后仍保留图标颜色。
- Clear 模式默认改为质量 0.70、折射 0.90、模糊 0.75、高光 0.35，减少运动场景边缘闪烁并降低渲染负担；不覆盖已有保存设置。
- LiquidGlass27 核心渲染器为预编译组件，本版本通过安全默认参数缓解闪烁，不能替代对渲染器本身的帧同步修复。

### v1.2.4 亮度图标黄色默认配色

- 音量图标默认蓝色（`#007AFF`），亮度图标默认黄色（`#FFD60A`）。
- 新默认值不覆盖已保存的颜色；需要时可在偏好设置中手动修改亮度颜色。

### v1.2.5 修复控制中心图标着色

- 为旧版控制中心的滑块小图标增加兼容识别，并将它们作为模板图像着色。
- 未找到图像视图时也尝试滑块自身支持的图标颜色接口。

### v1.2.6 修复音量读数延迟与图标重置

- 在滑块 `setValue:` 回调中直接使用系统传入值，绕过音量服务值的更新延迟，百分比随拖动及时刷新。
- 每次布局后确认图标当前图像和 tint，系统重设图标时重新应用用户颜色。

### v1.2.7 修复连续滑动更新与旧版图标识别

- 增加监听控制项 `valueChanged` 事件的路径；即使控制中心不调用滑块 `setValue:`，拖动时也刷新读数。
- 按每个滑块实例读取量程，避免音量和亮度共用控件类时串用另一滑块的量程。
- 扩大旧版控制中心图标查找深度，并继续穿过裁剪容器搜索 glyph。

### v1.2.8 修复滑块填充容器内的图标识别

- 图标扫描不再因轨道/填充容器而中断；跳过容器本身的着色候选，同时继续搜索其内部的图标视图。
- 加深视图树搜索，适配 iOS 17 控制中心滑块的嵌套结构。

## 🔄 Troubleshooting

### Effect not appearing?

1. Ensure Control Center is enabled in Settings
2. Reboot your device after installation
3. Check if the tweak loaded correctly via Cydia → Packages

### Visual glitches?

1. Update to the latest version
2. Clear Cache: rm -rf /var/cache/com.lqtg.LiquidGlass
3. Uninstall and reinstall the tweak

## 📦 Build from Source

需要 macOS + Theos（Windows 无法编译 iOS tweak，可用 GitHub Actions 的 macOS runner）：

```bash
make clean package THEOS_PACKAGE_SCHEME=rootless FINALPACKAGE=1   # 无根 /var/jb
make clean package THEOS_PACKAGE_SCHEME=roothide FINALPACKAGE=1   # 隐根，需 roothide/theos
```

`Makefile` 已把 `LGPercentageDisplay.m` 加入 `LiquidGlas_FILES`，并链接 `AVFoundation`。
编译产出的 `LiquidGlas.dylib` 需替换 deb payload 中对应 dylib 后重新打包（仓库根目录 `build_debs.py`）。

## 🔧 Technical Details

- Architecture: arm64 (iOS 14+)
- Framework Dependencies: UIKit, QuartzCore, Substrate
- Process Injection: ControlCenterSpringBoard
- Dynamic Libraries: LiquidGlass27.dylib, BGRenderServer.dylib, BGWidgetRenderer.dylib

## ⚠️ License

This project is licensed under the GPL-3.0 License - see LICENSE file for details.

---

Made with ❤️ by LQTG