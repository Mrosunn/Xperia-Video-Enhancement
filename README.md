# 图像与视频增强

**Xperia 1 III · Android 13**　2.9.159-extra　|　MroSung

在索尼图像质量设定中调整视频、静态图片与屏幕亮度，横屏播放时自动减少黑边。

适配机型：XQ-BC72 国行，固件 61.2.G.0.72A。组件：`com.xperia.videoenhancementplus`。

**[下载本地组装包](https://github.com/Mrosunn/Xperia-Video-Enhancement/releases/download/v2.9.159-extra/Xperia-Video-Enhancement-2.9.159-extra-kit.zip)** · [所需文件及版本校验](https://github.com/Mrosunn/Xperia-Video-Enhancement/blob/v2.9.159-extra/tools/REQUIRED.json)

此附件不能直接安装。下载同一发行页的 `assemble.py`，将自己持有的匹配文件放入 `deps` 目录，使用 Python 3 执行：

```text
python assemble.py Xperia-Video-Enhancement-2.9.159-extra-kit.zip deps output
```

组装只在电脑上进行，所有依赖及成品都要通过 SHA-256 校验，成功后安装 `output/XperiaVideoEnhancement-2.9.159-extra.apk`。

## 功能

- 开启「视频自动全屏」，选择需要的播放器。仅在横屏全屏且识别到可放大画面时生效；播放时可用快捷入口暂停放大。放大会裁去部分边缘，字幕位置因视频而异。
- 打开「处理静态图片」并选择应用，查看同一张图在适屏和放大时的变化。对比图是屏幕显示效果，原文件保持不变。
- 图像质量设定保留 X-Reality 应用白名单、增强演示和额外亮度。需要更亮时打开「额外亮度」，关闭即可恢复。
- 在大师模式下打开实时 HDR，播放符合条件的 HDR 片源。高级设置的 HDR 亮度增强与实时 HDR 是两项不同设置。

## 使用

1. 安装 APK，在支持该模块接口的 LSPosed 中启用模块并保留推荐作用域，重启。
2. 进入「设置 → 显示 → 图像质量设定」，打开高级设定，根据需要选择应用。退出并重新打开目标播放器或相册。
3. 要比较全屏效果，可在同一画面暂停放大再恢复。要停用整个模块，在管理器中取消启用后重启。

此版包含厂商显示组件。完整包仅用于个人恢复。安装版本为 2.9.159-extra；此前确认持续提亮的系统进程加载的是 2.9.158，两版 DEX 与原生库相同，159 更新了文案。本次另核对了前台的全屏和图片效果，没有把所有后台进程记作已重载。

<details><summary>模块推荐作用域</summary>

- `system`
- `com.sonymobile.swiqisystemservice`
- `com.sonymobile.displaybooster`
- `com.sonymobile.colorgamut`

</details>

## 实机画面

**图像质量设定**

<a href="docs/images/quality-entry.png"><img src="docs/images/quality-entry.png" alt="图像质量设定" width="430"></a>

**高级设置全页**

<a href="docs/images/advanced.png"><img src="docs/images/advanced.png" alt="高级设置全页" width="430"></a>

**原比例 · 字幕画面**

<a href="docs/images/subtitle-letterbox.jpg"><img src="docs/images/subtitle-letterbox.jpg" alt="原比例 · 字幕画面" width="800"></a>

**自动全屏 · 同一帧**

<a href="docs/images/subtitle-full.jpg"><img src="docs/images/subtitle-full.jpg" alt="自动全屏 · 同一帧" width="800"></a>

**原比例 · 黑边**

<a href="docs/images/owl-letterbox.jpg"><img src="docs/images/owl-letterbox.jpg" alt="原比例 · 黑边" width="800"></a>

**自动全屏 · 同一帧**

<a href="docs/images/owl-full.jpg"><img src="docs/images/owl-full.jpg" alt="自动全屏 · 同一帧" width="800"></a>

**播放中的快捷入口**

<a href="docs/images/video-shortcut.jpg"><img src="docs/images/video-shortcut.jpg" alt="播放中的快捷入口" width="800"></a>

**适屏 · 图片增强关**

<a href="docs/images/image-fit-off.png"><img src="docs/images/image-fit-off.png" alt="适屏 · 图片增强关" width="430"></a>

**适屏 · 图片增强开**

<a href="docs/images/image-fit-on.png"><img src="docs/images/image-fit-on.png" alt="适屏 · 图片增强开" width="430"></a>

**局部放大 · 图片增强关**

<a href="docs/images/image-zoom-off.png"><img src="docs/images/image-zoom-off.png" alt="局部放大 · 图片增强关" width="430"></a>

**局部放大 · 图片增强开**

<a href="docs/images/image-zoom-on.png"><img src="docs/images/image-zoom-on.png" alt="局部放大 · 图片增强开" width="430"></a>
