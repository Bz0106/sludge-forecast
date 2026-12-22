# 沉淀池泥位短期预测系统 · 项目主页

参考 [Nerfies 项目主页](https://github.com/nerfies/nerfies.github.io) 的学术主页风格，为毕业设计《沉淀池泥位短期预测系统设计与实现》制作的静态项目主页。

**在线访问：** https://bz0106.github.io/sludge-forecast/

纯静态 HTML + CSS + SVG，不依赖任何外部 CDN，已通过 GitHub Pages 发布。

## 文件说明

```
sludge-forecast/
├── index.html        # 主页（所有内容都在这里改）
├── style.css         # 样式
├── teaser.svg        # 首页示意图（非实验结果）
├── favicon.svg       # 浏览器标签图标
├── taskbook.docx     # 任务书（Word）
└── README.md
```

## 更新内容

直接在 GitHub 网页里打开对应文件，点右上角铅笔图标编辑，改完点 **Commit changes** 即可；GitHub Pages 会自动重新构建，约 1 分钟后生效。

所有文字都在 `index.html` 里，搜索对应中文即可改：

| 想改的地方 | 在 index.html 里搜 |
|---|---|
| 标题 | `publication-title` |
| 作者 / 个人信息 | `class="authors"`、`affiliation` |
| 顶部按钮链接 | `publication-links` 下的 `href` |
| 摘要 | `id="abstract"` |
| 研究内容 / 模型对比表 | `id="method"` |
| 数据集信息 | `id="data"` |
| 项目进展 | `id="progress"` |
| 参考文献 | `id="references"` |
| BibTeX | `id="bibtex"` |

### 关于链接

页面里目前设置的链接：

- 个人主页 / GitHub：`https://github.com/Bz0106`
- 数据集来源论文：`https://doi.org/10.3390/w17060793`
- 任务书：`./taskbook.docx`
- 页面内锚点：摘要、方法、数据、进展、参考文献

如果有了自己的 GitHub Pages 个人主页（例如 `https://bz0106.github.io`），把页面里指向 `https://github.com/Bz0106` 的两处「个人主页」链接换掉即可。

### 后续补实验结果

当前页面只展示研究计划与数据概况，**没有任何实验结果**（示意图已明确标注“非实验结果”）。等实验跑完后：

1. 把结果图（PNG/SVG）上传到仓库根目录，例如 `result_mae.png`；
2. 在 `index.html` 里 `id="progress"` 所在 section 之后插入一段：

```html
<section class="section" id="results">
  <div class="container">
    <h2 class="title">实验结果</h2>
    <img class="teaser-img" src="./result_mae.png" alt="模型对比结果">
    <p class="caption">图：Persistence / DLinear / PatchTST 在测试集上的 MAE 对比。</p>
  </div>
</section>
```

3. 把顶部导航加一行 `<a class="nav-link" href="#results">结果</a>`。

### 本地预览

把仓库文件下载到同一个文件夹，双击 `index.html` 即可在浏览器打开预览，无需服务器。

## 版权说明

页面布局与风格参考并改写自 Nerfies 项目主页模板（CC BY-SA 4.0），页脚已保留对原模板的链接说明。
