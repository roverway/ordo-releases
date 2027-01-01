# 托管开源字体来源与校验记录（`fonts/`）

本目录仅托管**许可证允许原样再分发**、且**单文件 ≤ 20 MB**（可由 GitHub Raw / jsDelivr 共同提供固定 commit 直链）的开源静态字体。所有字体文件均为上游官方发布文件的**未修改副本**，并随目录保留原作者许可证全文。

> 受再分发条款限制的四款字体（MiSans、OPPO Sans 4.0、阿里巴巴普惠体 3.0、HarmonyOS Sans SC）不进入本目录，继续通过 `fonts.json` 引导至各自官方下载页。

## 托管明细

| 子目录 | 上游仓库 / 版本 | 上游固定 Commit | 许可证 | 静态文件（未修改） |
| :--- | :--- | :--- | :--- | :--- |
| `sarasa-ui-sc/` | `be5invis/Sarasa-Gothic` `v1.0.44` (`SarasaUiSC-TTF-Unhinted-1.0.44.7z`) | `7e4d1074d586870d64d8a8486b65d31bcb6b3b3d` | SIL OFL 1.1（`LICENSE`） | `SarasaUiSC-Regular.ttf` (400)、`SarasaUiSC-SemiBold.ttf` (600)、`SarasaUiSC-Bold.ttf` (700) |
| `lxgw-wenkai-lite/` | `lxgw/LxgwWenKai-Lite` `v1.530` | `b712c83d98acf977bacfb7fb010207802808bda9` | SIL OFL 1.1（`OFL.txt`，含 RFN 附加条款） | `LXGWWenKaiLite-Light.ttf` (300)、`LXGWWenKaiLite-Regular.ttf` (400)、`LXGWWenKaiLite-Medium.ttf` (500) |
| `lxgw-neo-xihei/` | `lxgw/LxgwNeoXiHei` `v1.309` | `b8e71b7135ff4a02cee5267481cbf2b85a4e9ed1` | IPA Font License 1.0（`LICENSE.md`、`LICENSE_CHS.md`） | `LXGWNeoXiHei.ttf` (400) |
| `zhuque-fangsong/` | `TrionesType/zhuque` `v0.212`（上游预发布，`ZhuqueFangsong-v0.212.zip`） | `803217b9663d1c6e1402e91acc94e4f572713d73` | SIL OFL 1.1（`LICENSE.txt`） | `ZhuqueFangsong-Regular.ttf` (400) |
| `smiley-sans/` | `atelier-anchor/smiley-sans` `v2.0.1` (`smiley-sans-v2.0.1.zip`) | `67e3821f4b06cbd7155fa6fa69daff4b6f311b76` | SIL OFL 1.1（`LICENSE`） | `SmileySans-Oblique.otf` (400) |

## 未在此目录重复托管的直链字体

- **Noto Sans SC 2.004**（400 / 500 / 700）：直接引用 `notofonts/noto-cjk@523d033d6cb47f4a80c58a35753646f5c3608a78`。
- **Noto Serif SC 2.003**（400 / 500 / 700）：直接引用 `notofonts/noto-cjk@9b0f1436e455d902de067a2501422e5dc71ad16b`。
- **LXGW WenKai Screen v1.530**（400，26,095,590 B）：单文件超过 jsDelivr 20 MB 上限，直接引用上游 Release 地址（仅标注国际路线）。

## 说明

- `update-pages.yml` 仅打包 `_site/updates.json` 和 `_site/fonts.json`，本目录不会进入 GitHub Pages 部署产物。
- `SarasaUiSC-TTF-Unhinted-1.0.44.7z` 已核对上游 `SHA-256.txt`：`a676ed879fe1d7dac33d5f7e0e84007a4e9469fa32604b0bd2899891f25423e5`。
