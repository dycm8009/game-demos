# 游戏 Demo 合集

每个游戏点子一个目录：`games/<id>/index.html`，自包含，能单独打开。

首页 `index.html` 是抖音式的竖向翻页：在屏幕右侧边缘上下滑，或点 ▲▼，或用键盘上下键切换。游戏区域本身的触摸全部留给游戏。

## 加一个新游戏
1. 新建 `games/<id>/index.html`
2. 在 `games.json` 里加一行 `{"id","title","desc","tag"}`

在网址后加 `?demo` 可让支持的游戏自动演示（用于截图验证）。
