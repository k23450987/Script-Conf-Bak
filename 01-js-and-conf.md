# 同时维护 JS 和配置

**2026-12-21 核对结果为 0 项。** 六个项目的 104 处有效脚本引用指向 42 个 GitHub 或 Gist 地址。本仓库不托管 JS。

| 可能需要自托管的脚本 | 当前处理 |
|---|---|
| AllInOne 的 `bstar.js` | 两条规则改用 Quantumult X 原生 `request-body`。 |
| AllInOne 的 `smzdm_remove_ads.js` | 引用原作者的[归档文件](https://raw.githubusercontent.com/blackmatrix7/ios_rule_script/master/script/archive/smzdm/smzdm_remove_ads.js)。 |
| StartUp 的 `v2ex.js` | 引用原作者[删除前的提交](https://raw.githubusercontent.com/ddgksf2013/Scripts/46189aa4bcd1957857c53d5b7d090877e2b6c6d9/v2ex.js)。 |
| B 站和小红书的站内脚本 | 两个 GitHub 镜像分别与站点原件逐字节一致。查看 [B 站](QuantumultX/Bilibili-Plus/scripts/)和[小红书](QuantumultX/XiaoHongShu/scripts/)的下载地址与 SHA-256。 |
| Spotify 的首页与播放页过滤脚本 | 两处均使用 [YuTalk 的同一提交](QuantumultX/Spotify/scripts/)。 |

若脚本失效，先检查原作者的归档、历史提交和可比对的镜像。确需自行维护时，把 JS 放在对应项目的 `scripts/` 目录，并同步修改 `conf/` 中的引用。

[查看只需维护配置的项目](02-conf-only.md)
