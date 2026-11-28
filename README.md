# 大肥鱼语音助手（iOS 测试版）

这是“大肥鱼”Siri 语音任务测试构建仓库。

## 当前版本

v1.3 使用 Apple 官方支持的 **Siri + App Intents** 流程：

- 对 Siri 说“用大肥鱼执行任务”；
- Siri 询问并收集口述任务；
- 大肥鱼自动打开新会话并立即发送；
- DeepSeek 完成任务后自动朗读最终结果；
- 原有的锁屏“新建提醒”操作继续保留。

> iOS 不允许普通第三方 App 在锁屏状态下长期监听自定义唤醒词。自定义唤醒词只能在 App 位于前台时实现；锁屏免操作入口必须借助 Siri、快捷指令或其他系统能力。

## 仓库结构

- `fish-pocket.patch`：v1.2.4 基础功能和可重签名导入包流程。
- `voice-task-v1.3.0.patch`：中文“大肥鱼”Siri 语音任务、自动发送与自动朗读功能。
- `.github/workflows/build-fish-pocket-ipa.yml`：macOS/iPhoneOS ARM64 构建流程。
- `ipa-delivery-cert.pem`：仅用于加密临时下载地址的公钥证书，不包含私钥。

构建以公开上游提交 `f43b35de861d2b4ca25b35606e55cbb29904e75c` 为基线，确保每次结果可复现。

## 获取 IPA

1. 打开仓库的 **Actions** 页面。
2. 选择 **Build Fish Pocket iPhone IPA**。
3. 点击 **Run workflow**。
4. 构建成功后，从 Actions Artifact 或仓库草稿 Release 下载 `DaFeiYuVoice-v1.3.0-*-resignable.ipa`。

`*-resignable.ipa` 会移除分享扩展、Widget/实时活动和 Watch App，仅保留主 App 与必需 Framework；随后在 macOS 上按 Framework → 主 App 的顺序写入并严格校验可替换的 ad-hoc 临时签名，避免部分手机签名工具在无签名 Mach-O 上扩槽时破坏 CodeDirectory。它不包含 Apple 正式签名；签名工具仍须用同一证书替换主 App 及所有 Framework 的临时签名，并嵌入匹配的描述文件。
