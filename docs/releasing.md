# 发布与应用市场提交

**Telegram 瞬间同步** 已在 [Halo 应用市场](https://www.halo.run/store/apps/app-sduzcitl) 上架。市场应用 ID 为 `app-sduzcitl`，插件内部 ID 为 `telegram-moment`。首次上架资料见 [应用市场资料](appstore.md) 和 [重新提交清单](appstore-resubmission.md)。

本地验证见 [首次发布记录](plans/2026-10-26-store-release-validation.md) 和 [1.1.1 验证记录](plans/2026-12-13-1.1.1-dependencies.md)。下列清单用于每次正式发布时复核。

## 构建与版本

使用 Java 21、Node 24.24.0、pnpm 10.34.10 和仓库 Gradle Wrapper 8.14.9。WSL Docker 与 Actions 均执行完整 `clean build`，包括 Java 测试、UI 测试、类型检查和打包。DevTools 使用 0.9.0；运行 API 基线保留 Halo 2.22.11，避免引入模板的 SNAPSHOT。

```powershell
wsl --exec bash /mnt/d/IdeaProjects/halo-plugin-telegram-moment/scripts/build.sh '-Pversion=1.1.1'
Get-FileHash build/libs/plugin-telegram-moment-1.1.1.jar -Algorithm SHA256
```

版本参数必须加引号，避免 Windows PowerShell 拆分参数。日常构建默认 SNAPSHOT；发布通过 `-Pversion` 注入版本，不修改源文件。发布 tag 支持 `v1.0.0`、`1.0.0`、`v1.0.0-rc.1` 等，预发布仅接受 alpha/beta/rc 数字序号。

## 发布前检查

- [ ] 工作区提交并推送，目标提交的 GitHub CI 通过。
- [ ] 使用正式版本参数构建，检查 JAR 内的 `plugin.yaml` 版本、`logo.png`、`console/main.js`、`console/style.css`。
- [ ] 在最低支持版本和当前稳定 Halo 中安装；安装瞬间依赖，检查启停、配置、管理权限和卸载。
- [ ] 检查 Secret 迁移、无效引用和公网 HTTPS 代理；参考本轮验证记录，区分模拟协议与真实 Telegram 验证。
- [ ] 整理 [版本说明](../CHANGELOG.md)，确认 README、隐私说明、兼容性和截图与实际版本一致。
- [ ] 确认发布标签指向包含最新工作流的提交。发布 GitHub Release 后分别核对 GitHub 附件、市场版本和市场 README。

## 首次上架

1. 申请 Halo 应用市场开发者，创建插件应用，记录真实的 `app-…` ID。
2. 填写应用简介、兼容性、仓库与问题反馈链接、使用说明和数据流向。**在商店许可证字段明确填写 GPL-3.0 并保存**，与制品一致；README 或 JAR 声明不能代替该字段。许可链接及素材来源见 [许可证说明](license.md)。
3. 上传正式 JAR 和 [插件图标](../src/main/resources/logo.png)。图标使用 OpenAI 图像生成工具制作，随仓库按 GPL-3.0 分发；素材说明见 [Logo 设计记录](plans/2026-10-27-plugin-logo.md)。不是 Telegram 或 Halo 官方品牌标识。
4. 上传真实页面截图到商店的**截图字段**：1.1.0 使用 [运行状态页](screenshots/v1.1.0/runtime-status.png) 和 [插件配置页](screenshots/v1.1.0/plugin-configuration.png)，采集说明见 [截图记录](screenshots/v1.1.0/README.md)。公开前复查敏感信息；不以旧图、封面或设计稿替代当前运行截图。
5. 完成人工代码审查和主要功能路径验证，核对资料、截图及外链后提交审核。被驳回后按要求修改并重新提交，确认新审核快照包含修正；仓库检查通过不代表商店表单已更新或市场审核通过。

## 自动同步应用市场与 README

在 Halo 官网为个人令牌勾选「应用市场开发者」下的「版本管理」和「同步 GitHub README」，将令牌保存为 GitHub Actions 仓库密钥 `HALO_PAT`。不要把令牌写入仓库。仅确认密钥存在无法验证权限或有效期。

[CD 工作流](../.github/workflows/cd.yaml) 在 GitHub Release 发布时触发。通过版本校验和完整构建后，工作流将制品上传到 GitHub 和 Halo 应用市场，市场版本发布后再从应用绑定的公开 GitHub 仓库同步 README。普通推送不会触发市场同步。

如果 README 同步失败，工作流会报错，但已发布的市场版本不会回滚。先检查市场上的版本、仓库地址和令牌权限，再单独补同步 README，避免重复发布。

依据：[官方发布流程](https://docs.halo.run/developer-guide/app-store/publish-app)、[审核指南](https://docs.halo.run/developer-guide/app-store/app-review-guidelines)、[发布检查清单](https://docs.halo.run/developer-guide/plugin/release-checklist)、[工作流 v5.0.1](https://github.com/halo-sigs/reusable-workflows/tree/v5.0.1)。
