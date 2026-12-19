# 《正常工位》 (Normal Workstation)

单屏官僚潜行、桌下语义逻辑总线布线与 UI 拆解模拟游戏（`v0.5` M1 垂直切片阶段）。

## 核心机制

- **表层职场合规**：对照《员工守则》审批表单、回复主管王建业消息、应付巡检抽查。
- **桌下 ZK-7 语义逻辑总线**：通过分流 / 改写 / 拦截 / 克隆芯片操控工位信号流。
- **拆解桌面 UI 控件**：在紧急情况下把暴露条、倒计时、退格键、部门小地图拆作电路元件使用，并承担永久的感官或玩法代价。

## 架构设计（面向 Godot 4 迁移）

项目严格执行零外部图片与三层解耦约束：

1. **静态数据层**：`js/data.js`、`js/story.js`、`js/tuning.js`（100% 可 JSON 序列化）
2. **纯规则状态机层**：`js/rules.js`（零 DOM、零原生定时器依赖）
3. **只读视图层**：`js/view.js`

配套自动化校验：`tools/check-layers.cjs`、`tools/test.cjs`、`tools/bot.cjs`。

## 第一章「试用期」

围绕 0417 工位临时工林默与周秀英（0418）、许向阳/许明、王建业、鼹鼠展开，包含 5 个结局分支：`转正-主动举报`、`转正-无意折跃`、`公开`、`延期`、`辞退`。

## 后续方向

探索 3D Godot 4 演进版本《正常工位 · 无限中枢》（实体印章、拧开机箱、撬取硬件、投币租盒），并已验证单文件 Three.js 3D 网页原型方向。

[试玩第一章](https://hyna-hla.github.io/game-design-and-web-prototypes/projects/normal-workstation/) · [独立源码与回归测试](https://github.com/Hyna-hla/normal-workstation)

本目录同步独立仓库的 index.html、css 和 js，保留相对路径，下载后也可离线运行。
