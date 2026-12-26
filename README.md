# 电子工具箱 · 正式发布

本仓库只存放**可执行文件与校验文件**，源码在私有仓库维护。

## 下载

在 [Releases](https://github.com/zhou280/ElectronicToolbox-Releases/releases/latest) 下载：

| 文件 | 说明 |
| --- | --- |
| `ElectronicToolbox-<版本>-win-x64.exe` | 单文件程序，双击运行，免安装。说明：GitHub 会剥掉 Release 资产名里的中文字符，所以仓库资产保留英文名；程序内更新同时识别中英文资产名，更新后本地文件名保持不变 |
| `ElectronicToolbox-<版本>-win-x64.exe.sha256` | 对应安装包的 SHA-256 |

需要 Windows 10 1803+ 或 Windows 11，系统需带 WebView2 运行时（新版 Windows 已内置）。

## 校验下载

```powershell
Get-FileHash .\ElectronicToolbox-2.4.5-win-x64.exe -Algorithm SHA256
```

与 `.sha256` 文件内容比对，一致再运行。

## 程序内更新

点击程序左下角版本号（或 设置 → 关于 → 检查更新），只会选中**稳定版**（草稿与预发布会被忽略），
并且要求发布标签 `vX.Y.Z` 与文件名严格对应、资产带 `sha256:` 摘要。
下载过程可随时取消；完成后先校验摘要，再原地替换当前 exe（位置与文件名不变）并重启。
