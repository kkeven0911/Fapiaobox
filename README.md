# 发票匣子 · Windows 桌面版发布页

本仓库只发布 Windows 桌面版安装包、更新清单和更新日志，不包含源代码。

> 官网 [fapiaoxiazi.com](https://fapiaoxiazi.com) 提供官网直链下载；GitHub 与 GitCode 提供备用安装包。

## 下载

当前最新版本：**v2.26.0**

- 官网（推荐）：[fapiaoxiazi.com](https://fapiaoxiazi.com)（点击即下载，不跳转）
- GitHub：[FapiaoBox-Setup-2.26.0.exe](https://github.com/kkeven0911/Fapiaobox/releases/download/v2.26.0/FapiaoBox-Setup-2.26.0.exe)（完整安装包，208.9 MB）
- GitCode 国内下载：[v2.26.0 发行版](https://gitcode.com/ssssss33/FapiaoBox/releases/v2.26.0)（完整安装包）
- 所有版本：[GitHub Releases](https://github.com/kkeven0911/Fapiaobox/releases)

## 校验

- SHA-256：`e267f29157c59e2a454d513c83ca2bddbf384ffc8202aa216ec6465a9e11c0b3`
- SHA-512：`wOqIgJ/oUgymWz5yzKcEiUtITDbPgEFn2JphflwcsH9q2c2PELUXRfW/SEsoMBgqLHiheXnJma6QDhfiy93xQw==`
- 大小：219049971 字节

每个 Release 附带 `latest.yml`，其中包含安装包的 SHA-512。如需手动核对，可在 PowerShell 中执行：

```powershell
Get-FileHash .\FapiaoBox-Setup-2.26.0.exe -Algorithm SHA256
```

## 安装

1. 下载 `FapiaoBox-Setup-2.26.0.exe`；
2. 关闭正在运行的发票匣子（包括托盘里的进程）；
3. 运行安装包，按提示覆盖安装；
4. 覆盖安装通常保留原安装目录中的数据、备份和设置。升级前建议先复制整个安装目录（至少 `data`、`bak`、`config`）。

## 问题反馈

- 邮箱：dorothywild368@gmail.com
- 反馈时请附上版本号、操作步骤和截图；请勿发送发票原件、身份证号或邮箱授权码。

## 版权

© 2027 发票匣子 · 保留所有权利。本仓库仅用于发布二进制安装包和更新信息。
