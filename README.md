# 大肥鱼语音助手（iOS 测试版）

这是“大肥鱼”Siri 语音任务测试构建仓库。

## 当前版本

v1.5.3 基于 fish-pocket 最新上游提交 `5441a95`，保留 Apple 官方支持的 **Siri + App Intents + ActivityKit** 流程，并吸收上游新增的活动页、桌宠、TTS 3.0、自定义音色、Mini Apps、Bot/记忆/存储与引擎稳定性改进：

- 可对 Siri 说“用大肥鱼执行任务”“让大肥鱼帮我”“把任务交给大肥鱼”等自然说法，Siri 收集口述内容后打开新会话并立即发送；
- 语音任务在前台立即建立 Live Activity；真实任务点灵动岛返回对应会话，无任务待命入口直接返回首页；
- 设置内可显示独立的灵动岛快捷入口、查看 ActivityKit 错误并结束残留活动；
- “后台运行大肥鱼”可选择闲置 15/30 分钟或 1/2/4 小时后自动关闭；任务运行期间不计时，任务完成后重新计时，到时同时关闭后台与灵动岛；
- 会话列表顶部的电源按钮会立即停止本次后台运行和实时活动并返回主屏幕，但不修改后台设置，也不会删除或取消当前会话；
- 安装包仅保留简体中文，移除其他语言资源和 App 内语言切换入口；
- 原生能力直接执行；需要点按其他 App 时只启动一次 iCTRL，等待真实 `/whoami` 就绪后才继续；只有本次由大肥鱼启动的服务才在结束后请求停止；
- DeepSeek 完成任务后自动朗读最终结果；
- 原有的锁屏“新建提醒”操作继续保留。

> iOS 不允许普通第三方 App 在锁屏状态下长期监听自定义唤醒词。自定义唤醒词只能在 App 位于前台时实现；锁屏免操作入口必须借助 Siri、快捷指令或其他系统能力。

## 仓库结构

- `voice-task-v1.5.2-full.patch`：以最新上游提交为基线的完整合并补丁，作为历史完整基线，构建时先应用它，再应用 voice-task-v1.5.3.patch 修复后台恢复与对话自动开启手机控制。
- 以下旧补丁仅保留为历史归档，不再参与 v1.5.3 构建：`fish-pocket.patch`、`voice-task-v1.3.0.patch` 至 `voice-task-v1.5.1-full.patch`。
- `voice-task-v1.3.0.patch`：中文“大肥鱼”Siri 语音任务、自动发送与自动朗读基础功能。
- `voice-task-v1.4.0.patch`：即时 Live Activity、原生能力优先与 iCTRL 自动启停。
- `voice-task-v1.4.1.patch`：删除无效半屏入口、iCTRL 真实就绪状态机、可观测后台保活与灵动岛诊断。
- `voice-task-v1.4.2.patch`：无任务待命灵动岛入口、首页深链与终止时尽力清理残留活动。
- `voice-task-v1.4.3.patch`：Siri 自然语言触发词、灵活语义匹配与六语种快捷指令词库。
- `voice-task-v1.4.4.patch`：后台闲置自动关闭、任务期间暂停计时、到时同步关闭灵动岛，并将安装包缩减为仅简体中文。
- `.github/workflows/build-fish-pocket-ipa.yml`：macOS/iPhoneOS ARM64 构建流程。
- `ipa-delivery-cert.pem`：仅用于加密临时下载地址的公钥证书，不包含私钥。

构建以公开上游提交 `5441a95af415b5d6c129493b9b656eea8c1acc24` 为基线，确保每次结果可复现。

## 获取 IPA

1. 打开仓库的 **Actions** 页面。
2. 选择 **Build Fish Pocket iPhone IPA**。
3. 点击 **Run workflow**。
4. 构建成功后，从 Actions Artifact 或仓库草稿 Release 下载 `DaFeiYuVoice-v1.5.3-build24-*-hybrid-island-*-resignable.ipa`。

构建只输出 `hybrid-island` 版本，保留 Live Activity 扩展，按 Framework → Live Activity 扩展 → 主 App 的顺序写入并严格校验 4KB 可替换 ad-hoc 临时签名；同时移除分享扩展和 Watch App，并实体化全部符号链接。它不包含 Apple 正式签名；签名工具仍须替换全部临时代码签名并嵌入匹配描述文件。

v1.5.3 新增增量补丁 `voice-task-v1.5.3.patch`。对话中可直接请求“开启 iCTRL”，服务开启后保留运行。执行跨 App 任务则自动启动并等待服务就绪，回调返回时不再误停。后台音频中断或服务重置后自动恢复，闲置计时仅计算后台时间，一键退出继续只作用于本次运行。
