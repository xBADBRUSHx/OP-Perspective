# OP Perspective 2.1.2

在 Photoshop 里校准透视、搭建空间参考，把构图直接用到绘画中。

[下载完整 ZIP](https://github.com/xBADBRUSHx/OP-Perspective/releases/download/v2.1.2/OP_Perspective_v2.1.2_Release_Bundle.zip) · [使用指南](https://xbadbrushx.github.io/OP-Perspective/) · [发布说明](https://github.com/xBADBRUSHx/OP-Perspective/releases/tag/v2.1.2)

Windows · Photoshop 2019–2027

- **免费 Basic**　经典、正交、等距鱼眼和球极鱼眼四种投影，新增透视尺和快速网格。无需注册或联网激活。
- **Pro**　用基础形体、人物和 Loomis 头球搭建构图，支持透视匹配、阵列、径向阵列和镜像。可写入 Photoshop 图层，与 Blender 交换场景、联动相机和分层输出。
- **移动工具栏**　在 HUD 按钮上按住 Shift + Alt 拖动中键。按住 Shift + Alt 双击中键可恢复默认位置。在「设置 → 交互 → HUD 默认位置」选择四角。

## 安装

使用图层输出时，请在安装器里勾选「安装 Photoshop 图层写入模块」，将模块更新至 0.1.11。图层输出需要 Photoshop 24.4 或更高版本。

**首次安装、重装或从 2.1.x 升级**　保存作品，关闭 Photoshop 和 Blender。完整解压 ZIP，直接运行 `OP_Perspective_Setup_v2.1.2_Release.exe`，跳过清理。

**从 1.x、Lite 或 2.0.x 迁移**　先备份作品和旧资料，关闭 Photoshop 和 Blender。完整解压 ZIP，双击 `清理工具\一键清理.cmd`，清理完成后运行安装器。旧场景不会自动导入。

**清理工具仅用于旧版迁移或安装故障排查。** 它会移除本机识别到的所有 OP Perspective 版本和共享写入桥，备份并重置设置和场景，保留授权及设备身份。OP 素材目录中的图片和 OP Blender 插件目录里的脚本也会移入备份。按 Win + R，输入 `%LOCALAPPDATA%\OPPerspective-Cleanup-Reports` 查看备份。

## English

[Download the Windows bundle](https://github.com/xBADBRUSHx/OP-Perspective/releases/download/v2.1.2/OP_Perspective_v2.1.2_Release_Bundle.zip) · [Bilingual guide](https://xbadbrushx.github.io/OP-Perspective/)

Basic works offline without registration. Pro adds perspective matching, 3D references, layer output and optional Blender integration.

Save your work and close Photoshop and Blender. Extract the full ZIP. For a new install, reinstall or 2.1.x update, run Setup directly. For Lite, 1.x or 2.0.x, back up your work and run **一键清理.cmd** in **清理工具** before Setup. The cleanup tool removes all detected OP Perspective installations and shared writeback components, backs up settings and scenes, and resets them. Skip it for routine updates.

For layer output in Photoshop 24.4 or later, select the Photoshop layer writeback module in Setup to update it to 0.1.11.

The public guide mirrors the installed guide. This repository contains user documentation and releases.
