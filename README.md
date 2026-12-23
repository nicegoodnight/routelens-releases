<p align="center"><img src="assets/icon.png" width="96" height="96" alt="轻渡 QINGDU 图标"></p>

# 轻渡 QINGDU for iOS

**iPhone / iPad 代理客户端 · 节点与订阅管理 · 规则分流 · 基于 sing-box 内核**

轻渡 QINGDU 将节点导入、HTTPS 订阅、连接检测和系统 VPN 连接集中在一个 iOS 应用中，适合已有节点或订阅、希望在手机上统一管理连接的用户。

[![最新版本](https://img.shields.io/github/v/release/nicegoodnight/routelens-releases?label=Release)](https://github.com/nicegoodnight/routelens-releases/releases/latest)
[![iOS](https://img.shields.io/badge/iOS-16.0%2B-14786B?logo=apple)](#系统要求与安装限制)
[![安装页](https://img.shields.io/badge/安装-iPhone_%2F_iPad-1769E0)](https://nicegoodnight.github.io/routelens-releases/)

**[iPhone 安装页](https://nicegoodnight.github.io/routelens-releases/)** · [最新版本](https://github.com/nicegoodnight/routelens-releases/releases/latest) · [历史版本](https://github.com/nicegoodnight/routelens-releases/releases) · [问题反馈](https://github.com/nicegoodnight/routelens-releases/issues) · [English](README.en.md) · [Android 版本](https://github.com/nicegoodnight/routelens-android-releases)

> 当前为 2.0.1 开发预览版，使用 Apple Ad Hoc 分发，仅支持已登记并包含在签名描述文件中的设备。公开下载地址不代表任意 iPhone 都能安装。轻渡需要用户自行准备可用节点或订阅，不包含免费线路。本仓库用于安装包分发与使用说明，不是完整应用源码仓库。

## 功能介绍

| 功能 | 说明 |
| --- | --- |
| 多协议节点 | 支持 SOCKS5、HTTP CONNECT、Shadowsocks AEAD、Trojan、AnyTLS、Hysteria2 的手动添加及对应 URI 导入 |
| HTTPS 订阅 | 识别明文 URI、Base64 URI 列表和 Clash YAML 的 `proxies`；不等于完整支持 Clash / mihomo 的全部配置 |
| 节点管理 | 节点搜索、来源分组、订阅刷新、TCP 建连耗时检测；选择变化后展开所在组并将选中节点置顶 |
| 连接与分流 | 基于 sing-box Libbox 与 iOS Network Extension，提供规则分流、全局代理、全部直连和自定义域名规则 |
| UDP 策略 | 保留节点 UDP 开关，提供全局转发和端口限制；可用性取决于协议、节点和网络 |
| 本地凭据保护 | 通过 Keychain 保护安装密钥，使用 AES-GCM 加密本地配置；配置预览默认脱敏 |
| 服务使用引导 | 应用内操作视频；识别已适配服务商的可见订阅弹窗并导入，其他来源可手动导入 |
| 订阅用量 | 展示服务商返回的订阅流量及有效期；可选 Webshare 账号用量查询 |

## 本次更新 · 2.0.1

- **设置图标**：设置首页与二级页面补齐与 Android 2.0.0 一致的线性图标。
- **设置分组**：设置分组卡片改为实色背景，避免渐变盖住图标。
- **启动检查更新**：进入主界面后自动查询最新版本；已是最新时保持静默，发现新版本时提示更新。
- **应用内下载**：发现新版本后可在应用内下载 IPA 并校验 SHA-256，完成后打开 Safari 安装页覆盖安装。
- **手动检查**：设置页「检查更新」会显示查询进度，并给出已是最新、发现新版本或检查失败结果。
- **节点刷新**：订阅刷新时保留当前节点列表，刷新图标改为居中旋转，避免上下抖动。
- **首页点击**：连接按钮按下反馈改为短动画，并缓存静态画面，减少点击卡顿。
- **刷新按钮**：刷新图标改为更细的线性描边；旋转时保持主题色，尺寸与静止状态一致。
- **升级兼容**：保留原 Bundle ID、Keychain、App Group 和 VPN 配置身份，支持从 2.0.0 覆盖升级；请避免先卸载。

## 2.0.0 已包含

- **全新品牌**：路镜 RouteLens 正式更名为「轻渡 / QINGDU」，更新 App 名称、路径 Logo、主屏幕图标、系统启动页及品牌过渡动画。
- **界面焕新**：连接、节点、服务、设置四个页面统一紫灰配色，完善明暗主题、导航图标、卡片及状态文字。
- **连接体验**：新增连接中路径动效、连接成功会话卡和持续计时，优化节点与路由选择、断开操作及状态反馈。
- **首次使用引导**：新增可跳过的三步引导；购买教程提供独立播放和关闭入口。
- **服务页体验**：统一受信任服务页面的明暗外观，优化慢加载提示、失败重试，并保留已有网页会话、购买入口和订阅导入流程。
- **可访问性**：改进 VoiceOver 标签、动态字体与小屏适配，优化暗色文字对比度和节点状态展示。
- **升级兼容**：保留原 Bundle ID、Keychain、App Group 和 VPN 配置身份，支持覆盖升级；请避免先卸载。

## 下载与安装

使用 iPhone 相机扫码，再在 Safari 打开安装页：

<img src="assets/install-qr.png" width="200" height="200" alt="扫码打开轻渡 iOS 固定安装页">

1. 确认设备已登记并包含在当前 Ad Hoc 签名范围内。不要在公开 Issue 中填写设备标识。
2. 在 iPhone / iPad 的 Safari 中打开 [固定安装页](https://nicegoodnight.github.io/routelens-releases/)，点击安装，确认系统提示。
3. 返回主屏幕等待安装完成，打开轻渡并导入自己的节点或 HTTPS 订阅。
4. 选择节点与路由模式，点击连接并确认系统 VPN 配置授权。

升级时使用同一安装页覆盖安装，避免先卸载导致本地配置丢失。二维码指向固定安装页，发布新版后仍可使用原二维码；每个版本的 IPA 下载直链会变化。**iOS 与 Android 的二维码和安装包分别独立，不能混用。**

GitHub Releases 的 `Qingdu-2.0.1.ipa` 是 iOS 安装包；下载 IPA 本身不会自动安装。`Source code (zip)` 和 `Source code (tar.gz)` 是分发仓库快照，不能安装到手机。

## 系统要求与安装限制

- iOS / iPadOS 16.0 及以上，支持符合签名范围的 iPhone 和 iPad。
- 当前为 Ad Hoc 分发，不是 App Store 上架版本；设备登记和签名有效期均受 Apple 分发规则限制。
- 描述文件过期或设备未包含在签名中时，无法正常安装或启动，需要维护者重新签名。
- 安装包内包含 Apple 要求的签名和描述文件；仓库文案不公布设备名单、私钥、证书私密材料或测试账号。

## 常见问题

**提示无法安装或完整性验证失败？** 检查设备登记、签名有效期、系统版本、剩余空间和网络。请勿安装来历不明的重新签名版本；不要先卸载已有版本。

**下载慢或失败？** GitHub Releases 的访问受网络环境影响，可稍后重试。下载 IPA 不会绕过 Apple 设备和签名限制。

**导入后连不上？** 检查订阅有效期、账号凭据、节点协议、网络及 VPN 授权。TCP 检测成功不能证明代理认证或真实流量成功，检测耗时也不是网速。

**是否提供免费节点？** 不提供内置免费线路。第三方服务及费用由相应提供方决定，购买由用户自行选择。

**与 sing-box / Clash 官方有关吗？** 轻渡是独立应用，使用 sing-box 内核并解析部分 Clash 订阅格式，不代表上述项目官方产品或背书。

## 隐私与反馈

节点凭据、订阅地址和可选 API Key 保存在本机受保护存储中。订阅刷新访问对应订阅服务器，VPN 连接访问所选节点；第三方网站独立处理登录、订单和支付。应用内服务页可能包含推广入口，可能带来推荐收益。

加密存储不防止已越狱设备或运行时注入读取；用户主动复制、导出和分享的链接、二维码也可能包含凭据。不要在公共 Issue、截图或日志中暴露订阅地址、节点密码、API Key、网站 Cookie、支付信息或设备标识。

反馈请提供 iOS 版本、应用版本、复现步骤与脱敏截图。不同节点、DNS 行为、弱网切换、断线恢复及系统后台行为仍需持续真机验证，不承诺所有设备和节点兼容。

## 许可与致谢

RouteLens 使用 GPL-3.0-or-later；条款见 [LICENSE](LICENSE)。使用 [sing-box](https://github.com/SagerNet/sing-box) Libbox 内核，以及 RxSwift、Yams 等项目；第三方组件保留各自许可。规则数据来自 sing-geosite、sing-geoip 及其上游。

本分发仓库的自动生成 Source code 压缩包不包含完整应用源码。源码获取与许可事项请通过 Issues 联系维护者。
