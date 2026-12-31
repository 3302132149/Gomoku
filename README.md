© 2026 3302132149(小杰). All rights reserved.
# Gomoku - 五子棋小游戏

纯净无广的单机五子棋，纯前端单文件 HTML5 网页，无框架、无构建工具、无后端依赖、无联网请求，浏览器打开即玩。

## 🎮 在线试玩
👉 [点击开始游戏](https://3302132149.github.io/Gomoku/)

## ✨ 特点
- 单文件 `index.html`，完全离线可运行
- 无广告、无登录、无联网，AI 全在浏览器本地计算
- 纯原生 JavaScript（ES6+），无 React/Vue
- 内嵌 AI：Web Worker + 内置开局库 + 迭代加深 Alpha-Beta 剪枝 + 局部战术判定
- 预置棋型数组，通过 8 种旋转/镜像变换复用，覆盖对称开局
- Canvas 2D 绘制棋盘与棋子，支持触屏与鼠标操作
- localStorage 保存未完成棋局、胜负战绩与连胜
- 零外部请求，全部资源内嵌

## 🛠️ 技术栈
| 层次 | 用到的技术 |
| --- | --- |
| 页面结构 | 单个 HTML5 文件，样式与脚本全部内嵌 |
| 样式 | CSS3：Grid、Flex、媒体查询、渐变、@keyframes、CSS 变量 |
| 棋盘 | Canvas 2D（getContext("2d")）绘制 15×15 网格、星位与棋子，非 DOM 或 SVG |
| 交互 | Canvas 坐标换算 + touch-action 处理点击与手机触摸 |
| AI | Web Worker（由 Blob 动态创建）+ 内嵌开局库 + 迭代加深 Alpha-Beta 剪枝 + 局部战术判定 |
| 开局库 | 预置棋型数组，通过 8 种旋转/镜像变换复用，覆盖对称开局 |
| 存储 | localStorage 保存未完成棋局、胜负战绩与连胜 |
| 动画 / 重绘 | 按需重绘 Canvas，落子与结算即时刷新 |
| 部署 | 纯静态托管，AI 全在本机运行，无任何外部请求 |

## 📦 本地运行
下载 `index.html`，双击用浏览器打开即可。
![五子棋小游戏截图](./Gomoku.png)
