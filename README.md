# oh-my-yysls-logs

记录细节，辅助决断。

燕云十六声战斗记录与复盘客户端：实时统计、首领血量、Buff 监测、多人 DPS 与动作时间线。0.5.0 使用 Tauri 界面与 Rust 采集、分析内核，无需安装 Node.js 或 Python。

本项目不保证及时维护，其他工具也可参考 <https://yylogs.dreemurr.net/>。

## 下载与启动

从[最新版下载页](https://github.com/Liquidzk/oh-my-yysls-logs/releases/latest)选择 Windows x64 客户端。以下说明对应 0.5.0，下载以 Release 实际附件为准；尚未发布的构建不会出现在下载页。

| 文件 | 使用方法 |
| --- | --- |
| `oh-my-yysls-logs-v版本号-win-x64-setup.exe` | 按向导选择安装目录，完成后从桌面或开始菜单启动；支持卸载 |
| `oh-my-yysls-logs-v版本号-win-x64.zip` | 完整解压，运行 `oh-my-yysls-logs.exe`；不要只复制其中一个 EXE |

实时采集请**以管理员身份运行客户端**。手动启动游戏并进入角色，在“实时战斗”选择游戏进程，点击“绑定并开始采集”。建议在进入副本前绑定。离线复盘无需启动游戏或安装 Npcap。

界面需要 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)，Windows 11 通常已具备。程序不会自动启动或绑定游戏。

## Npcap

实时网络采集需要 Npcap。打开“设置 → 实时采集 → Npcap 网络采集组件”检查是否已安装：

- 点击“下载并安装”，客户端从 [Npcap 官网下载 1.90](https://npcap.com/dist/npcap-1.90.exe)，校验通过后打开官方安装向导。确认系统权限并按向导完成安装，再重新检查。
- 也可从 [Npcap 官网](https://npcap.com/#download)手动下载 **Npcap installer**。安装选项通常保持默认，无需另装 Wireshark 或 TShark。
- 更新驱动前停止采集；安装器要求重启 Windows 时，重启后再绑定游戏。客户端安装和卸载不会自动安装或移除驱动。

客户端安装版和便携版均不附带 Npcap 安装程序，只有主动点击后才下载。Npcap 的安装与使用遵循其[官方许可](https://npcap.com/guide/index.html#npcap-license)。

## 使用与更新

- [客户端使用说明](docs/客户端使用说明.md)：悬浮窗、时间线、保存目录、原生日志和常见问题；包内也有 `使用说明.md`。
- 设置中的“客户端更新”可检查、下载并重启更新。升级至 0.5.0 建议先退出旧客户端，再安装或完整解压新版；设置和旧记录继续沿用。
- 新采集按战斗保存，未开战不写战斗明细；原始收包默认使用短时缓存。
- 此版本已移除第三方网站日志转换功能。

公开仓库提供使用文档和二进制包，源码不在此仓库分发；仅使用客户端无需自行构建。

## 关于

- 实时采集在游戏进程外完成抓包和解析，会只读访问手动绑定进程的必要通信状态；不向游戏注入代码或进行 Hook。
- 仅做交流学习。因使用本客户端产生的游戏异常、账号异常等风险，由使用者自行判断；不保证及时跟进游戏更新。
- 随包第三方组件保留其原有许可，详见 `THIRD-PARTY-NOTICES.md`。
