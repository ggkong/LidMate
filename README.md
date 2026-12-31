<p align="center"><img src="assets/icon.png" width="105" alt="蓝底金色闪电"></p>
<h1 align="center">合盖助手 · LidMate</h1>
<p align="center">让 MacBook 合盖熄屏后继续运行脚本、下载和计算。拔掉充电器也能用。</p>
<p align="center"><strong>Apple 芯片 MacBook · macOS 14 及以上 · 版本 1.2</strong></p>
<p align="center">
<a href="https://github.com/ggkong/LidMate/releases/download/v1.2/LidMate-1.2-arm64.dmg"><b>下载 DMG</b></a>　·　
<a href="https://github.com/ggkong/LidMate/releases/download/v1.2/LidMate-1.2-arm64.zip">下载 ZIP</a>　·　
<a href="https://github.com/ggkong/LidMate/releases/latest">发行说明</a>
</p>

## 安装

1. 下载上方任一安装包。打开 DMG 后将「合盖助手」拖入「应用程序」。使用 ZIP 时，解压后将应用移到「应用程序」。
2. 从「应用程序」打开合盖助手。它常驻屏幕顶部的菜单栏，点击闪电即可展开面板。
3. 选择「开启合盖运行」。首次使用时，macOS 会请求管理员授权以安装后台服务。应用不会保存管理员密码，日常开关无需重复输密码。升级或重装服务时可能需要再次授权。

> **首次打开前请留意**　此版本采用本地临时签名，未经 Apple 开发者 ID 签名或公证。macOS 可能阻止打开。请核对[安装包的 SHA-256 校验值](https://github.com/ggkong/LidMate/releases/download/v1.2/SHA256SUMS.txt)，仅在信任来源时按 [Apple 的安全打开指南](https://support.apple.com/zh-cn/102445)操作。

## 合盖运行

<p align="center"><img src="assets/panel.png" width="338" alt="合盖助手运行时的菜单栏面板示例"></p>

**实心闪电表示正在运行，空心闪电表示已关闭。** 右键点按闪电即可切换。左键点按可查看运行时间、设置和最近一次合盖的采样结果。

| 选项 | 作用 |
| --- | --- |
| 开盖时保持亮屏 | 只影响打开盖子时的屏幕。关闭后，屏幕按系统设置熄灭，后台任务仍可继续。 |
| 启动助手时自动开启 | 下次打开助手时自动开启合盖运行。 |
| 登录时启动 | 登录后启动助手。和上一项同时打开即可在登录后自动开启合盖运行。 |

仅使用内屏时，合盖后助手会请求熄屏。连接外接显示器时，显示状态交由 macOS 管理。首次使用建议先运行一个可以观察进度的任务，合盖半分钟后再打开，核对任务进度。

## 使用须知

- 使用电池时，电量降至 **20% 或以下**或无法读取电量，助手会停止防休眠。系统报告严重过热时也会停止。请将电脑放在[通风的硬质桌面](https://support.apple.com/zh-cn/102336)上，装包前先停止合盖运行。
- 熄屏和锁屏相互独立。离开电脑前可按 **Control + Command + Q** 锁屏。需要操作桌面或等待人工确认的任务仍可能暂停。
- 请保持运行任务的应用或终端打开。助手无法在关机、注销、系统强制休眠或电池耗尽后维持任务，也不会自动重启失败的任务。在线服务仍需网络连接。

## 停止、恢复与卸载

点击「停止合盖运行」或退出应用，后台服务会尝试恢复正常睡眠。应用异常退出或与服务失去联系时，服务也会尝试恢复。若其他工具已禁用睡眠，助手不会接管该设置。

如果提示后台连接失败，请检查「系统设置 → 通用 → 登录项与扩展」中的后台权限，或从面板左下角的齿轮菜单中选择「重新授权辅助服务」。

卸载前先停止合盖运行，关闭「登录时启动」，从齿轮菜单选择「移除辅助服务」。按系统提示完成后，退出并删除应用。

---

此仓库仅提供安装包和使用说明。请从 [Releases](https://github.com/ggkong/LidMate/releases) 下载名称以 **LidMate** 开头的安装包。GitHub 自动生成的 Source code 压缩包仅包含本页文档及配图。
