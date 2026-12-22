# 沉淀池泥位短期预测系统 · 项目主页

参考 [Nerfies 项目主页](https://github.com/nerfies/nerfies.github.io) 的学术主页风格，为毕业设计《沉淀池泥位短期预测系统设计与实现》制作的静态项目主页。

纯静态 HTML + CSS + SVG，不依赖任何外部 CDN，直接放到 GitHub Pages 就能访问。

## 文件说明

```
project-homepage/
├── index.html              # 主页（所有内容都在这里改）
├── assets/
│   ├── style.css           # 样式
│   ├── teaser.svg          # 首页示意图（非实验结果）
│   ├── favicon.svg         # 浏览器标签图标
│   └── taskbook.docx       # 任务书（Word）
└── README.md
```

## 发布到 GitHub Pages（约 3 分钟）

### 第一步：新建仓库

登录 GitHub，点右上角 **+ → New repository**：

- Repository name：例如 `sludge-forecast`（英文小写、短一点即可）
- 选 **Public**
- 不要勾选 “Add a README file”
- 点 **Create repository**

### 第二步：上传文件

在新仓库页面点 **uploading an existing file**，把本文件夹里的这些内容拖进去：

- `index.html`
- `style.css`、`teaser.svg`、`favicon.svg`、`taskbook.docx`
- `README.md`

然后点页面底部的 **Commit changes**。

> 注意：`index.html` 必须放在仓库根目录，不能套在 `project-homepage/` 子文件夹里。

### 第三步：打开 Pages

仓库 **Settings → Pages**：

- **Source**：`Deploy from a branch`
- **Branch**：`main` / `(root)`
- 点 **Save**

等待 1–2 分钟，页面上方会出现网址：

```
https://<你的GitHub用户名>.github.io/sludge-forecast/
```

按你提供的信息，你的个人主页是 `https://Bz0106.github.io`，那么这个项目页会是：

```
https://Bz0106.github.io/sludge-forecast/
```

以后可以把上面这个链接当作毕设项目链接填进简历、开题报告或个人主页。

### 另一种用法：当作个人主页

如果 `Bz0106.github.io` 这个仓库还是空的，也可以直接把 `index.html` 和 `assets/` 放到名为 `Bz0106.github.io` 的仓库根目录，访问 `https://Bz0106.github.io` 即可。

## 如何修改内容

所有文字都在 `index.html` 里，用任何文本编辑器打开，搜索对应中文即可改：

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

- 个人主页：`https://Bz0106.github.io`
- GitHub：`https://github.com/Bz0106`
- 数据集来源论文：`https://doi.org/10.3390/w17060793`
- 任务书：`./assets/taskbook.docx`（页面同目录下的文件）

如果 GitHub 用户名不是 `Bz0106`，请全局替换 `Bz0106` 为你的用户名。

### 后续补实验结果

当前页面只展示研究计划与数据概况，**没有任何实验结果**，这是有意为之（避免虚构数据）。等实验跑完后：

1. 把结果图（PNG/SVG）放进 `assets/`，例如 `assets/result_mae.png`；
2. 在 `index.html` 里 `id="method"` 或 `id="progress"` 之后插入一段：

```html
<section class="section" id="results">
  <div class="container">
    <h2 class="title">实验结果</h2>
    <img class="teaser-img" src="./assets/result_mae.png" alt="模型对比结果">
    <p class="caption">图：Persistence / DLinear / PatchTST 在测试集上的 MAE 对比。</p>
  </div>
</section>
```

3. 把顶部导航加一行 `<a class="nav-link" href="#results">结果</a>`。

### 验证方式

本地直接双击 `index.html` 即可在浏览器打开预览，无需服务器。

发布后在手机上打开检查一下排版；如有缓存，按 `Ctrl+F5` 强制刷新。

## 版权说明

页面布局与风格参考并改写自 Nerfies 项目主页模板（CC BY-SA 4.0），页脚已保留对原模板的链接说明。
