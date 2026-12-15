<img src="https://slildisn.github.io/assets/84467c43af.webp" align="right" width="132" alt="CYRENE 看板娘">

<div align="center">

<img src="docs/banner.svg" alt="母鸡大战公鸡 · 横幅" width="100%">

# 🐔 母鸡大战公鸡 - 官方正版

![Official](https://img.shields.io/badge/Official-CYRENE%20Studio-gold)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![Phaser](https://img.shields.io/badge/Phaser-3.80.1-6699CC?style=for-the-badge)
![TowerDefense](https://img.shields.io/badge/Genre-Tower%20Defense-ff9a9a?style=for-the-badge)

**休闲塔防小游戏 —— 放置母鸡单位，收集玉米粒，抵御公鸡进攻，守护鸡窝基地。**

<a href="https://slildisn.github.io/iron-tomb-brawl/chicken/game.html">
  <img src="docs/play-button.svg" alt="进入游戏" width="300">
</a>

<sub>👆 点上面这颗蓝色按钮，浏览器直接开玩，不用下载、不用登录</sub>

</div>

---

## 🆕 最新版位置

最新横屏版已放在 **`chicken/` 目录**：

- 入口页：`index.html`（仓库根目录，已直接指向新版）／副本在 `chicken/index.html`
- 游戏本体：`chicken/game.html`
- 在线地址：https://slildisn.github.io/iron-tomb-brawl/chicken/game.html

> 仓库已清理铁墓大乱斗残留文件（game.html / launcher.html / manifest.json / sw.js），现在只包含《母鸡大战公鸡》。

本次更新内容：**横屏适配（横屏 10 列 / 1600 宽 / 卡槽单行）**，单位从 8 种扩充到 **70 种**，开局可自选 10 张卡组。

---

## 🐣 项目速览

| 🛡️ 塔防 | 🌿 休闲 | 🧠 策略 | 📱 自适应 |
| :--: | :--: | :--: | :--: |
| 5×9 / 5×10 草坪布阵<br>左边鸡窝、右边出兵口 | 一局三分钟<br>随时开、随时走 | 70 种单位 + 自选 10 张卡组<br>经济与站位的取舍 | 横屏 10 列 / 竖屏 9 列<br>底部卡牌、中间战场 |

---

## 🖼 游戏画面

<img src="docs/screenshot.svg" alt="游戏内画面" width="100%">

> 上方信息栏（波次 / 玉米粒） · 中间 5×9 战场 · 底部单位卡牌。

---

## 🎮 怎么玩

1. **捡玉米粒**：开局 50 玉米粒，天上会掉、母鸡会下，点一下 +25。
2. **选卡组**：开局先从已解锁单位里选 10 张带进本局。
3. **放单位**：点底部卡牌选中，再点草坪格子放置。
4. **守住鸡窝**：公鸡从右侧一波波冲过来，走到最左边会开始啹基地。
5. **一波清空**：场上公鸡清光且待刷队列空 → 进入 15 秒准备，再打下一波。

**撕过 5 波就是胜利。**

---

## 🐔 基础八单位

| 单位 | 造价 | 血量 | 作用 |
| :-- | --: | --: | :-- |
| 🟡 **母鸡** | 50 | 320 | 每 5 秒下一颗玉米粒，经济核心 |
| 🟠 **小鸡狙击手** | 100 | 220 | 同行有敌就开火，1.2 秒一发 26 伤害 |
| ⬜ **石头蛋** | 50 | 1500 | 纯肉盾，站着挨啄换输出时间 |
| 🔵 **冲锋小鸡** | 60 | 150 | 放下即向前冲 1 格，撞到第一只公鸡打 120 后自毁 |
| 💗 **治愈母鸡** | 120 | 280 | 不攻击，每 3 秒给周围 8 格友军回 10 血 |
| 💣 **炸弹小鸡** | 130 | 200 | 静默陷阱，公鸡贴脸引爆，3×3 范围 140 伤害 |
| 🟢 **高速连发鸡** | 75 | 200 | 0.6 秒一发 10 伤害，只打前方 3 格 |
| 🟣 **重甲反伤母鸡** | 150 | 3000 | 极厚血，被啄时反弹 25 伤害给公鸡 |

> 除以上八种外，另有经济 / 远程 / 坦克 / 治疗 / 爆破五大系共 70 种单位（寒冰小鸡、闪电母鸡、穿甲狙击、磐石蛋、圣光母鸡等），按解锁等级逐步开放。

---

## 🐓 敌人与波次

| 敌人 | 血量 | 速度 | 特点 |
| :-- | --: | --: | :-- |
| 大公鸡 | 260 | 26 | 基准杂兵 |
| 突袭公鸡 | 150 | 39 | 1.5 倍速快攻，血薄 |
| 巨型公鸡 | 900 | 12 | 体型 1.5 倍，每啄 3 口放一次 3×3 震慑 |

| 波次 | 普通 | 突袭 | 巨型 | 刷新间隔 |
| :-- | --: | --: | --: | --: |
| 第 1 波 | 5 | – | – | 4.0s |
| 第 2 波 | 8 | 2 | – | 3.5s |
| 第 3 波 | 10 | 4 | – | 3.0s |
| 第 4 波 | 12 | 6 | 1 | 2.5s |
| 第 5 波 · BOSS | 15 | 8 | 2 | 2.0s |

---

## 🔧 自带调试后台

右下角 **⚙** 点开：暂停 / 继续、手动刷公鸡、修改玉米粒、清空场上单位、战斗日志，方便调平衡和复现问题。

---

## ⚙️ 技术说明

| 项 | 说明 |
| :-- | :-- |
| 结构 | `chicken/index.html` 入口页 + `chicken/game.html` 游戏本体，内联 CSS + 纯 JS，无构建步骤 |
| 引擎 | Phaser 3.80.1，仓库根目录 `phaser.min.js` 优先，多个 CDN 兜底 |
| 美术 | 全色块 / SVG 绘制，零位图素材 |
| 适配 | 横屏 10 列 / 竖屏 9 列，高度反推格子，等比自适应 |

---

<div align="center">

**Official Version · CYRENE Studio** · [仓库](https://github.com/Slildisn/iron-tomb-brawl) · [在线试玩](https://slildisn.github.io/iron-tomb-brawl/chicken/game.html)

</div>

---

<div align="center">

**© 2024 CYRENE Studio. Designed & Directed by CYRENE.**

<sub>仓库名沿用 `iron-tomb-brawl`；内容只收录《母鸡大战公鸡》</sub>

</div>
