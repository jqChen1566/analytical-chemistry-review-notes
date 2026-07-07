# 📚 Analytical Chemistry Review Notes &nbsp;·&nbsp; 分析化学复习笔记

<div align="center">

**Concise, exam-focused review notes for university-level Analytical Chemistry**
<br>
*由学生个人整理的大学分析化学精华复习笔记*

[![License](https://img.shields.io/badge/license-CC%20BY--SA%204.0-blue.svg)](LICENSE)
[![Chapters](https://img.shields.io/badge/chapters-9%2F11-brightgreen.svg)](#-table-of-contents)
[![Status](https://img.shields.io/badge/status-complete-success.svg)](#-完成清单)

*精准聚焦考点 · 拒绝无效复习 · 即开即用*

</div>

---

## 📖 关于本项目 · About

这是一份由**学生个人整理**的大学分析化学课程复习笔记。

> 🛠️ **制作工具 · Built With**：使用 **Claude Code**（Anthropic）进行知识点整理与笔记撰写，**GLM-OCR**（智谱）进行教材文本识别提取。因时间有限，笔记可能存在疏漏，欢迎指正。
>
> *Structured with **Claude Code** by Anthropic; textbook text extracted via **GLM-OCR** by Zhipu AI. Produced under time constraints — corrections and improvements are welcome.*

- 🎯 **精准聚焦**：只收录考试范围内的知识点，明确标注不考内容
- 🧹 **去芜存菁**：删减教材中的推导过程和历史背景，保留核心结论和考点
- 📊 **表格化对比**：用表格替代长段落，方便横向对比记忆
- ⭐ **重点突出**：关键公式和判据用 ⭐ 标注，一目了然

> 适合考前快速回顾、框架梳理和查漏补缺。

---

## 🗺️ 考试范围总览

| 章节 | 状态 | 考点覆盖 | 备注 |
|:---|:---:|:---|:---|
| 第1章 概论 | ✅ | 定义与任务、分析方法分类、滴定分析概述、基准物质 | — |
| 第2章 试样的采集与处理 | ✅ | 采样、制样、分解方法（定性了解） | 简要概述 |
| 第3章 误差与数据处理 | ✅ | 误差与偏差、精密度与准确度、系统/随机误差、有效数字、正态分布与t分布、显著性检验、可疑值取舍 | 不考：公差与误差传递、回归分析 |
| 第4章 质量保证与质量控制 | ❌ | — | 整章不考 |
| 第5章 酸碱滴定法 | ✅ | 酸碱质子理论、三大守恒、pH计算（强酸强碱/弱酸碱/多元酸/两性物质）、缓冲溶液、酸碱指示剂、滴定曲线 | 不考：分布系数δ、终点误差 |
| 第6章 配位滴定法 | ✅ | EDTA与螯合物、稳定常数、副反应系数与条件稳定常数、滴定原理、金属指示剂、酸度控制、提高选择性、滴定方式 | 不考：误差分析 |
| 第7章 氧化还原滴定法 | ✅ | 条件电势、反应平衡常数、指示剂、预处理、高锰酸钾法、重铬酸钾法、碘量法、硫酸铈法、溴酸钾法 | — |
| 第8章 沉淀滴定法 | ✅ | 莫尔法、佛尔哈德法、法扬司法 | 了解为主 |
| 第9章 重量分析法 | ✅ | 沉淀形式与称量形式、溶解度影响因素、沉淀类型、共沉淀与后沉淀、沉淀条件、有机沉淀剂 | 了解为主 |
| 第10章 吸光光度法 | ✅ | 朗伯-比尔定律、分光光度计、显色反应、测量误差、示差法、双波长法、导数光谱法 | — |
| 第11章 分离和富集方法 | ❌ | — | 整章不考 |

---

## 📁 目录

```
分析化学复习笔记/
├── README.md                          # 本文件
├── LICENSE                            # CC BY-SA 4.0 许可证
└── 复习笔记/
    ├── 第1章_概论.md                  # 分析化学定义、分类、滴定分析概述、基准物质
    ├── 第2章_试样采集与处理.md         # 采样、制样、分解方法（定性概述）
    ├── 第3章_误差与数据处理.md         # 误差理论、正态分布、显著性检验、可疑值
    ├── 第5章_酸碱滴定法.md             # 酸碱平衡、pH计算、缓冲溶液、滴定曲线
    ├── 第6章_配位滴定法.md             # EDTA、条件稳定常数、酸效应、掩蔽法
    ├── 第7章_氧化还原滴定法.md         # 条件电势、高锰酸钾法、碘量法、重铬酸钾法
    ├── 第8章_沉淀滴定法.md             # 莫尔法、佛尔哈德法、法扬司法
    ├── 第9章_重量分析法.md             # 沉淀条件、共沉淀、有机沉淀剂
    └── 第10章_吸光光度法.md            # 朗伯-比尔定律、显色反应、分析方法
```

---

## 🚀 使用方式

### 在线阅读
直接在 GitHub 上点击任意 `.md` 文件即可渲染阅读，公式使用 LaTeX 语法，推荐安装浏览器插件（如 MathJax 3 for GitHub）以获得最佳公式显示效果。

### 本地使用

```bash
# 克隆仓库
git clone https://github.com/your-username/analytical-chemistry-review-notes.git
cd analytical-chemistry-review-notes

# 使用任意 Markdown 编辑器打开
# 推荐：VS Code (+ Markdown Preview Enhanced)、Typora、Obsidian
```

### Obsidian 用户
直接将 `复习笔记/` 文件夹作为 Obsidian Vault 打开，支持双向链接和关系图谱。

---

## 🎯 每章结构说明

每章笔记均遵循一致的写作结构：

```
┌─ 标题（章名）
├─ 知识点1  ──  核心概念、公式
├─ 知识点2  ──  表格化对比
├─ 知识点3  ──  ⭐ 重点标注
├─ ...
└─ 📝 本章要点回顾（一句话总结）
```

符号约定：
- ⭐ = 核心考点，必须掌握
- 📌 = 关键结论
- 📝 = 章末回顾
- ⚠️ = 易错点/注意事项
- 🎯 = 核心思想/方法

---

## 🤝 贡献指南

欢迎通过以下方式贡献：

### 提交勘误
如果发现笔记中的错误或疏漏，请提交 Issue 并附上教材原文或参考资料。

### 补充内容
如果你有自己的笔记补充（如典型例题、思维导图、Anki 卡片），欢迎 PR：
1. Fork 本仓库
2. 创建分支：`git checkout -b feature/your-addition`
3. 提交修改：`git commit -m '添加：XXX知识点补充'`
4. 推送分支：`git push origin feature/your-addition`
5. 提交 Pull Request

### 贡献者

<a href="https://github.com/your-username/analytical-chemistry-notes/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=your-username/analytical-chemistry-notes" />
</a>

---

## 📄 许可证

本作品采用 [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/deed.zh) 许可证。

这意味着你可以：
- ✅ **自由分享** — 在任何媒介以任何形式复制、发行本作品
- ✅ **自由修改** — 修改、转换或以本作品为基础进行创作
- ✅ **任何用途** — 甚至包括商业目的

但必须遵守：
- 📍 **署名** — 必须给出适当的署名
- 🔗 **相同方式共享** — 修改后的作品必须以相同的许可证发布

---

## ⚠️ 免责声明

- 本笔记由学生个人整理，考试范围可能因学校、教师、年份不同而有差异
- 使用前请确认与你所学课程大纲一致
- 笔记可能存在疏漏或错误，欢迎指正

---

## 🙏 致谢

所有帮助审阅和提出建议的同学们。

---

<div align="center">

**⭐ 如果这份笔记对你有帮助，请给个 Star！**

*最后更新：2026年7月*

</div>
