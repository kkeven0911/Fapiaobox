# 发票匣子 · Windows 桌面版发布页

本仓库只发布 Windows 桌面版安装包、更新清单和更新日志，不包含源代码。

> 官网 [fapiaoxiazi.com](https://fapiaoxiazi.com) 提供官网直链下载；GitHub 与 GitCode 提供备用安装包。
>
> 当前安装包暂未做代码签名，Windows SmartScreen 可能提示“未知发布者”。请核对下方 SHA-256 后再安装。

## 下载

当前最新版本：**v2.24.1**

- 官网（推荐）：[fapiaoxiazi.com](https://fapiaoxiazi.com)（点击即下载，不跳转）
- GitHub：[FapiaoBox-Setup-2.24.1.exe](https://github.com/kkeven0911/Fapiaobox/releases/download/v2.24.1/FapiaoBox-Setup-2.24.1.exe)（完整安装包，202.6 MB）
- GitCode 国内下载：[v2.24.1 发行版](https://gitcode.com/ssssss33/FapiaoBox/releases/tag/v2.24.1)（完整安装包）
- 所有版本：[GitHub Releases](https://github.com/kkeven0911/Fapiaobox/releases)

## 校验

- SHA-256：`59e8ba1c7b1cb790f555192f3f9013eb1269f1be6329c704cf95d8b5b37a5ac0`
- SHA-512：`VHeR3yHdukAlKl8MncoMp2zEnS2YIdVwqO/PljNQmFOVrUa33Jn8PQJ+qTX5ZYtGIbh4DX8vg52hnO+6ynz87g==`
- 大小：212465753 字节

每个 Release 附带 `latest.yml`，其中包含安装包的 SHA-512。如需手动核对，可在 PowerShell 中执行：

```powershell
Get-FileHash .\FapiaoBox-Setup-2.24.1.exe -Algorithm SHA256
```

## 安装

1. 下载 `FapiaoBox-Setup-2.24.1.exe`；
2. 关闭正在运行的发票匣子（包括托盘里的进程）；
3. 运行安装包，按提示覆盖安装；
4. 覆盖安装通常保留原安装目录中的数据、备份和设置。升级前建议先复制整个安装目录（至少 `data`、`bak`、`config`）。

## 问题反馈

- 邮箱：dorothywild368@gmail.com
- 反馈时请附上版本号、操作步骤和截图；请勿发送发票原件、身份证号或邮箱授权码。

## 版权

© 2026 发票匣子 · 保留所有权利。本仓库仅用于发布二进制安装包和更新信息。
