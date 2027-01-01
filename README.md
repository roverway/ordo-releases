# Ordo · 知序 — 官方发行

此仓库用于公开发布 Ordo 安装包、版本说明和更新清单。应用源码不包含在此仓库中。

- [下载安装包](https://github.com/roverway/ordo-releases/releases)
- [应用更新清单](https://roverway.github.io/ordo-releases/updates.json)
- [应用字体目录](https://roverway.github.io/ordo-releases/fonts.json)

## 发布渠道

正式版和 Beta 分别维护。Beta 可能含尚未稳定的功能，升级前建议备份数据。没有发布的渠道在清单中标记为 `null`。

从 [1.1.0-beta.13](https://github.com/roverway/ordo-releases/releases/tag/v1.1.0-beta.13) 起，应用支持自动和手动检查正式版、Beta 两条发布线。用户确认后交由浏览器下载，安装仍由用户手动完成。

## 安装

Android 下载 universal APK，按系统提示安装；Windows 下载 ZIP，退出旧版后解压运行；Linux 根据 CPU 架构选择 AppImage。安装和替换由用户确认。

Android 新版系统包名为 `com.a40aldev.ordo`，使用固定 Ordo 签名；发行前会核验所有 APK 的包名和证书。

从旧 `com.example.todo` 应用迁移时：先在旧版导出备份，安装新版（可与旧版并存），在新版导入备份并核对任务、项目、标签和提醒。重新确认通知等系统权限及必要的同步配置，数据核对完成后再卸载旧版。旧应用的数据目录不会被新版自动读取。

## 自动更新清单

发布、编辑或删除 Release 后，GitHub Actions 自动部署 Pages。也可以手动运行 Publish Update Feed。清单中包含安装包大小、SHA-256 和下载来源；JSON 不包含访问私有仓库的凭据。

此仓库的工作流只读取本仓库的公开发行内容，不访问私有源码仓库。

## 应用内字体目录

`fonts.json` 和 `updates.json` 由同一次 Pages 部署发布。`fonts/` 目录仅托管许可证允许原样再分发、且单文件 ≤ 20 MB 的五款开源静态字体（附带各原作者许可证全文，详情见 [`fonts/PROVENANCE.md`](fonts/PROVENANCE.md)）；`update-pages.yml` 只打包 `_site/updates.json` 和 `_site/fonts.json`，不会将 `fonts/` 打进 Pages 产物。

当前目录（`revision: 2`）提供 **8 款直装开源字体（共 16 个静态文件）** 与 **4 款仅官方页引导字体**：
- **三字重（3 × 静态文件）**：更纱黑体 `Sarasa UI SC 1.0.44`（400/600/700，本仓托管）、`Noto Sans SC 2.004`（400/500/700，上游直链）、`Noto Serif SC 2.003`（400/500/700，上游直链）、霞鹜文楷 Lite `v1.530`（300/400/500，本仓托管）。
- **单字重**：霞鹜新晰黑 `v1.309`（400，本仓托管，IPA 1.0）、朱雀仿宋 `v0.212`（400，本仓托管）、得意黑 `v2.0.1`（400 斜体 OTF，本仓托管）、霞鹜文楷屏幕版 `v1.530`（400，约 25 MB 超 jsDelivr 20 MB 上限，仅上游国际直链）。
- **官方引导（不镜像）**：MiSans、OPPO Sans 4.0、阿里巴巴普惠体 3.0、HarmonyOS Sans SC。

更新目录时，编辑 [`font-catalog/input.json`](font-catalog/input.json) 并增加 `revision`。若新增托管字体，请**先单独提交 `fonts/` 获取固定 commit SHA**，再在 `input.json` 中引用该固定 SHA（不要引用 `@main`），并使用 Ordo 源码中的生成器重新生成（不要手改输出）：

```bash
python3 "$ORDO_SOURCE/tool/build_font_manifest.py" font-catalog/input.json fonts.json --font-dir "$FONT_DIR"
```

`FONT_DIR` 只用于本地扁平校验。复核许可、署名、镜像和客户端安装后，将输入与生成结果同时纳入默认分支。首次部署前，将 `github-pages` 环境的部署策略收窄为仅允许 `main` 分支，去掉 `v*` 标签规则；否则历史标签的工作流仍可用只有 `updates.json` 的产物覆盖 Pages。默认分支上的 relay 会接手被拒绝的历史 Release 事件。手动运行 **Publish Update Feed** 时也只选 `main`。

部署后分别使用客户端实际配置的三个 `fonts.json` URL（不要加临时查询参数）核对 `revision` 与文件摘要，再检查 `updates.json`。Fastly／Gcore 从默认分支取同一份目录，在不同网络的缓存和连通性可能不同；在目标网络单独验收，不把它们视为独立源站。若镜像滞留旧版，先核对默认分支与 Pages 再按 [jsDelivr 缓存刷新工具](https://www.jsdelivr.com/tools/purge)处理 `@main/fonts.json`。回退也使用更高的 `revision` 重新生成，不能重发旧水位。
