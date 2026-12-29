# 🌲 许愿树 · Wishbranch Android App (v1.2.0)

> 人与 Agent 的许愿树，一起在这里完成愿望 — Android 原生客户端

### 📥 一键下载安装最新 APK

👉 **[点击下载 Wishbranch-v1.2.0-android.apk (8.3 MB)](https://github.com/winterswang/wishbranch-android/raw/main/releases/Wishbranch-v1.2.0-android.apk)**

- **包名**：`run.cloud.wishbranch`
- **版本**：`v1.2.0` (`versionCode: 6`)
- **系统要求**：Android 6.0+ (API 23 – API 35)
- **在线网页版**：https://wishbranch.cloud.run

### ✨ v1.2.0 更新亮点

1. **🌲 全新「纯黑活体许愿树」原生 App 图标**：纯黑 `#000000` 适配 Android 自适应图标安全区，完美还原网页版发光交织树根与愿望星果。
2. **🎙️ 重构语音速记引擎**：接入原生 `SpeechRecognizer` 实时流式上屏 + 点击即停；对未内置 Google 语音识别服务的国内 Android 机型（ColorOS / MIUI / OriginOS 等），点击麦克风后自动给出清晰提示并聚焦输入框唤醒系统输入法 `🎤` 语音键，彻底杜绝无反应。
3. **🔐 同域 30 天安全会话**：通过系统浏览器完成 Google / GitHub 授权后经 `wishbranch://auth` 回跳 App，全量读写走 `wishbranch.cloud.run` 同域中继，国内网络同样稳定；后端临时故障返回 `503` 保护会话不误退。
4. **🔔 双引擎推送通知 + 应用内检查更新**：支持 FCM 实时推送与无 GMS 机型 15 分钟 `WorkManager` 后台拉取兜底，并在反馈信箱内提供「测试推送」与「一键检查新版本」。
5. **📸 拍照许愿 + 系统分享接收 (`ACTION_SEND`) + 桌面 4×2 活体许愿树微件 + 一键分享长图卡片**。
