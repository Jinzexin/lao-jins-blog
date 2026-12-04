# GitHub 通过验证好用的项目

> 整理时间：2026-12-04 · 只收录实际部署过的项目

---

## 🎬 免费看电影：LibreTV（Next.js 迁移版）

- **上游开源项目**：`github.com/LibreSpark/LibreTV`（免费在线视频聚合搜索与观看平台）
- **技术栈**：Next.js 15 + TypeScript + Tailwind CSS，播放内核 ArtPlayer + hls.js
- **部署方式**：Cloudflare（本地有 `wrangler.jsonc` 部署配置）
- **核心功能**：多采集站聚合搜索、跨源同名聚合、HLS 广告过滤、直播/IPTV、播放进度同步、换源测速、豆瓣推荐

---

## 🎵 免费听歌：LX Web 在线音乐播放器

- **开源项目**：`github.com/linjioujiou/lx-web-music`
- **技术栈**：Cloudflare Pages + Pages Functions（搜索/取链/歌词三个 API 代理）
- **部署方式**：Cloudflare Pages（本地有 `wrangler.toml` + `functions/` + 部署痕迹）
- **核心功能**：多平台搜索（网易云/QQ/酷我/酷狗），使用 lx-music-desktop 自定义音源协议 + ikun 桌面音源解析播放链接，播放列表/歌词/音质降级

---

## 📧 无限自部署邮箱：cloud-mail

- **开源项目**：`github.com/maillab/cloud-mail`
- **部署方式**：Cloudflare Workers + D1 + KV + Email Routing（免费套餐），catch-all 收信进 Worker
- **核心功能**：一个域名无限创建邮箱、管理员后台、验证码自动识别（Workers AI）、支持 Resend 发件

---

## 🤖 Agent 大模型中转：magpie

- **开源项目**：`github.com/yetone/magpie`
- **说明**：本地 AI 网关，把订阅账号/官方 API/中转站统一挂进来，多个 Agent（Codex 等）共享模型池、一键切换模型、大模型破限


