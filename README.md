# Darkroom 调色学习卡片库 (Color Grading Library)

个人调色学习卡片归档库，收录各期摄影/后期调色教程的 2x 高清学习卡片、Before/After 对比图与结构化调色配方（`recipe.json`）。

- **在线画廊（GitHub Pages）**：[https://huanggomery.github.io/color-grading-lib/](https://huanggomery.github.io/color-grading-lib/)
- **本地离线浏览**：直接双击打开 `index.html`
- **刷新索引**：增删 `cards/<ID>/` 后执行 `python3 rebuild_library.py`

## 目录结构

```text
color-grading-lib/
├── index.html            # 离线/在线通用暗房画廊
├── library.json          # 结构化总索引（供 AI “以图选卡”与检索）
├── library_data.js       # 画廊离线数据包（自动生成）
├── rebuild_library.py    # 扫描 cards/*/recipe.json 并刷新索引
└── cards/
    └── <VIDEO_ID>/
        ├── card.png      # 2x 高清学习卡片
        ├── before.jpg    # 原图对比
        ├── after.jpg     # 成片对比
        └── recipe.json   # 精确参数、色卡与适用场景
```
