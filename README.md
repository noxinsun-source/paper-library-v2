# Paper Library v2

一个支持图片嵌入和引用链接的论文管理网页应用。

## 界面展示

![Paper Library 界面](docs/screenshot.png)

## 功能特性

- **多视图浏览**：按主题、发表类型、CCF等级、刊会、机构等维度筛选
- **摘要列表视图**：快速浏览论文摘要和关键词
- **Introduction 视图**：查看论文 Introduction 部分，支持图片嵌入
- **引用链接**：点击引用直接跳转到 Google Scholar 或 arXiv
- **PDF 预览**：右侧分栏预览 PDF
- **批量操作**：支持批量修改分类

## 技术栈

- 纯前端 HTML/CSS/JavaScript
- Python HTTP 服务器（本地开发）
- 数据存储：JSON 文件

## 本地运行

```bash
python3 server.py
```

访问 http://localhost:8766

## 数据文件

- `papers.json` - 论文数据
- `references/` - PDF 文件目录
- `references/figures/` - 提取的论文图片
