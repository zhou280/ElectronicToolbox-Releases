# 电子工具箱 · 正式发布

本仓库只存放**可执行文件与校验文件**，源码在私有仓库维护。

## 下载

在 [Releases](https://github.com/zhou280/ElectronicToolbox-Releases/releases/latest) 下载：

| 文件 | 说明 |
| --- | --- |
| `ElectronicToolbox-<版本>-win-x64.exe` | 单文件程序，双击运行，免安装 |
| `...exe.sha256` | 对应安装包的 SHA-256 |

需要 Windows 10 1803+ 或 Windows 11，系统需带 WebView2 运行时（新版 Windows 已内置）。

## 校验下载

```powershell
Get-FileHash .\ElectronicToolbox-2.1.0-win-x64.exe -Algorithm SHA256
```

与 `.sha256` 文件内容比对，一致再运行。

## 程序内更新

设置 → 关于 → 检查更新，只会选中**稳定版**（草稿与预发布会被忽略），
并且要求发布标签 `vX.Y.Z` 与文件名严格对应、资产带 `sha256:` 摘要。
下载后先校验摘要再落盘，不会自动运行，也不会覆盖正在使用的旧程序。
