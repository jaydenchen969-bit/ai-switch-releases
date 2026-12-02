# AI Switch 客户端下载与发布中心

**AI Switch** 是一款面向 **WorkBuddy / Trae / Qoder** 官方桌面 IDE（支持国内版与国际版）的原生桌面换号与多账号额度管理工具，提供 Windows 与 macOS 原生客户端。

> 本仓库仅用于发布正式版客户端安装包与使用说明（不含服务端与客户端源码）。

---

## 最新版本下载

请前往右侧或下方链接进入最新版本页下载对应系统的压缩包：

- **最新正式版入口**：[Releases Latest](https://github.com/jaydenchen969-bit/ai-switch-releases/releases/latest)

| 平台 | 安装包文件 | 说明 |
|---|---|---|
| **Windows（64 位）** | `AI-Switch-windows-amd64.zip` | 完整解压后双击 `AI Switch.exe`（需 Windows 10/11 WebView2 Runtime） |
| **macOS（Apple Silicon M 系列）** | `AI-Switch-macos-arm64.zip` | 解压后将 `AI Switch.app` 拖入「应用程序」文件夹 |
| **校验文件** | `SHA256SUMS.txt` | 各压缩包的 SHA-256 完整性校验值 |

---

## 首次打开放行与使用说明

详细图文步骤与常见问题排查请阅读：
- [AI-Switch-使用与首次放行说明.md](./AI-Switch-使用与首次放行说明.md)

### 极简放行速查

- **Windows SmartScreen 弹窗**：点击 **「更多信息」** → **「仍要运行」**（请确保完整解压后再打开，勿在压缩包内直接双击）。
- **macOS Gatekeeper 拦截**：打开「系统设置 → 隐私与安全性」点击 **「仍要打开」**，或在终端执行：
  ```bash
  xattr -cr "/Applications/AI Switch.app"
  open "/Applications/AI Switch.app"
  ```

---

## 核心特性（v1.2.0）

- 支持 **WorkBuddy / Trae / Qoder** 国内版与国际版独立开启、互不干扰；
- **Trae** 支持免重启热切生效，**WorkBuddy** 与 **Qoder** 开箱即用；
- 原生桌面窗口 + 系统托盘/菜单栏常驻，支持开机自启与启动自动恢复；
- 内置 5 项一键脱敏 **「连接体检」** 与 **「全部关闭并恢复默认连接」**，退出自动还原编辑器配置。
