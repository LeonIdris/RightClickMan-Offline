# 右键管理 · 离线启动器

**[直接下载 RightClickMan-Offline.exe（Windows x64，约 9.4 MB）](https://github.com/LeonIdris/RightClickMan-Offline/releases/latest/download/RightClickMan-Offline.exe)**

查看和管理 Windows 资源管理器里的右键菜单。这个非官方单文件工具打包了火绒个人版 6.0.13.6 的右键管理组件及配套规则库，无需安装火绒或 Sandboxie，也无需另行下载规则库。

## 怎么用

1. 下载上面的 **EXE** 即可。GitHub 自动生成的 `Source code` 压缩包里没有可运行的程序。
2. 外层启动器未签名，Windows 可能显示“未知发布者”。请先核对下方校验值，确认信任后再双击运行并允许管理员权限。
3. 等待“火绒安全-右键管理”窗口打开。本机测试约需 11 秒，等待时请勿重复启动。
4. 先查看列表，记下要调整的项目和原始状态。建议一次只改一项，再到资源管理器中检查效果。**退出程序不会撤销你对菜单的修改。**

## 使用前请留意

- **兼容性**　已在 Windows 11 x64 上验证菜单列表加载、连续两次启动和正常退出后的清理。尚未实测启用、禁用及恢复菜单项，也未验证其他 Windows 版本。
- **已有火绒配置**　如果系统中已有火绒的机器级注册表项，启动器会停止，以免覆盖原有配置。请勿为启动此工具删除已有配置。
- **临时文件**　运行时会在 `Program Files` 下建立专用临时目录，并写入临时注册表路径供原版组件读取规则库。请用窗口右上角的关闭按钮正常退出，以便清理临时文件、路径和网络限制。
- **离线范围**　启动器通过 Windows 筛选平台阻止本次右键管理进程直接使用 IPv4 和 IPv6 通信，并限制子进程。限制建立失败时不会启动程序。原版组件的网络代码仍保留，限制不覆盖其他系统服务代发的请求。请始终通过下载的单文件启动器运行。

## 核对下载

在下载目录打开 PowerShell，运行以下命令，将结果与对应版本的 [SHA256.txt](https://github.com/LeonIdris/RightClickMan-Offline/releases/latest/download/SHA256.txt) 比较。

```powershell
Get-FileHash .\RightClickMan-Offline.exe -Algorithm SHA256
```

v1.0.0 的 SHA-256 为

```text
597C4CB9D9E7F70882B77D56A136CD6B9466F385BC483B95240DD54B8DFFE7F2
```

[查看发布记录](https://github.com/LeonIdris/RightClickMan-Offline/releases) · [反馈问题](https://github.com/LeonIdris/RightClickMan-Offline/issues)

本项目与火绒官方无隶属关系。火绒组件、规则库、图标及商标的权利归原权利人所有。
