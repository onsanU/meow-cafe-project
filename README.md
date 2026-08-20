# 🐱 Meow Cafe · AI 猫猫陪伴助手（咪咪咖啡网页）

> "3 秒治愈的专属猫猫陪伴" —— 会动、会聊、有灵魂的猫猫咖啡馆网页应用

一个集电子宠物 + AI 聊天 + 治愈小游戏 + 创意工坊于一体的猫猫主题网页应用。问卷匹配专属猫猫，与三只性格各异的 AI 猫猫（奶油 / 橘橘 / 黑黑）互动，还能逛绘卷、写明信片、抽运势签、点人气菜单、生成性格桌宠。

## ✨ 功能特性

| 模块 | 亮点 |
|------|------|
| 🏠 主页 | 猫猫匹配问卷 · 8 只 p5 动态猫撒小鱼干聚集 · 毛玻璃驻店猫咪卡 |
| 🍼 奶油 | 专注聊天界面 · 真 AI 流式聊天（多轮记忆）· 摸摸养成 4 级亲密度 · 健康小本本 |
| 🍊 橘橘 | 大胃王接食物游戏（5 级胖瘦）· 橘橘游戏厅（3 个外链小游戏入口） |
| 🐈⬛ 黑黑 | 梦境世界切换 · 深夜安慰陪伴 · 酷狗风音乐面板 + 网易云 AI 推荐 |
| 🐱 小白 | 性格桌宠生成器（6 性格 × 15 动画）· 桌宠 AI 对话 / 喂食 / 换装 |
| 🎨 绘卷 | 日系手卷画廊 · 明信片工坊（canvas 合成下载）· 每日运势签 |
| 🎨 我的绘卷 | 图库随机图 + AI 三行俳句（中文+日文）· 标题/俳句就地编辑 · 收藏进画卷 · 下载 PNG |
| ☕ 菜单 | 外卖风购物车 · 结算总价分档问候 · 结算猫猫制作动画 · "主人破例"彩蛋 |

## 🛠️ 技术栈

- 纯 HTML / CSS / JS（无框架），config.js 单一数据源驱动全站
- p5.js（动态猫动画、插画）、Web Audio API（合成音效）、Canvas（明信片/绘卷）
- localStorage（亲密度、健康记录、歌单、桌宠、我的绘卷、运势持久化）
- FastAPI 后端（医小喵）集成：AI 流式聊天、AI 俳句、网易云音乐代理
- Ollama qwen2.5:7b 本地大模型（零 API 成本、数据不出本机）

## 🚀 快速开始

### 方式一：纯前端（无需后端）
直接双击 `MeowCafe/index.html` 打开（file:// 协议），前端功能全可用。

### 方式二：完整功能（含 AI 聊天）
```bash
# 1. 启动医小喵后端（Ollama + FastAPI，猫咖挂载在 /cafe）
cd 医疗健康智能问答助手 && bash start.sh

# 2. 浏览器访问
http://localhost:8000/cafe/
```

### 局域网 / 公网分享
- 局域网：Windows `netsh interface portproxy` 转发 8000 → WSL IP，访问 `http://<局域网IP>:8000/cafe/`
- 公网：Cloudflare quick tunnel 指向 localhost:8000，得到随机 trycloudflare.com 域名

## 📚 文档

| 文档 | 说明 |
|------|------|
| [docs/咪咪咖啡网页-PRD.md](docs/咪咪咖啡网页-PRD.md) | 产品需求文档 |
| [docs/AI需求验证-咪咪咖啡网页.md](docs/AI需求验证-咪咪咖啡网页.md) | 需求验证 |
| [docs/咪咪咖啡网页-UIUX设计文档.md](docs/咪咪咖啡网页-UIUX设计文档.md) | UI/UX 设计规范 |
| [docs/咪咪咖啡网页-UIUX原型.html](docs/咪咪咖啡网页-UIUX原型.html) | 可交互原型（双击打开） |
| [docs/咪咪咖啡网页-项目总结.md](docs/咪咪咖啡网页-项目总结.md) | 项目总结报告 |

## 📁 项目结构

```
meow-cafe-project/
├── README.md
├── docs/            ← 课程交付文档（PRD/UIUX/需求验证/项目总结）
└── MeowCafe/        ← 猫咖前端完整代码
    ├── index.html / cream.html / orange.html / black.html
    ├── gallery.html / menu.html
    ├── config.js    ← 数据驱动核心（改这里全站更新）
    ├── stats.js / sound.js / generate.py
    ├── js/p5.min.js
    └── images/      ← 形象图 / 动猫 / 图库(23) / 动画(mp4)
```

## 👥 团队

王鹏成 · 刘金超 · 吴晓莉 · 黄慧玉（课程小组项目）

## 📄 License

MIT
