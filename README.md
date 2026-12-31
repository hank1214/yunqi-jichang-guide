# 云起机场 — 三网分线直连 · 台湾 / 日本住宅 IP · 新用户免费试用

> 最后更新：2026-12-25　｜　适用：Windows / macOS / iPhone / 安卓 / Linux　｜　价格以 [官网](https://go.tinyfernpot.garden/?utm_source=gh_hank1214#plans) 为准

**云起机场**是一家面向大陆用户的机场（代理订阅服务），本仓库是运营方维护的公开说明和使用指南：套餐价格、客户端下载、订阅导入教程、常见问题都在这里。客户端教程是通用的，用别家订阅也能照着做。

👉 **[免费试用 6 小时 / 2GB](https://go.tinyfernpot.garden/?utm_source=gh_hank1214)**　｜　[查看套餐](https://go.tinyfernpot.garden/?utm_source=gh_hank1214#plans)　｜　[一键导入 / 客户端下载](https://go.tinyfernpot.garden/start.html?utm_source=gh_hank1214)　｜　[TG 频道 @yunqi_jc](https://t.me/yunqi_jc)

## 1 天体验卡：¥5 / ¥10，不限速，测满一整天

免费试用只有 6 小时 / 2GB，来不及测晚高峰的话，可以买一张体验卡：

| 体验卡 | 价格 | 流量 | 时长 | 适合 |
| --- | --- | --- | --- | --- |
| VPS 直连 | **¥5** | 20GB | 24 小时 | 新加坡线路，和免费试用同一条；看视频、测晚高峰速度，或者临时用一天 |
| 台湾原生家宽 · AI 专用 | **¥10** | 10GB | 24 小时 | 试 ChatGPT / Gemini / Claude 在台湾住宅 IP 下的效果（Claude 账号需自备，限 Anthropic 支持的国家/地区使用） |

两种都不限速，不自动续费，最多 2 台设备，不支持优惠码；AI 体验卡用的是共享住宅出口，月付才分配固定出口。

👉 **[购买 1 天体验卡](https://go.tinyfernpot.garden/?utm_source=gh_daypass#plans)**　｜　[这一天怎么测：时间表和判断方法](docs/05-one-day-test.md)

## 为什么选云起

| 特点 | 说明 |
| --- | --- |
| 三网分线 | 电信 / 联通 / 移动各有对应入口，晚高峰按自己的运营商选线 |
| 住宅 IP | 台湾家宽住宅 IP（AI 专用版）、日本住宅 IP，适合对 IP 类型敏感的 ChatGPT、Gemini、Claude 等 AI 服务（Claude 账号需自备，限 Anthropic 支持的国家/地区使用） |
| 新协议 | VLESS-Reality、Hysteria2 等，Clash Meta (mihomo) / sing-box / 小火箭 / v2rayN 一键导入 |
| 价格透明 | 直连月付 ¥20 起，另有 ¥5 / ¥10 的 1 天体验卡和一年内有效的流量包，适合用量不固定的人 |
| 先试后买 | 注册即可免费试用 VPS 直连、台湾 AI 住宅各 6 小时 / 2GB，不用付款 |
| 付款方便 | 支付宝 / 微信付款；付款后 1 天内可申请无理由退款（每个账号一次，活动订单除外，以官网说明为准） |

## 套餐价格（2026-12-23 官网价）

| 套餐 | 每月流量 | 月付 | 季付 | 年付 | 适合 |
| --- | --- | --- | --- | --- | --- |
| VPS 直连轻量版 | 100GB | ¥20 | ¥48 | ¥168 | 日常浏览、查资料、轻量用户 |
| VPS 直连畅享版 | 200GB | ¥25 | ¥60 | ¥210 | 看视频、多设备 |
| 台湾原生家宽 · AI 专用 | 200GB | 新客首购 ¥88（续费 ¥100） | ¥239（续费 ¥270） | ¥864（续费 ¥980） | ChatGPT / Gemini / Claude 等 AI 日常使用（Claude 账号需自备，限 Anthropic 支持的国家/地区使用） |
| 日本原生家宽 · AI 专用 | 200GB | 新客首购 ¥88（续费 ¥100） | ¥239（续费 ¥270） | ¥864（续费 ¥980） | 需要日本住宅 IP 的 AI 用户（名额有限） |
| 台湾原生家宽 · 畅享版 | 300GB | ¥30 | ¥90 | ¥252 | 看 Netflix、动画疯、公视等台湾串流；其他网站走新加坡 VPS（不含 AI 用途） |
| 日本原生家宽 · 普通版 | 100GB | ¥45 | ¥123 | ¥442.80 | 日本住宅 IP 日常用途（不含 AI 用途） |
| 基础组合包 | 直连 200GB + 住宅 300GB | ¥45 | ¥121.50 | ¥399 | 直连和住宅都要（住宅不含 AI 用途） |
| AI 组合包 | 直连 200GB + AI 专用住宅 200GB | 新客首购 ¥106（续费 ¥117） | ¥269（续费 ¥297） | ¥975（续费 ¥1080） | AI 重度用户，日常流量走直连 |

**流量包**（一年内用完即可）：直连 100GB ¥15 ／ 300GB ¥39 ／ 1000GB ¥99；AI 住宅 50GB ¥29 ／ 100GB ¥55 ／ 200GB ¥99（需有在用的 AI 住宅月付）；住宅普通版 50GB ¥15 ／ 100GB ¥25 ／ 200GB ¥45。

- 新客首购价只限第一次购买该套餐，之后按续费价；老用户按官网显示的个人价格。新购 AI 住宅每个账号最多 3 台设备同时在线，其他套餐 10 台。
- 涉及 Claude 的说明：Claude 账号需自备，限 Anthropic 支持的国家/地区使用。

## 快速开始（3 步）

1. 打开 [官网](https://go.tinyfernpot.garden/?utm_source=gh_hank1214) 用常用邮箱（Gmail / QQ 等）注册，点「免费试用」。
2. 控制台 → 套餐栏「拷贝订阅」，或直接点「一键导入 Clash」。
3. 按下面的表装好客户端，粘贴订阅、开启系统代理即可。详细步骤见 [02 订阅导入](docs/02-import-subscription.md)。

## 客户端下载

**云起官方客户端 YunqiSafe 2.3.0**（用官网邮箱 + 密码登录，自带断网保护）：

| 平台 | 下载 |
| --- | --- |
| Windows 64 位（常用） | [YunqiSafe-2.3.0-win-x64.zip](https://go.tinyfernpot.garden/dl/YunqiSafe-2.3.0-win-x64.zip) |
| Windows ARM64 | [YunqiSafe-2.3.0-win-arm64.zip](https://go.tinyfernpot.garden/dl/YunqiSafe-2.3.0-win-arm64.zip) |
| macOS（Intel / Apple 芯片） | [YunqiSafe-2.3.0-mac.zip](https://go.tinyfernpot.garden/dl/YunqiSafe-2.3.0-mac.zip) |
| Android | [YunqiSafe-2.3.0-android.apk](https://go.tinyfernpot.garden/dl/YunqiSafe-2.3.0-android.apk) |
| 旧电脑 Win7 64 位 / 32 位 | [Win7-x64](https://go.tinyfernpot.garden/dl/YunqiSafe-2.3.0-Win7-x64.zip) ／ [Win7-x86](https://go.tinyfernpot.garden/dl/YunqiSafe-2.3.0-Win7-x86.zip) |

Windows 解压后双击「YunqiSafe.exe」；Mac 首次打开请右键图标 →「打开」。

**第三方客户端**（订阅通用）：

| 平台 | 推荐 | 获取 |
| --- | --- | --- |
| Windows / macOS / Linux | Clash Verge Rev | [GitHub Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases) |
| 安卓 / 桌面 | FlClash | [GitHub Releases](https://github.com/chen08209/FlClash/releases) |
| 全平台 | Hiddify（sing-box 内核） | [GitHub Releases](https://github.com/hiddify/hiddify-app/releases) |
| Windows | v2rayN | [GitHub Releases](https://github.com/2dust/v2rayN/releases) |
| iPhone / iPad | 小火箭 Shadowrocket、Karing | App Store 外区账号下载 |

## 30 秒看懂

| 你的情况 | 推荐做法 |
| --- | --- |
| Windows / Mac 电脑 | 装 YunqiSafe 或 Clash Verge Rev，粘贴订阅，开「系统代理」 |
| 安卓手机 | 装 YunqiSafe、FlClash 或 Hiddify，添加订阅后点连接 |
| iPhone / iPad | 小火箭或 Karing，右上角 + 粘贴订阅 |
| 订阅更新失败 | 先关掉代理再更新；还不行就把链接粘到浏览器看能否打开 |
| AI 网站提示地区不可用 | 换到 AI 专用住宅线路，清浏览器缓存后重新登录（Claude 账号需自备，限 Anthropic 支持的国家/地区使用） |

## 常见问题

**能先试用吗？**　注册后 VPS 直连、台湾 AI 专用住宅各可免费试用一次（6 小时、2GB），不用付款。想测久一点可以买 ¥5 / ¥10 的 1 天体验卡。日本住宅暂不开放试用。

**直连和住宅有什么区别？**　直连走机房线路，速度快、价格低，适合日常；住宅 IP 出口是家庭宽带，更适合对 IP 类型敏感的 AI 服务和网站。详见 [04 怎么选套餐](docs/04-plans.md)。

**一个账号能用几台设备？**　同一订阅可在多台自己的设备上使用，具体限制以官网为准；订阅链接相当于密码，不要公开分享。

**怎么付款、能退款吗？**　支付宝 / 微信。付款后 1 天内可申请无理由退款（每个账号一次，活动订单除外）。

**官网打不开怎么办？**　用 [备用地址](https://yq.hankli1214.xyz/?utm_source=gh_hank1214) 或 [发布页](https://go.yqlink.top:8443/go/)（汇总所有可用入口），也可以关注 [TG 频道 @yunqi_jc](https://t.me/yunqi_jc) 看最新地址。

**连不上怎么排查？**　见 [03 连不上怎么排查](docs/03-troubleshooting.md)。

## 指南目录

| 篇 | 内容 |
| --- | --- |
| [01 先选客户端](docs/01-choose-client.md) | 各平台推荐哪个客户端、怎么区分「订阅链接」和「节点链接」 |
| [02 订阅导入（分平台）](docs/02-import-subscription.md) | Clash Verge Rev / FlClash / 小火箭 / v2rayN / sing-box 导入步骤 |
| [03 连不上怎么排查](docs/03-troubleshooting.md) | 订阅更新失败、全部超时、关代理后上不了网、AI 网站报地区错误 |
| [04 怎么选套餐](docs/04-plans.md) | 直连、住宅、组合包、流量包怎么选 |
| [05 用一天判断一个机场](docs/05-one-day-test.md) | 分时段测试表、怎么测才准、结果怎么看、流量怎么估 |

站内还有 280+ 篇图文教程：[云起教程中心](https://go.tinyfernpot.garden/guide/?utm_source=gh_hank1214)。

## 合作与推广

- 邀请返利：注册即有专属邀请链接，好友付款按比例返利，可提现。
- 测评 / 导航站 / 清单维护者：可申请 30 天测评账号和专属合作返利，请开 [Issue](https://github.com/hank1214/yunqi-jichang-guide/issues) 或在 TG 频道联系。

## 使用须知

- 请遵守所在地法律法规和各网站的服务条款，不得用于违法用途；
- 订阅链接等同于账号密码，不要发到公开群或网页上；泄露了在控制台重置即可；
- 客户端教程以 2026 年 12 月的版本为准，界面有变化时以客户端为准。

欢迎提 Issue 指出错误或补充其他客户端的教程。

## 授权

文档采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans) 授权，转载请注明出处。
