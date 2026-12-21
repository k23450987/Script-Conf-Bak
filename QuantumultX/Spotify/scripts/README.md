# Spotify · 脚本依赖

基于 [Amlabort 的 spot-new.conf](https://github.com/Amlabort/MY_clash/blob/3c03630422ec25d7e7791b16a0ac15fdfdc3ef47/files/QX/spot-new.conf)。[当前配置](../conf/Spotify.conf)只修改第 28、29 行，保留搜索页过滤、其他规则和主机范围。订阅时替换原来的 Spotify 地址，避免重复加载。

| 用途 | 脚本 | 来源 | 引用次数 |
|---|---|---|---:|
| 请求头 | [spotify-qx-header.js](https://raw.githubusercontent.com/app2smile/rules/master/js/spotify-qx-header.js) | app2smile/rules | 2 |
| 启动配置 | [261110-spot.js](https://raw.githubusercontent.com/Amlabort/MY_clash/refs/heads/main/files/lpx/js/261110-spot.js) | Amlabort/MY_clash | 1 |
| 远程配置 | [spot-remote.js](https://raw.githubusercontent.com/Amlabort/MY_clash/refs/heads/main/files/lpx/js/spot-remote.js) | Amlabort/MY_clash | 1 |
| 搜索页过滤 | [spot-NoSearchAd.js](https://raw.githubusercontent.com/Amlabort/MY_clash/refs/heads/main/files/lpx/js/spot-NoSearchAd.js) | Amlabort/MY_clash | 1 |
| 首页品牌广告过滤 | [spotify-home-hide.js](https://raw.githubusercontent.com/YuTalk/tool/0b8377b34db141ff2f1d1a8fbfd8b8c27ff31de2/scripts/spotify-home-hide.js) | YuTalk/tool | 1 |
| 播放页赞助卡片过滤 | [spotify-scroll-ad.js](https://raw.githubusercontent.com/YuTalk/tool/0b8377b34db141ff2f1d1a8fbfd8b8c27ff31de2/scripts/spotify-scroll-ad.js) | YuTalk/tool | 1 |

## 过滤范围

- 首页 `casita` 启用 `spotify-home-hide.js`，过滤标识以 `|brand-ad` 结尾的广告区块。未开启隐藏播客推荐的选项。
- 播放页 `scrollsita` 使用 `spotify-scroll-ad.js`，过滤含字段 30 的赞助卡片。脚本识别路径中带 `/scrollsita/v1/scroll/spotify:track:` 和 22 位曲目 ID 的请求。仅通过查询参数传递曲目 ID 的请求不会被处理。

两个脚本固定到 [YuTalk 2026-12-16 的提交](https://github.com/YuTalk/tool/commit/0b8377b34db141ff2f1d1a8fbfd8b8c27ff31de2)。已用模拟响应检查广告卡片、普通内容和异常数据。实际效果取决于客户端请求与响应格式。
