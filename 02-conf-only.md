# 只维护配置

2026-12-21 复核。共 6 个项目，合计 1,376 条有效重写。规则数不含注释和主机声明。

| 项目 | 原始问题 | 处理 | 重写数 |
|---|---|---|---:|
| [AllInOne](QuantumultX/AllInOne/conf/AllInOne.conf) | 两个 JS 返回 404，影响 10 条规则 | 什么值得买 8 条改用原作者归档，B 站国际版 2 条使用原生正文替换。移除懂球帝。移除 Spotify 的宽泛拦截，保留独立广告拦截。 | 848 |
| [StartUp](QuantumultX/StartUp/conf/StartUp.conf) | `v2ex.js` 返回 404，懂球帝使用了不兼容的远程 `echo-response` 正文 | 固定 V2EX 脚本版本，移除懂球帝规则及主机。保留 12306 的脚本动作，移除重复的 Spotify 规则及主机。 | 461 |
| [Bilibili-Plus](QuantumultX/Bilibili-Plus/conf/Bilibili-Plus.conf) | 旧版两个脚本返回 404，影响 18 条规则 | 在墨鱼完整版 V2.0.138 上恢复 `myinfo`，13 处引用固定的 GitHub 镜像，5 处保留 BiliUniverse v0.6.19。 | 28 |
| [XiaoHongShu](QuantumultX/XiaoHongShu/conf/XiaoHongShu.conf) | 原 GitHub 配置地址返回 404 | 同步墨鱼 2026-01-31 版，16 处脚本引用固定到 GitHub 镜像。 | 25 |
| [Spotify](QuantumultX/Spotify/conf/Spotify.conf) | 首页过滤未启用，播放页下滑仍显示广告 | 启用首页品牌广告过滤，替换播放页赞助卡片脚本。其余 5 条有效规则保持原样。 | 7 |
| [YoutubeAds](QuantumultX/YoutubeAds/conf/YoutubeAds.conf) | 原脚本可能误删普通 Shorts，并漏掉带浮层的广告 | 使用 devchristian1337 的两个脚本，启用后台播放，关闭翻译，保留 5 条 QX 原生规则。 | 7 |

## Spotify 拦截范围

AllInOne 和 StartUp 均不再按 `canvases`、`enabled-tracks`、`cards` 或 `banners` 拦截 Spotify 请求。AllInOne 保留 `ad-logic`、`ads` 两条规则，合并 `ad_slot`、`crashlytics`、`doubleclick.net` 和 `promoted_offer` 四个关键词，并排除 [Spotify 专项规则](QuantumultX/Spotify/conf/Spotify.conf) 处理的接口，避免查询参数触发整条请求的拦截。

## 来源与复核要点

- [AllInOne 原配置](https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/refs/heads/master/rewrite/QuantumultX/AllInOne/AllInOne.conf) · [脚本](QuantumultX/AllInOne/scripts/)。国际版表单需依次出现 `locale`、`s_locale`、`sim_code` 才会替换，字段缺失或顺序不同会放行。对应的 302 规则也修正了分组引用。
- [StartUp 原配置](https://raw.githubusercontent.com/ddgksf2013/Rewrite/086996af225df055cfdc95080bc4fbffad46f671/AdBlock/StartUp.conf) · [脚本](QuantumultX/StartUp/scripts/)。沿用原选定的历史版本。
- [B 站原配置](https://raw.githubusercontent.com/ddgksf2013/Rewrite/842284831e047de165453cd5b3c6d71008340f68/AdBlock/Bilibili.conf) · [墨鱼完整版](https://ddgksf2013.top/rewrite/BiliBiliAds.conf) · [脚本](QuantumultX/Bilibili-Plus/scripts/)。按上游顺序保留两条 `Search/Default` 规则。
- [小红书原配置删除记录](https://github.com/ddgksf2013/Rewrite/commit/3f82f6f732dcc1b3a5c345012ad70166bb757429) · [墨鱼站配置](https://ddgksf2013.top/rewrite/XiaoHongShuAds.conf) · [脚本](QuantumultX/XiaoHongShu/scripts/)。
- [Spotify 原配置](https://github.com/Amlabort/MY_clash/blob/3c03630422ec25d7e7791b16a0ac15fdfdc3ef47/files/QX/spot-new.conf) · [脚本与适用范围](QuantumultX/Spotify/scripts/)。仅更改第 28、29 行。
- [YouTube 上游插件](https://github.com/devchristian1337/loon-plugins/blob/f403d119058a2486c8bc7592d9104dbb8a5116a0/Plugins/YouTube.lpx) · [脚本、订阅与回退](QuantumultX/YoutubeAds/scripts/)。

B 站和小红书的站内 JS 改为 GitHub 地址。B 站另保留原订阅的 `myinfo` 启用状态。固定提交不会自动跟随站点更新。下载和语法检查不能验证 App 内实际效果。
