# 上传到 GitHub 快速指引

1. 在 GitHub 新建一个公开仓库（例如 `game-design-and-web-prototypes`），**不要**勾选自动创建 README / LICENSE。
2. （可选）如果你希望网页小游戏可以直接通过 GitHub Pages 在线试玩，请在仓库内打开之前对应对话的 Canvas，将导出的单文件 `index.html` 放入对应子目录：
   - `projects/normal-workstation/index.html`
   - `games/scrapscrap-3d/index.html`
   - `games/paper-shredder-400/index.html`
   - `games/room-704-nightwatch/index.html`
   - `games/inception-civ-3d/index.html`
   - `games/tribe-backpack-3d/index.html`
   - `games/slingshot-era-3d/index.html`
   - `games/draw-legs-race-3d/index.html`
   - `games/number-gate-boss-3d/index.html`
   - `games/bounce-knife-tower/index.html`
   - `games/firewood-sandbox-3d/index.html`
   - `games/mecha-turret-range-3d/index.html`
3. 在本文件夹根目录打开终端，执行以下命令推送：

```bash
git init
git add .
git commit -m "feat: add game design docs and web prototype showcase"
git branch -M main
git remote add origin https://github.com/Hyna-hla/<你的仓库名>.git
git push -u origin main
```

4. （可选）打开 GitHub 仓库 `Settings -> Pages -> Source: Deploy from a branch (main / root)`，即可自动发布 `index.html` 作品集导航页。
