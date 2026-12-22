# ZoneFlip 1.0.2

[中文](#中文) · [English](#english)

![ZoneFlip](Resources/icon-preview.png)

## 中文

在 macOS 菜单栏或独立窗口切换中国和美国时区。双击 ZoneFlip 可重新显示窗口。修改的是整台 Mac 的系统时区，日历、浏览器和终端都会受到影响。

### 安装与升级

1. 在 [Releases](https://github.com/fanxuejun0906-create/zoneflip/releases) 核对版本号，下载 **v1.0.2** 下的 `ZoneFlip.zip`。如果还没有该版本，请使用下方的源码构建方法。
2. 退出正在运行的 ZoneFlip，解压后把 `ZoneFlip.app` 放入「应用程序」。本项目使用本地签名，没有 Apple 开发者公证。请核对下载来源和发布页校验值。
3. 打开应用，点击「全部菜单与设置」。需要自动跟随时，勾选「跟随出口 IP 自动切换」，按提示安装免密助手。开机启动可单独勾选。

**已使用 ZoneFlip Window 1.0.2 的用户**可以继续使用。正式版沿用 `com.jennie.zoneflip`，窗口测试版使用独立偏好设置。请只运行一个版本。迁移前在测试版关闭开机启动并退出，迁移后重新确认跟随选项。两版共用免密助手。

### 自动跟随

- 启动、唤醒及运行期间每两分钟向 `https://ipinfo.io/json` 查询。首次检测或目标时区变化时，约 8 秒后复核目标时区。连续两次结果一致才采用新目标。
- 中国出口对应上海。美国出口支持 `America/New_York`、`America/Chicago`、`America/Denver`、`America/Los_Angeles`。其他结果或请求失败时保持当前时区。
- 「立即检测并同步」可提前检查。关闭跟随后「立即检测出口 IP」只查询。切换后程序再读取系统时区，窗口显示结果。开启跟随时，手动选择可能在下次检查时被覆盖。
- 自动跟随会尝试关闭 macOS 按位置设定时区，避免定位覆盖 IP 选择。停用跟随后可以在「系统设置 → 通用 → 日期与时间」恢复定位。自动校时可保持开启。
- 如果切换异常，先看窗口的状态提示，检查免密助手、系统定位设置、是否同时运行两个版本，以及分流规则是否让应用与浏览器使用不同出口。

### 权限与隐私

自动跟随需要安装 `/usr/local/libexec/zoneflip-tz` 和 `/etc/sudoers.d/zoneflip`。安装需管理员授权，允许 admin 组通过固定参数免密运行该助手。可在菜单中卸载。手动切换可以不安装助手，改为按次授权。

查询时 ipinfo.io 可见出口 IP。应用读取 IP、城市、国家和时区，在本机偏好中保留最近一次出口摘要。仅手动切换且不主动查询时不需要联网。

### 从源码构建

安装 Xcode 命令行工具后，在仓库根目录运行：

```bash
bash scripts/build.sh
```

将 `dist/ZoneFlip.app` 拖入「应用程序」。支持 macOS 11+，通用构建包含 Apple Silicon 和 Intel。卸载正式版前先关闭登录启动，按需卸载助手，再退出应用并将其移入废纸篓。

## English

ZoneFlip changes the system time zone on macOS 11+ from a menu bar item or a standalone window. Reopen the app to bring the window back. Download `ZoneFlip.zip` from the [v1.0.2 release](https://github.com/fanxuejun0906-create/zoneflip/releases) or run `bash scripts/build.sh` with Xcode Command Line Tools and copy `dist/ZoneFlip.app` to Applications. The universal build is ad-hoc signed and not notarized. Run only one copy. The separate ZoneFlip Window test build has its own preferences.

Optional IP following checks ipinfo.io at launch, on wake and every two minutes. It confirms a new target after about eight seconds and checks the system zone after applying it. Supported targets are Shanghai for CN and New York, Chicago, Denver and Los Angeles for matching US time zones. Unknown results or lookup failures leave the system zone unchanged. Manual overrides can be reversed on the next check.

Following requires the privileged helper. Its sudoers rule allows admins to use fixed commands without a password. Remove it from the menu if no longer needed. Following tries to disable location-based time zone selection. Restore it manually in System Settings after disabling follow mode. IP lookups reveal the exit IP to ipinfo.io and save the latest IP and location summary locally. Manual changes alone work offline.

[MIT License](LICENSE)
