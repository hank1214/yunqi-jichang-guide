# 01 先选客户端

[← 返回目录](../README.md)

## 各平台推荐

| 平台 | 首选 | 备选 | 说明 |
| --- | --- | --- | --- |
| Windows | Clash Verge Rev | v2rayN | Clash Verge Rev 界面简单，支持规则分流和虚拟网卡（TUN）模式 |
| macOS | Clash Verge Rev | sing-box、Stash | Apple 芯片下载 aarch64 版本，Intel 下载 x64 版本 |
| 安卓 | FlClash | Hiddify、v2rayNG | FlClash 是 Clash Meta（mihomo）内核，导入一次订阅就能用 |
| iPhone / iPad | 小火箭（Shadowrocket） | Karing、Stash | 都要用外区 Apple ID 下载；Karing 免费 |
| Linux | mihomo 命令行 | Clash Verge Rev | 服务器上一般用 mihomo + systemd |

客户端都请从官方 GitHub Releases 或官方应用商店下载，不要用来路不明的「汉化版」「破解版」。

## 订阅链接 vs 节点链接

- **订阅链接**：一个 `https://` 开头的网址，客户端定时访问它拿到最新的节点列表。机场换线路、加节点，你点「更新订阅」就能拿到，**推荐用这个**。
- **节点链接**：`vless://`、`hysteria2://`、`ss://` 开头的单条链接，只代表一个节点，线路变了要手动换。

在云起控制台里点「一键导入」会按你的客户端自动选好格式；手动复制时选对应客户端的订阅格式即可。

## 系统代理和虚拟网卡（TUN）怎么选

| 模式 | 优点 | 缺点 |
| --- | --- | --- |
| 系统代理 | 简单，浏览器马上生效 | 有些程序（命令行、部分游戏和桌面 App）不读系统代理 |
| 虚拟网卡（TUN） | 所有程序都走代理 | Windows 要管理员权限安装服务，和其他 VPN 软件可能冲突 |

建议先用系统代理，发现某个桌面 App 不走代理时再开 TUN。命令行工具（git、npm、Claude Code 等；Claude 账号需自备，限 Anthropic 支持的国家/地区使用）也可以单独设置 `HTTPS_PROXY` 环境变量，见 [03 排查](03-troubleshooting.md)。

下一篇：[02 订阅导入（分平台）](02-import-subscription.md)
