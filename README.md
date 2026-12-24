# Antigravity-ZH Patch

把 **Antigravity 桌面客户端（Windows）** 的界面切换成简体中文。

使用客户端**自带的官方中文语言包**，本仓库不包含任何翻译文件。

仿照 [a3974892-cmd/Antigravity-ZH](https://github.com/a3974892-cmd/Antigravity-ZH) 思路编写，**已适配 Antigravity 2.43.1**（同时兼容 2.41.1 / 2.42.0 / 2.43.0）。

> 非官方工具，与 Google 无关。脚本会修改客户端安装目录里的文件，不在官方支持范围内，请自行判断是否使用。

## 适用范围

- Windows 10 / 11（64 位）
- Antigravity 桌面客户端（2.43.1 实测，兼容 2.41.1 / 2.42.0 / 2.43.0）
- 不联网，无需安装 Node.js 或 Python，仅使用系统自带的 PowerShell

## 使用方法

### 安装中文界面

1. **完全退出 Antigravity**：关闭所有窗口，并在右下角系统托盘图标右键 → **Quit**。
2. 下载本仓库（Code → Download ZIP）并解压，或通过 `git clone` 克隆到本地。
3. 双击 `install-zh.cmd`。
4. 重新打开 Antigravity。

### 卸载并恢复官方英文

1. 完全退出 Antigravity（托盘右键 → **Quit**）。
2. 双击 `uninstall-zh.cmd`。
3. 重新打开 Antigravity。

### 高级参数（PowerShell）

如果之前手动选过英文偏好导致安装后仍显示英文，可在 **设置 → 外观 → 语言** 切换为简体中文，或带 `-ForceLocale` 参数运行（让 `appConfigLocale` 优先于本地已保存的语言偏好）：

```powershell
powershell -ExecutionPolicy Bypass -File "tools\install-zh.ps1" -ForceLocale
```

也可以手动指定安装目录：

```powershell
powershell -ExecutionPolicy Bypass -File "tools\install-zh.ps1" -AppDir "D:\Apps\Antigravity"
```

## 改动范围

| 位置 | 改动 |
| --- | --- |
| `resources\app.asar` | 解包到 `resources\app`，原文件重命名为 `resources\app.asar.orig-zh` 作为备份 |
| `resources\app\dist\languageServer.js` | 给本机 `language_server.exe` 添加 `--locale zh-CN` 和 `--web_bundle_path`（不含 WSL / 远程 SSH） |
| `%LOCALAPPDATA%\antigravity-zh\webui` | 存放从 `language_server.exe` 抽取并打补丁后的官方界面资源 |

不会改动：
- `Antigravity.exe` 与 `language_server.exe`（数字签名保持有效）
- 对话记录、登录状态、项目配置、注册表与启动项

卸载脚本会把以上改动全部还原。客户端更新后若恢复英文，重新双击 `install-zh.cmd` 即可按新版本重新抽取并应用补丁。

## 目录结构

```text
install-zh.cmd          一键安装简体中文
uninstall-zh.cmd        一键卸载并恢复官方英文
README.md               说明文档
tools/
  common.ps1            安装与卸载共用函数
  install-zh.ps1        安装脚本（适配 2.43.1）
  uninstall-zh.ps1      卸载还原脚本
```

## 致谢与免责声明

- 思路及基础脚本框架参考自 [a3974892-cmd/Antigravity-ZH](https://github.com/a3974892-cmd/Antigravity-ZH)。
- 本工具仅供个人学习与自用。Antigravity 是 Google 的产品和商标，界面文案版权归 Google 所有。使用本工具造成的任何问题由使用者自行承担。
