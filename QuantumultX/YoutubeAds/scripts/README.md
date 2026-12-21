# YoutubeAds · 脚本依赖

[Quantumult X 配置](../conf/YoutubeAds.conf)使用 devchristian1337 的 [YouTube 插件](https://github.com/devchristian1337/loon-plugins/blob/f403d119058a2486c8bc7592d9104dbb8a5116a0/Plugins/YouTube.lpx)和同一提交的两个脚本。本仓库只维护 conf。

| 功能 | 脚本 | QX 动作 |
|---|---|---|
| 视频中插广告请求 | [request.min.js](https://raw.githubusercontent.com/devchristian1337/loon-plugins/f403d119058a2486c8bc7592d9104dbb8a5116a0/Scripts/YouTube/request.min.js) | `script-echo-response` |
| 首页、推荐、搜索、Shorts 和播放页 | [response.min.js](https://raw.githubusercontent.com/devchristian1337/loon-plugins/f403d119058a2486c8bc7592d9104dbb8a5116a0/Scripts/YouTube/response.min.js) | `script-response-body` |

## 订阅和回退

在 `[rewrite_remote]` 中只启用一条 `YoutubeAds`。直接使用原生 QX 配置，关闭资源解析器，保留脚本 URL 中 `#` 后面的参数。

```ini
https://raw.githubusercontent.com/k23450987/Script-Conf-Bak/main/QuantumultX/YoutubeAds/conf/YoutubeAds.conf, tag=YoutubeAds, update-interval=172800, opt-parser=false, enabled=true
```

如需回退，用下行替换上行。

```ini
https://raw.githubusercontent.com/k23450987/Rewrite/refs/heads/master/AdBlock/YoutubeAds.conf, tag=YoutubeAds, update-interval=172800, opt-parser=true, enabled=true
```

## 功能范围

- `player` 和 `get_watch` 使用 `background_playback=true`。后台播放适用于脚本能识别的普通播放响应。画中画由 YouTube 与系统控制，脚本保留已有标记。可核对 [YouTube 的 iOS 画中画设置](https://support.google.com/youtube/answer/7552722?co=GENIE.Platform%3DiOS&hl=zh-Hans)。
- 本订阅没有字幕或歌词翻译开关，也不匹配字幕请求 `/api/timedtext`。原生字幕仍可手动使用。
- [上游 Loon 插件](https://github.com/devchristian1337/loon-plugins/blob/f403d119058a2486c8bc7592d9104dbb8a5116a0/Plugins/YouTube.lpx#L15-L16)提供字幕翻译开关 `translation_enabled`（默认关闭）和目标语言 `translation_target`（简体中文或美式英语）。该版本没有歌词翻译功能。
- 未启用频道屏蔽、隐藏 Shorts、画质调整或日志采样。
- `player/ad_break` 单独匹配，`echo_response=true` 让上游脚本返回空的广告响应。普通 `player` 规则不匹配其子路径。
- 沿用[旧配置](https://github.com/k23450987/Rewrite/blob/master/AdBlock/YoutubeAds.conf)的 5 条 QX 原生规则。移除旧版 JS 对底部导航和账号设置的改写。未移植 Loon 的空白视频响应、媒体采样或连接策略，未修改全局 UDP 设置。实际广告覆盖取决于客户端使用的接口。
- 更新前可对照[参数读取](https://github.com/devchristian1337/loon-plugins/blob/f403d119058a2486c8bc7592d9104dbb8a5116a0/src/YouTube/response.js#L24-L61)和 [QX 的二进制接口](https://github.com/crossutility/Quantumult-X/blob/master/sample-bytes-rewrite.js)。固定版本已做本地模拟，真机仍需验证锁屏续播、画中画及连续切换视频。
