# Game Design & Web Prototypes Showcase

> 独立游戏系统设计、叙事潜行架构与单文件 Web / Three.js 原型合集（纯白帽公开作品集，已脱敏）。

## 项目导航

| 类别 | 项目 | 状态 / 说明 | 目录 |
| --- | --- | --- | --- |
| 复杂系统 GDD | **《薪火七号 (ARK-07: EMBER)》** | 已附完整 Master GDD v18.0 原文、v20.2 演进摘要与网页可玩 Demo (`index.html`) | [`projects/ark-07-ember/`](./projects/ark-07-ember/) |
| 叙事潜行模拟 | **《正常工位》 (Normal Workstation)** | 三层解耦架构文档、5 结局设定与 Godot 4 迁移路线（预留 `index.html` 槽位） | [`projects/normal-workstation/`](./projects/normal-workstation/) |
| Web / 3D 原型 | **14 款单文件网页小游戏与复刻原型** | 已内置 8 款可直接在线试玩（共 9 个含《薪火七号》Demo 的单文件 HTML），其余预留 `index.html` 槽位 | [`games/`](./games/) |

## 目录结构

```text
.
├── index.html                  # GitHub Pages 静态作品集导航页
├── README.md                   # 仓库总览
├── PUSH_GUIDE.md               # 一键推送与 Pages 部署指引
├── LICENSE                     # MIT 开源协议
├── projects/
│   ├── ark-07-ember/           # 《薪火七号》完整 GDD v18.0 + v20.2 关键更新
│   └── normal-workstation/     # 《正常工位》架构设计卡与代码槽位
└── games/                      # 14 款网页小游戏原型说明卡与可玩 index.html
```

## 说明

- 本仓库为公开展示用作品集，不包含任何个人身份隐私信息。
- 部分单文件 HTML5 / Three.js 原型源码由开发者在对应历史会话导出后按目录名放入 `index.html`，启用 GitHub Pages 后即可通过 `index.html` 导航页直接试玩。
- 所有游戏与原型设计均采用 AI 协同工程工作流：开发者主导核心循环定义、规则与边界条件设计、对抗审计与回归验收。
