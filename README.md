# Christmas-tree v17.6 🎄

一棵纯前端的圣诞树：Canvas 2D 粒子螺旋树体 + 立体灯串 + 飘雪 + 烟花交互。
单文件、零依赖、无构建步骤，打开 `index.html` 就能跑。

![preview](preview.png)


## 在线预览

https://cxy624211-eng.github.io/Christmas-tree-v17.6/

## 特性

- **螺旋粒子树体**：约 1400 个粒子按 19 圈螺旋排布成圆锥，逐个做透视投影与深度排序，远淡近亮
- **灯串**：46 颗彩灯沿树身缠绕，独立相位脉冲，径向发光
- **树顶星**：五角星 + 呼吸光晕，缓慢自转
- **两层飘雪**：前景/背景视差、横向摆动
- **交互**：移动鼠标（或手指拖动）改变视角倾斜；点击/触摸放烟花
- **自适应**：devicePixelRatio 最高 2×，竖屏横屏、手机桌面都能满屏
- **无依赖**：不加载任何字体、图片、CDN 资源，离线可用

## 本地运行

```bash
# 直接双击 index.html，或
python -m http.server 8000
# 打开 http://localhost:8000
```

## 结构

```
index.html    # 全部内容（HTML + CSS + JS，约 12 KB）
.nojekyll     # 关闭 GitHub Pages 的 Jekyll 处理
README.md
```

## 版本

- v17.6 — 当前版本：粒子树体 + OAuth 设备流部署到 GitHub Pages
