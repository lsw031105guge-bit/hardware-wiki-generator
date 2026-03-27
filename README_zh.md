# Hardware Wiki Generator

[![OpenClaw Skill](https://img.shields.io/badge/OpenClaw-Skill-blue)](https://github.com/openclaw)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

硬件产品双语文档 Wiki 生成工具。基于用户提供的产品商详页、GitHub Demo 仓库、AE 测试图片，自动生成符合 Docusaurus 规范的中英文双语文档，适用于 Seeed Studio、Adafruit 等硬件产品平台。

## 🎯 简介

本工具为硬件产品（嵌入式开发板、硬件模块、IoT 产品）自动生成 Wiki 文档，结合以下三份资料：

- **产品商业详情 / PRD** — 提取产品名称、核心特性、规格参数、硬件概述
- **Demo GitHub 仓库** — 提取代码示例、库安装方法、函数说明
- **AE 测试图片** — 产品测试流程、操作步骤截图

输出：**双语对照的 `.md` 格式 Wiki 文档**，可直接用于 Docusaurus / Seeed Studio / Adafruit 平台。

## 📋 输入要求

### 必填项（3项，缺一不可）

| # | 输入 | 说明 |
|---|-------|------|
| 1 | 产品商业详情 / PRD | 官方产品页面链接或 PRD 文档，用于提取规格参数、核心特性 |
| 2 | Demo GitHub 仓库 | 官方示例代码、驱动库、Demo 仓库地址 |
| 3 | AE 测试图片 | 飞书文档链接或 `.docx` 格式测试文档，含测试流程截图 |

### 可选输入

- 产品官方图片（主图、引脚图、组件特写图）
- 产品详细规格书 PDF
- 产品官方购买链接

> ⚠️ **资料不全时将终止执行**，并明确告知缺失的必填资料项。

## 📁 输出结构

输出到 `wiki-output/` 目录：

```
wiki-output/
├── [产品名]-getting-started.md      # 中文版 Wiki
├── [产品名]-getting-started-en.md  # 英文版 Wiki
└── [产品名]-wiki-exec-log.txt     # 执行日志
```

## 📄 文档结构（中英文完全一致）

1. **Frontmatter** — description, title, image, slug, last_update
2. **产品主图 + 购买链接**
3. **Introduction（产品介绍）** — 产品定位、核心优势、应用场景
4. **Features（核心特性）** — 3-6 条核心功能，100% 提取自商详
5. **Hardware Overview（硬件概述）** — 参数表格、引脚图、组件说明
6. **Getting Started** — AE 测试流程，分步配图说明
7. **Arduino Library Overview（库概述）** — 库介绍、GitHub 链接、函数列表、安装方法
8. **Example Code（示例代码）** — 100% 提取自 GitHub，不做修改
9. **Resources（资源链接）** — PDF 规格书、GitHub 仓库等
10. **Tech Support & Product Discussion（技术支持）**

## 🖼️ 图片规范

- **一步一图** — 一个操作步骤配一张图，不堆砌
- 命名：`1.png`、`2.png`、`3.png`…… 顺序编号
- 居中展示，宽度 800px

```html
<div style={{textAlign:'center'}}>
  <img src="图片链接" style={{width:800, height:'auto'}}/>
</div>
```

## 🚀 快速开始

### 环境要求

- OpenClaw 智能体运行环境
- Python 3.7+

### 安装

本工具为 OpenClaw Skill，通过 ClawHub 安装：

```bash
clawhub install hardware-wiki-generator
```

### 使用方式

准备好 3 项必填资料后，通过 OpenClaw 触发：

- "写 Wiki"、"生成 Wiki"、"生成文档"
- 硬件产品的英文文档
- "Docusaurus"、"Seeed Wiki"、"Adafruit Learning"
- "双语文档"、"中英对照"、"Getting Started"

## ⚙️ 配置

编辑 `memory/config.json`（首次运行后生成）：

```json
{
  "memory": {
    "short_term": { "enabled": true, "window_size": 10 },
    "medium_term": { "enabled": true, "summary_threshold": 4000 },
    "long_term": { "enabled": true, "backend": "chromadb" }
  }
}
```

## ⚠️ 核心禁忌

- **禁止杜撰** — 所有参数、规格、特性必须 100% 来自用户提供资料
- **图片均为占位链接** — 需后续替换为实际可用图片
- **代码块不做任何修改** — 100% 复制自 GitHub，不添加注释
- **中英文结构必须完全对应** — 相同章节、相同顺序
- **输出文件扩展名为 `.md`** — 不是 `.mdx`

## 📂 项目结构

```
hardware-wiki-generator/
├── SKILL.md              # 主技能定义
├── README.md             # 英文说明
├── README_zh.md          # 中文说明
├── LICENSE               # MIT 协议
└── references/
    ├── V2.md             # Docusaurus 格式模板（含所有组件）
    └── COMMON_ERRORS.md  # 常见错误清单
```

## 👀 参考链接

- [Seeed Studio Wiki](https://wiki.seeedstudio.com/)
- [Adafruit Learning System](https://learn.adafruit.com/)
- [Docusaurus](https://docusaurus.io/)
- [OpenClaw 文档](https://docs.openclaw.ai/)

## 📜 许可证

MIT License — 详见 [LICENSE](LICENSE)。

---

**作者：Brandy**  
**平台：[OpenClaw](https://github.com/openclaw/openclaw)**  
**发布：[ClawHub](https://clawhub.com)**