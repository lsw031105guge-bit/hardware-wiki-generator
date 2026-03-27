---
name: hardware-wiki-generator
description: 硬件产品双语文档 Wiki 生成工具。基于用户提供的硬件产品商详页、GitHub Demo 仓库、AE 测试图片，自动生成符合 Docusaurus 规范的中英文双语文档，用于 Seeed Studio、Adafruit 等硬件产品平台发布。
author: Brandy
---

**触发场景（满足任一即为触发）：**
- 用户提到"写 Wiki"、"生成 Wiki"、"生成文档"
- 用户提到"硬件产品"、"开发板"、"模块"的英文文档
- 用户提到"Docusaurus"、"Seeed Wiki"、"Adafruit Learning"
- 用户提供产品链接 + GitHub 链接 + 测试图片，要求生成文档
- 用户提到"双语文档"、"中英对照"、"中英文档"
- 用户提到"Getting Started"、"入门指南"、"快速上手"

**禁止自主触发（无用户资料时不执行）：**
- 用户仅说"帮我写个 Wiki"但未提供任何资料
- 用户未提供商详页、GitHub 仓库、测试图片三项必填输入
---

# Hardware Wiki Generator

硬件产品双语文档生成工具，专为嵌入式开发板、硬件模块等产品设计。

## 核心定位

基于用户提供的硬件产品 Demo 卡片大纲、产品 PRD/商业详情页、GitHub Demo 仓库、AE 测试图片记录，自动生成**双语对照、符合 Docusaurus 规范**的入门级 Wiki 文档。

## 输入要求

### 必填输入项（3项，缺一不可）

1. **产品商业详情/PRD文档**：官方产品页面链接或 PRD 文档，用于提取产品名称、核心特性、规格参数、硬件概述。**所有 Specification、Feature、Hardware Overview 内容必须从此处核对提取，禁止任何自主编纂、修改、杜撰**
2. **Demo GitHub 仓库链接**：产品示例代码、驱动库、开源 Demo 的官方仓库地址，用于提取代码示例、库安装方法、函数说明
3. **AE 测试图片记录**：飞书文档链接或本地 .docx 格式测试文档，内含产品测试流程、操作步骤截图

### 可选输入项

- 产品官方图片 FTP 链接（主图、引脚图、组件特写图）
- 产品详细规格书 PDF
- 产品官方购买链接

### 资料不全时

**终止执行**，明确告知用户缺失的必填资料项。

---

## 输出文件清单

输出到 `/Users/li/.openclaw/workspace/wiki-output/` 目录：

1. **`[产品名]-getting-started-final.mdx`** — 中文版 Wiki 文档
2. **`[产品名]-getting-started-en.mdx`** — 英文版 Wiki 文档
3. **`[产品名]-wiki-exec-log.txt`** — 执行日志文件

---

## 文档结构框架（中英文完全一致）

### 1. Frontmatter 元数据

**中文版：**
```yaml
---
description: [英文产品简短描述，照搬商详]
title: [产品名称] Getting Started
image: [产品主图预备链接]
slug: /wiki-url
last_update:
 date: MM/DD/YYYY
 author: 2 Yuan
---
```

**注意：Frontmatter 中不允许有小标题（如 `## Frontmatter`），直接以 `---` 包裹字段列表。**

### 2. 产品主图 + 购买链接

产品主图居中展示，宽度 800px。购买链接模块使用固定按钮样式：

```html
<div align="center" style={{padding: '20px 0'}}>
  <a href="购买链接" target="_blank"><img src="产品主图URL" width="800" /></a>
  <br/>
  <a href="购买链接" target="_blank"><button>Get One Now 🖱️</button></a>
</div>
```

### 3. Introduction（产品介绍）

产品定位、核心优势、应用场景，内容 **100% 照搬商详**。

### 4. Features（核心特性）

无序列表，3-6 条核心功能，**100% 提取自商详**，不增删。

### 5. Hardware Overview（硬件概述）

硬件参数表格、引脚图、组件说明，所有参数**核对商详**，禁止杜撰。

### 6. Getting Started - AE 测试流程

按以下顺序分步说明，每步配一张图：
- 6.1 软件准备
- 6.2 硬件准备
- 6.3 使用指南
- 6.4 故障恢复/网络复位

### 7. Arduino Library Overview（库概述）

库介绍、GitHub 下载链接、函数列表、安装方法、升级说明。

### 8. Example Code（示例代码）

分 Demo 展示，含功能说明、完整代码块，**提取自 GitHub**，不做修改。

### 9. Resources（资源链接）

PDF 规格书、GitHub 仓库等，标注预备链接。

### 10. Tech Support & Product Discussion（技术支持）

固定模板格式。

---

## 图片规范

### 配图规则

- **一段操作步骤配一张图**，杜绝多图堆砌
- 图片数量与步骤一一对应

### 命名与嵌入

- 按顺序命名为 `1.png`、`2.png`、`3.png`……
- 固定居中样式，宽度 800px，高度自适应
- 末尾必须加预备链接备注

```html
<div style={{textAlign:'center'}}><img src="图片URL" style={{width:800, height:'auto'}}/></div>
<!-- 备注：预备链接，本网页不可用，请替换为实际图片链接 -->
```

---

## 特殊模块格式

### 提示/警告模块

```markdown
:::note xxx
Some **content**.
:::

:::tip xxx
Some **content**.
:::

:::caution xxx
Some **content**.
:::

:::danger
Some **content**.
:::
```

### 购买链接模块

```html
<div align="center" style={{padding: '20px 0'}}>
  <a href="购买链接" target="_blank"><button>Get One Now 🖱️</button></a>
</div>
```

### GitHub 链接模块

```html
<div align="center" style={{padding: '20px 0'}}>
  <a href="GitHub链接" target="_blank"><button>Download the Library</button></a>
</div>
```

---

## 执行步骤

### 步骤 1：资料收集与核验

1. 读取用户提供的 3 项必填资料，核验资料有效性
2. 从产品商详提取核心信息，记录所有信息来源链接
3. 解析 GitHub 仓库，提取代码示例、操作流程
4. 提取 AE 测试图片，按步骤排序

### 步骤 2：图片预处理

- 将 AE 测试图片按操作步骤顺序重命名为 `1`、`2`、`3`……序列
- 统一标记为预备链接，不做任何修改
- 记录图片提取路径与数量

### 步骤 3：生成中文版 Wiki 文档

按照固定结构框架搭建文档，填充商详内容、GitHub 代码、AE 测试步骤，嵌入图片，添加注意和提示。

### 步骤 4：生成英文版 Wiki 文档

基于中文版**逐段精准翻译**，保持结构、代码、图片、链接完全一致，仅优化英文句式。

### 步骤 5：生成执行日志

日志文件包含：
- 调用的脚本/格式模板名称
- 所有信息来源
- 图片提取数量、命名顺序
- 文档生成时间、修改记录

### 步骤 6：文件输出

将 3 份文件保存至 `/Users/li/.openclaw/workspace/wiki-output/`，告知用户文件位置。

---

## 参考格式文件

运行本 Skill 时，必须读取参考格式文件以确保格式正确：

**`references/V2.md`** — 包含所有 Docusaurus 组件的完整格式示例，包括：
- Frontmatter 元数据格式
- HTML 表格（含购买链接、物料清单）
- 警告与提示模块（:::note、:::tip、:::caution、:::danger）
- 分栏窗口（Tabs）
- 图片嵌入样式
- 代码块格式
- 可缩略文本
- 文字颜色高亮
- 锚点链接
- 无框线/无底色表格
- 视频嵌入
- 原理图预览

**格式核对清单（生成文档后必查）：**
1. ⚠️ **表格必须使用 HTML 格式，禁止 Markdown 表格语法**（见 `references/COMMON_ERRORS.md` 错误1）
2. ⚠️ **输出文件扩展名必须是 `.md`，不是 `.mdx`**（见 `references/COMMON_ERRORS.md` 错误2）
3. Frontmatter 中不允许有小标题（如 `## Frontmatter`）
4. 图片必须使用 `<div style={{textAlign:'center'}}><img src="..." style={{width:800, height:'auto'}}/></div>` 格式
5. 购买链接按钮使用 `get_one_now_container` class
6. GitHub 链接使用 `github_container` class
7. 提示/警告模块使用 `:::note`、`:::tip`、`:::caution`、`:::danger`
8. 代码块必须标注语言（```cpp、```python、```sh）
9. 代码块前后必须有空行
10. 中英文文档结构必须完全对应

---

## 核心禁忌

- **禁止杜撰**：所有数字参数、规格参数、产品特性，100% 来自用户提供资料
- 所有图片均为**预备链接占位**，不可填写真实可用链接
- 中英文文档结构必须完全对应
- 代码块内容 **100% 提取自 GitHub**，不做删减、修改、添加注释
- 格式模板统一调用本规范，不自主定义新格式

---

## 异常处理

| 情况 | 处理方式 |
|------|---------|
| 飞书文档无法访问 | 提示用户导出为 .docx 后重新上传 |
| AE 测试图片缺失 | 用产品官方图片补充，标注"待补充 AE 测试图" |
| 产品图片缺失 | 用预备链接占位，标注需设计团队补充 |
| 资料不全 | 终止执行，明确告知缺失的必填资料项 |
