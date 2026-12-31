平时主要记录 Windows、硬件与 PC 游戏的排障过程，也做一些桌面应用和工具，给常用的开源项目提问题和改动。

## 排障与 QA 记录

- [Windows 11 上 RX 6800 XT 爆音和鼠标卡顿的排查记录](./cases/rx-6800-xt-audio-stutter-mpo-aspm.md) — 用 WPR 抓到 AMD 驱动 MPO 路径约 101 ms 的显卡 DPC，并记录 PCIe 省电对照与关闭 MPO 后的复测
- [arknights-web-audio-qa](https://github.com/wzhs-114/arknights-web-audio-qa) — 《明日方舟》与《明日方舟：终末地》PC 端网页音频调查。对比罗德岛动态频道、公告与网页活动。录屏和采样显示，《终末地》公告与活动共用同一条 Windows 音频会话，游戏内四项音量归零后，只有公告切换仍有声。附 [17 段实测数据](https://github.com/wzhs-114/arknights-web-audio-qa/blob/main/docs/data/windows.csv) 和 [音量联动工具](https://github.com/wzhs-114/arknights-web-audio-qa/blob/main/docs/tool-usage.md)。

## 开源贡献

- [WhiteBr1ck/agy-powertools](https://github.com/WhiteBr1ck/agy-powertools)
  - 反馈长对话输入预测漏读最新回复（[Issue #374](https://github.com/WhiteBr1ck/agy-powertools/issues/374)）；[PR #404](https://github.com/WhiteBr1ck/agy-powertools/pull/404) 中的截断前脱敏、按端点与 API Key 隔离缓存、强制刷新等核心改动被上游采纳，随 `v2.20.0-beta.17` 发布并在 [`25e267e`](https://github.com/WhiteBr1ck/agy-powertools/commit/25e267ea2f47f643b2c53adb3d3c9680ac9b4f5a) 保留共同作者署名
  - 提议为额度页增加本地离线快照、账号备注与消耗曲线（[Issue #375](https://github.com/WhiteBr1ck/agy-powertools/issues/375)），已采纳并在 `v2.20.0-beta.14` 上线

## 公开项目

- [ListenTogether](https://github.com/wzhs-114/ListenTogether) — 基于 MusicParty 二次开发的 Windows 同步听歌应用，支持桌面开房、浏览器入房、网易云与 B 站混排及桌面歌词
- [Cursor Studio](https://github.com/wzhs-114/CursorStudio) — Windows 11 系统指针主题管理工具（CUR / ANI），支持按前台应用或游戏自动缩放，切出后恢复桌面大小
