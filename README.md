# Game Design & Web Prototypes Showcase

[打开作品集](https://hyna-hla.github.io/game-design-and-web-prototypes/) · [试玩薪火七号](https://hyna-hla.github.io/game-design-and-web-prototypes/projects/ark-07-ember/) · [试玩正常工位](https://hyna-hla.github.io/game-design-and-web-prototypes/projects/normal-workstation/)

## 项目导航

| 类别 | 项目 | 状态 / 说明 | 目录 |
| --- | --- | --- | --- |
| 复杂系统 GDD | **《薪火七号 (ARK-07: EMBER)》** | 已附完整 Master GDD v18.0 原文、v20.2 演进摘要与网页可玩 Demo (`index.html`) | [`projects/ark-07-ember/`](./projects/ark-07-ember/) |
| 叙事潜行模拟 | **《正常工位》 (Normal Workstation)** | 三层解耦架构文档、5 结局设定与 Godot 4 迁移路线，附可玩第一章 | [`projects/normal-workstation/`](./projects/normal-workstation/) |
| 关卡规划 | **《湮灭边境》** | 双环路线、16 个资源点、5 个缩圈阶段与 6 项灰盒验收目标 | [交互地图](https://hyna-hla.github.io/game-design-and-web-prototypes/projects/annihilation-frontier/) |
| Web / 3D 原型 | **14 款单文件网页小游戏与复刻原型** | 8 款可直接试玩，6 款提供设计文档 | [`games/`](./games/) |

## 目录结构

```text
.
├── index.html                  # GitHub Pages 静态作品集导航页
├── README.md                   # 仓库总览
├── PUSH_GUIDE.md               # 一键推送与 Pages 部署指引
├── LICENSE                     # MIT 开源协议
├── projects/
│   ├── ark-07-ember/           # 《薪火七号》完整 GDD v18.0 + v20.2 关键更新
│   ├── annihilation-frontier/  # 《湮灭边境》交互关卡示意图
│   └── normal-workstation/     # 《正常工位》架构设计与第一章游戏
└── games/                      # 14 款网页小游戏原型说明卡与可玩 index.html
```

## 说明

- 本仓库为公开展示用作品集，不包含任何个人身份隐私信息。
- 首页可按试玩状态筛选。补充原型时，将运行文件与说明放入同一目录，并为对应卡片加入试玩链接。
- 所有游戏与原型设计均采用 AI 协同工程工作流：开发者主导核心循环定义、规则与边界条件设计、对抗审计与回归验收。
