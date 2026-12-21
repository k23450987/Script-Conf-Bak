# Script-Conf-Bak

Quantumult X 重写配置。收录原订阅出现 404、规则不兼容、作者当前版本无法从原 GitHub 地址取得，或需要适配 QX 的项目。

| 维护范围 | 项目数 | 清单 |
|---|---:|---|
| 同时维护 JS 和配置 | 0 | [脚本托管情况](01-js-and-conf.md) |
| 只维护配置 | 6 | [修复记录和来源](02-conf-only.md) |

## 订阅地址

在 Quantumult X 中替换对应项目的旧地址，每项只订阅一次。YoutubeAds 请使用 [原生 QX 订阅行](QuantumultX/YoutubeAds/scripts/)（`opt-parser=false`），其他项目保留原标签和参数。

| 标签 | 配置 | 脚本来源 |
|---|---|---|
| AllInOne | [AllInOne.conf](https://raw.githubusercontent.com/k23450987/Script-Conf-Bak/main/QuantumultX/AllInOne/conf/AllInOne.conf) | [3 个地址](QuantumultX/AllInOne/scripts/) |
| StartUp | [StartUp.conf](https://raw.githubusercontent.com/k23450987/Script-Conf-Bak/main/QuantumultX/StartUp/conf/StartUp.conf) | [28 个地址](QuantumultX/StartUp/scripts/) |
| Bilibili-Plus | [Bilibili-Plus.conf](https://raw.githubusercontent.com/k23450987/Script-Conf-Bak/main/QuantumultX/Bilibili-Plus/conf/Bilibili-Plus.conf) | [2 个地址](QuantumultX/Bilibili-Plus/scripts/) |
| XiaoHongShu | [XiaoHongShu.conf](https://raw.githubusercontent.com/k23450987/Script-Conf-Bak/main/QuantumultX/XiaoHongShu/conf/XiaoHongShu.conf) | [1 个地址](QuantumultX/XiaoHongShu/scripts/) |
| Spotify | [Spotify.conf](https://raw.githubusercontent.com/k23450987/Script-Conf-Bak/main/QuantumultX/Spotify/conf/Spotify.conf) | [6 个地址](QuantumultX/Spotify/scripts/) |
| YoutubeAds | [YoutubeAds.conf](https://raw.githubusercontent.com/k23450987/Script-Conf-Bak/main/QuantumultX/YoutubeAds/conf/YoutubeAds.conf) | [2 个地址](QuantumultX/YoutubeAds/scripts/) |

每个项目独立存放在 [QuantumultX/](QuantumultX/) 下。`conf/` 存放订阅文件，`scripts/` 记录脚本来源。客户端直接下载远程脚本，无需手动复制 JS 或 Data 文件。

配置保留原作者署名。[AllInOne](QuantumultX/AllInOne/) 源自 blackmatrix7 的 ios_rule_script，附带[上游许可](QuantumultX/AllInOne/LICENSE)。StartUp、Bilibili-Plus 和 XiaoHongShu 源自 ddgksf2013。Spotify 采用 Amlabort 的配置，首页和播放页过滤脚本来自 YuTalk。YoutubeAds 使用 devchristian1337 的请求及响应脚本。
