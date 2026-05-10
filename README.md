# Paper Library v2

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![Papers: 52](https://img.shields.io/badge/Papers-52-green.svg)]()
[![arXiv: 33](https://img.shields.io/badge/arXiv-33-b31b1b.svg)](https://arxiv.org/)

> 一个面向学术文献管理的增强型网页应用，支持多维度筛选、摘要/Introduction 双视图浏览、图片嵌入与引用链接跳转。

![Paper Library 界面](docs/screenshot.png)

---

## ✨ 核心功能

### 文献管理
- **多维度筛选** — 按主题标签、发表类型、CCF 等级、刊会、机构等维度快速定位文献
- **1-5 星评分** — 对论文进行重要性标记
- **收藏功能** — 一键收藏重要文献
- **CCF 分类** — 支持 CCF-A/B/C 等级标注（当前 32 篇已分类）
- **笔记页面** — 为每篇论文添加个人笔记

### 增强浏览
- **摘要列表视图** — 快速浏览论文摘要和关键词，49/52 篇已获取摘要
- **Introduction 视图** — 直接展示论文 Introduction 部分，44/52 篇已提取
- **图片嵌入** — Introduction 中的 Figure 自动提取并嵌入显示（234 张图片）
- **引用链接化** — 点击 `[N]` 或 `(Author, Year)` 引用直接跳转 Google Scholar / arXiv

### 快速访问
- **arXiv 超链接** — 一键跳转论文 arXiv 页面（33 篇支持）
- **代码链接** — 直达论文开源代码仓库（33 篇已配置）
- **PDF 预览** — 右侧分栏直接预览 PDF 全文
- **批量操作** — 支持批量修改分类、标签等

---

## 📊 文献来源分布

| 来源 | 数量 | 占比 |
|------|------|------|
| [arXiv](https://arxiv.org/) | 33 | 63.5% |
| [ACL Anthology](https://aclanthology.org/) | 7 | 13.5% |
| [OpenReview](https://openreview.net/) | 4 | 7.7% |
| Journal / DOI | 2 | 3.8% |
| [Frontiers](https://www.frontiersin.org/) | 1 | 1.9% |
| 其他 | 5 | 9.6% |

**总计：52 篇论文**，覆盖多粒度 GraphRAG、医疗 KG + LLM Agent、Patient-Centre Clinical KG 等研究方向。

---

## 🚀 本地部署

### 环境要求
- Python 3.8+
- Modern browser (Chrome / Firefox / Safari / Edge)

### 快速启动

```bash
# 1. 克隆仓库
git clone https://github.com/noxinsun-source/paper-library-v2.git
cd paper-library-v2

# 2. 启动本地服务器
python3 server.py

# 3. 浏览器访问
open http://localhost:8766
```

### 数据准备

项目依赖以下数据文件：

```
paper-library-v2/
├── papers.json          # 论文元数据（标题、作者、摘要、链接等）
├── references/          # PDF 文件目录（需自行放置）
│   ├── {paper_id}.pdf
│   └── figures/         # 提取的论文图片（已包含）
│       ├── {paper_id}_fig1.png
│       └── ...
└── index.html           # 主页面
```

> **注意**：由于体积限制，GitHub 仓库未包含 PDF 文件。如需 PDF 预览功能，请将 PDF 文件放入 `references/` 目录，命名与 `papers.json` 中的 `id` 字段对应。

---

## 📖 使用指南

### 视图切换
- **卡片视图** — 默认网格布局，适合快速浏览
- **摘要列表** — 双栏布局，左侧标题元数据 + 右侧摘要关键词
- **Introduction** — 展示论文 Introduction 全文，支持图片嵌入和引用跳转

### 筛选文献
- 点击顶部筛选栏按 **主题** / **发表类型** / **CCF 等级** / **刊会** / **机构** 过滤
- 支持多条件组合筛选

### 交互操作
- 点击论文标题 → 右侧分栏预览 PDF
- 点击 **arXiv** 按钮 → 跳转 arXiv 页面
- 点击 **Code** 按钮 → 跳转代码仓库
- 点击引用标记 `[N]` → 新标签页打开 Google Scholar 搜索
- 悬停图片 → 查看完整图注

---

## 🏗️ 技术栈

- **前端**：纯 HTML5 / CSS3 / Vanilla JavaScript（零框架依赖）
- **后端**：Python HTTP 服务器（本地开发用）
- **数据**：JSON 静态文件
- **图片提取**：`pdftoppm` (Poppler) + 自定义脚本
- **摘要获取**：arXiv HTML / ACL Anthology / OpenReview / Frontiers 多源爬虫

---

## 🙏 致谢与引用

本项目基于 **[doubleLLL3/paper-library-kit](https://github.com/doubleLLL3/paper-library-kit)** 初始化并进行了大量功能增强。

### 主要修改内容

| 功能 | 说明 |
|------|------|
| ⭐ 1-5 星评分 | 对论文进行重要性标记 |
| 🔖 收藏功能 | 一键收藏重要文献 |
| 🏷️ CCF 分类 | 支持 CCF-A/B/C 等级筛选与展示 |
| 📝 笔记页面 | 为每篇论文添加个人笔记 |
| 🔗 arXiv/代码跳转 | 一键直达论文页面和开源代码 |
| 📄 摘要列表视图 | 双栏布局快速浏览摘要和关键词 |
| 📖 Introduction 视图 | 直接展示论文 Introduction 部分 |
| 🖼️ 图片嵌入 | 自动提取并嵌入论文中的 Figure |
| 🔗 引用链接化 | 点击引用跳转 Google Scholar / arXiv |

### 引用

如果你在研究中使用了本项目，请引用：

```bibtex
@misc{paper-library-v2,
  title={Paper Library v2: Enhanced Academic Paper Management},
  author={noxinsun-source},
  year={2026},
  howpublished={\url{https://github.com/noxinsun-source/paper-library-v2}},
  note={Based on paper-library-kit by doubleLLL3}
}
```

---

## 📄 License

[MIT License](LICENSE)

---

## 🤝 贡献

欢迎提交 Issue 和 PR！

- 报告 bug 或请求功能：[New Issue](https://github.com/noxinsun-source/paper-library-v2/issues)
- 提交代码改进：[Pull Request](https://github.com/noxinsun-source/paper-library-v2/pulls)
