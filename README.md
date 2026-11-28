# Fish Pocket Voice（iOS 测试版）

这是 Fish Pocket 的 iOS 语音提醒测试构建仓库。

## 当前版本

第一版使用 Apple 官方支持的 **Siri + App Intents** 流程：

- iPhone 锁屏时可先用系统“嘿 Siri”唤醒；
- 口述提醒标题和时间；
- Siri 调用 Fish Pocket 的“新建提醒”操作；
- App 按用户在“设置 → Siri 提醒”中的授权与写入开关保存提醒。

> iOS 不允许普通第三方 App 在锁屏状态下长期监听自定义唤醒词。自定义唤醒词只能在 App 位于前台时实现；锁屏免操作入口必须借助 Siri、快捷指令或其他系统能力。

## 仓库结构

- `fish-pocket.patch`：在上游 Fish Pocket 固定版本上应用的功能修改，包含清理混合签名的导入包流程。
- `.github/workflows/build-fish-pocket-ipa.yml`：macOS/iPhoneOS ARM64 构建流程。
- `ipa-delivery-cert.pem`：仅用于加密临时下载地址的公钥证书，不包含私钥。

构建以公开上游提交 `f43b35de861d2b4ca25b35606e55cbb29904e75c` 为基线，确保每次结果可复现。

## 获取 IPA

1. 打开仓库的 **Actions** 页面。
2. 选择 **Build Fish Pocket iPhone IPA**。
3. 点击 **Run workflow**。
4. 构建成功后，从 Actions Artifact 或仓库草稿 Release 下载 `*-clean-import.ipa`。

`*-clean-import.ipa` 会移除旧签名、分享扩展、Widget/实时活动和 Watch App，仅保留主 App 与必需 Framework。它不包含 Apple 个人签名；签名工具必须用同一证书递归签署主 App 及所有 Framework，并嵌入匹配的描述文件。
