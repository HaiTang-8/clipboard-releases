# 超级剪切板（Clipboard Manager）官方发布页

本仓库仅用于托管 **超级剪切板（Clipboard Manager）** 桌面端正式安装包发布与问题反馈，不含源代码。

## 下载最新版本

前往 [Releases](https://github.com/HaiTang-8/clipboard-releases/releases/latest) 下载对应平台安装包：

| 平台 | 架构 | 安装包说明 |
|---|---|---|
| Windows | x64（64 位） | `clipboard-manager-setup-<版本>-x64.exe`（安装版）或 `clipboard-manager-<版本>-win-x64.zip`（绿色版） |
| macOS | Apple Silicon（M 系列芯片） | `clipboard-manager-<版本>-mac-arm64.zip` |
| macOS | Intel 芯片 | `clipboard-manager-<版本>-mac-x64.zip` |

## 安装说明

### macOS 首次打开提示「已损坏」或「无法验证开发者」

当前 macOS 安装包未进行 Apple 公证签名。解压并将 `Clipboard Manager.app` 拖入「应用程序（`/Applications`）」后，如系统拦截，请在终端执行：

```bash
xattr -dr com.apple.quarantine "/Applications/Clipboard Manager.app"
```

之后即可正常打开。

### 完整性校验

每个 Release 均附带 `SHA256SUMS.txt`：

```bash
# macOS
shasum -a 256 -c SHA256SUMS.txt --ignore-missing

# Windows (PowerShell)
Get-FileHash .\clipboard-manager-setup-<版本>-x64.exe -Algorithm SHA256
```

## 问题反馈

如遇到安装、使用或授权问题，请在 [Issues](https://github.com/HaiTang-8/clipboard-releases/issues) 提交反馈，并附上系统版本与客户端版本号。
