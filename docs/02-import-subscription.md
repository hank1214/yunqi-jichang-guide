# 02 订阅导入（分平台）

[← 返回目录](../README.md)

先在机场控制台复制订阅链接（云起用户：控制台 → 「一键导入」或「复制订阅」）。下面每种客户端的步骤都一样适用于其他机场的订阅。

## Clash Verge Rev（Windows / macOS）

1. 从 GitHub `clash-verge-rev/clash-verge-rev` 的 Releases 下载安装（Windows 选 `x64-setup.exe`）；
2. 左侧「订阅」→ 顶部输入框粘贴订阅链接 → 点「导入」；
3. 点一下刚导入的订阅卡片，让它变成选中状态；
4. 左侧「代理」里选节点，模式选「规则」；
5. 回到「设置」打开「系统代理」。浏览器打开 google.com 测试。

常见报错（订阅格式错误、端口被占用、服务模式未安装）见 [站内 Clash Verge 报错排查](https://m.mingfeng-mall.xyz/guide/clash-verge-baocuo.html?utm_source=github_yqguide)。

## FlClash（安卓 / 也有桌面版）

1. 从 GitHub `chen08209/FlClash` Releases 下载 `android-arm64-v8a.apk`；
2. 「配置」→ 右下角 + → 「URL」→ 粘贴订阅 → 保存；
3. 回到「仪表盘」点右下角启动按钮，允许创建 VPN 连接；
4. 「代理」页选节点。

## 小火箭 Shadowrocket（iPhone / iPad）

1. 复制订阅链接后打开小火箭，通常会自动弹出「检测到剪贴板链接」，点「添加」；
2. 没弹出的话：右上角 + → 类型选「Subscribe」→ URL 粘贴 → 完成；
3. 首页选一个节点，打开顶部开关；
4. 设置 → 订阅 → 打开「打开时更新」，以后线路变动会自动更新。

导入失败（提示「无效」或节点为空）见 [小火箭导入订阅失败](https://m.mingfeng-mall.xyz/guide/xiaohuojian-daoru-dingyue-shibai.html?utm_source=github_yqguide)。

## v2rayN（Windows）

1. 从 GitHub `2dust/v2rayN` Releases 下载带 `SelfContained` 的压缩包，解压后运行 `v2rayN.exe`；
2. 「订阅分组」→「订阅分组设置」→「添加」→ 填别名和订阅地址 → 确定；
3. 「订阅分组」→「更新全部订阅（不通过代理）」；
4. 选中节点按回车设为活动节点，底部「系统代理」选「自动配置系统代理」。

## sing-box / Hiddify（全平台）

1. Hiddify：点 + →「从剪贴板添加」，然后点中间的大按钮连接；
2. sing-box 官方客户端：Profiles → New Profile → Type 选 Remote → URL 粘贴 → Create，再到 Dashboard 启用。

## 导入后第一件事

- 用浏览器打开一个境外网站确认能用；
- 不要对所有节点狂点「测速」：测速是连到国外测速网站再回来，结果和实际体验不一定一致，部分节点显示超时也可能正常可用；
- 把「自动更新订阅」打开（间隔 12–24 小时即可）。

下一篇：[03 连不上怎么排查](03-troubleshooting.md)
