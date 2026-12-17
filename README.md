# 青雾 · MistLift (Android Releases)

纯离线、无广告、隐私零联网的极简健身打卡安卓 App 官方发行页与安装包仓库（本仓库仅包含纯静态下载页与版本元数据，APK 安装包均托管在 GitHub Releases）。

---

## 📱 最新版本 / Latest Release

- **应用名称**：青雾（MistLift）
- **版本号**：`v2.19.0`（Build `22`）
- **发布文件**：`MistLift-v2.19.0.apk`（`3.78 MB` / `3,967,520` 字节）
- **SHA-256**：`E9AA076E3F25A92E9A2E937257495A7E1755480511BFE68313C77B104CC31FE3`
- **GitHub Pages 下载落地页**：<https://yuzhujunya.github.io/mistlift-releases/>
- **Release 版本页**：<https://github.com/yuzhujunya/mistlift-releases/releases/tag/v2.19.0>
- **官方直链**：<https://github.com/yuzhujunya/mistlift-releases/releases/download/v2.19.0/MistLift-v2.19.0.apk>

---

## ✨ 更新日志 (v2.19.0)

- **【记录】页最近删除直达**：在「最近打卡记录」正上方固定放置【最近删除】磨砂胶囊入口，支持删除后 5 秒即时撤销与一键复原（统计热力图与柱状图同步恢复）。
- **熄屏 / 锁屏闹钟提醒根治**：全面改用安卓原生 `AlarmManager.setAlarmClock` + 独立闹钟通知渠道 + `USAGE_ALARM` 声道循环响铃，搭配【设置】一键直达系统「锁屏显示与后台弹出」。
- **暂停与当日分时段续练**：每一次操作即时双端快照落盘（`localStorage` + IndexedDB），支持同一天早晚分时段接力打卡且不重复计入统计。
- **组次方向 / 单边配对标签**：绳索小臂默认 `UP / DOWN`，Y 拉默认 `LEFT / RIGHT` 双边配对展开与智能休息触发。

---

## 🇨🇳 国内访问与 Cloudflare Pages 部署说明

1. **微信 / QQ 分享提示**：下载页已内置 `MicroMessenger` / `QQ/` 检测，若在微信或 QQ 内直接点击，会自动提醒“点击右上角「⋯」→ 在浏览器中打开”避免下载被拦截。
2. **备用加速路由**：可在 `index.html` 顶部的 `MIRROR_PREFIXES` 或 `BACKUP_LINKS` 数组（或 `version.json` 的 `mirrors` 字段）填入你自建并实测可用的 Cloudflare Worker 反代前缀、Gitee Releases 或 123 云盘 / 蓝奏云链接，推送 `main` 后即刻生效。
3. **部署到 Cloudflare Pages（可选）**：
   - 登录 [Cloudflare Dashboard](https://dash.cloudflare.com/) → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**；
   - 选择 `yuzhujunya/mistlift-releases` 仓库；
   - 构建命令（Build command）**留空**，输出目录（Build output directory）填 **`/`**，点击保存部署即可获得国内更稳的静态分发域名（如 `https://mistlift-releases.pages.dev`）。
