# 右键管理 · 离线启动器

> **推荐使用 [火绒工具箱](https://github.com/LeonIdris/Huorong-Toolbox)**。如果你常用多款工具，下载一个 EXE 就能打开七款工具和修改 HOSTS 入口，还能同时运行不同工具。[直接下载工具箱（Windows x64，约 70.5 MB）](https://github.com/LeonIdris/Huorong-Toolbox/releases/latest/download/Huorong-Toolbox.exe) · [校验文件](https://github.com/LeonIdris/Huorong-Toolbox/releases/latest/download/SHA256.txt)
>
> 只需要本工具？下方仍提供独立版下载。

**[直接下载 RightClickMan-Offline.exe（Windows x64，约 9.5 MB）](https://github.com/LeonIdris/RightClickMan-Offline/releases/latest/download/RightClickMan-Offline.exe)**

查看和管理 Windows 资源管理器里的右键菜单。这个非官方单文件工具打包了火绒个人版 6.0.13.6 的右键管理组件及配套规则库，无需安装火绒或 Sandboxie，也无需另行下载规则库。

## 怎么用

1. 下载上面的 **EXE** 即可。GitHub 自动生成的 `Source code` 压缩包里没有可运行的程序。
2. 外层启动器未签名，Windows 可能显示“未知发布者”。请先核对下方校验值，确认信任后再双击运行并允许管理员权限。
3. 等待“火绒安全-右键管理”窗口打开。本机测试约需 11 秒，等待时请勿重复启动。
4. 先查看列表，记下要调整的项目和原始状态。建议一次只改一项，再到资源管理器中检查效果。**退出程序不会撤销你对菜单的修改。**

## 使用前请留意

- **兼容性**　已在 Windows 11 x64 上验证菜单列表加载、连续两次启动和正常退出后的清理。尚未实测启用、禁用及恢复菜单项，也未验证其他 Windows 版本。
- **离线范围**　启动器通过 Windows 筛选平台阻止本次右键管理进程直接使用 IPv4 和 IPv6 通信，并限制子进程。限制建立失败时不会启动程序。原版组件的网络代码仍保留，限制不覆盖其他系统服务代发的请求。请始终通过下载的单文件启动器运行。

## 多开与升级

不同工具现在可以同时打开，同一工具仍限一个窗口。请先退出旧版，把需要同时使用的工具更新至 v1.1.0。文件粉碎 v1.0.0 可继续使用。

已在本机验证七个窗口同时响应、启动项管理关闭后重开，以及全部正常退出后的清理。请正常关闭窗口，最后退出的工具会清理共享临时目录和注册表路径。检测到不兼容的火绒配置时会停止启动，请保留原配置。

设置和记录可能保存在 %ProgramData%\LocalUtilityData\Shared-v11，旧版设置不会自动迁移。

## 核对下载

在下载目录打开 PowerShell，运行以下命令，将结果与对应版本的 [SHA256.txt](https://github.com/LeonIdris/RightClickMan-Offline/releases/latest/download/SHA256.txt) 比较。

```powershell
Get-FileHash .\RightClickMan-Offline.exe -Algorithm SHA256
```

v1.1.0 的 SHA-256 为

```text
508584712AA4849B04B9146A82DF07E58FBF29FC06D85B79981F26C80E10AF07
```

[查看发布记录](https://github.com/LeonIdris/RightClickMan-Offline/releases) · [反馈问题](https://github.com/LeonIdris/RightClickMan-Offline/issues)

本项目与火绒官方无隶属关系。火绒组件、规则库、图标及商标的权利归原权利人所有。
