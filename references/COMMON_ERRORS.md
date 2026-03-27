---
name: hardware-wiki-common-errors
description: Hardware Wiki Generator 常见错误记录。记录格式问题、规范偏差等常见错误，避免重复犯错。
---

# Hardware Wiki Generator - 常见错误记录

> 本文件记录 Wiki 生成过程中的常见错误和格式问题，每次生成文档前必须核对。
> 更新时间：2026-03-24

---

## ❌ 错误 1：表格使用 Markdown 格式

**问题描述：**
V2.md 示例中使用 Markdown 表格语法，但这不符合 Seeed Studio Wiki 规范。

**正确做法：**
所有表格必须使用 **HTML 格式**，禁止使用 Markdown 表格语法。

**❌ 错误示例（Markdown）：**
```markdown
| Item | Value | Remarks |
| :---: | :---: | :---: |
| CPU | xxx | xxx |
```

**✅ 正确示例（HTML）：**
```html
<table>
  <tr>
    <th style={{textAlign:'center'}}>Item</th>
    <th style={{textAlign:'center'}}>Value</th>
    <th style={{textAlign:'center'}}>Remarks</th>
  </tr>
  <tr>
    <td style={{textAlign:'center'}}>CPU</td>
    <td style={{textAlign:'center'}}>xxx</td>
    <td style={{textAlign:'center'}}>xxx</td>
  </tr>
</table>
```

**参考模板：**
详见 `references/V2.md` 中的「HTML表格」章节。

---

## ❌ 错误 2：输出文件扩展名错误

**问题描述：**
Wiki 文档输出时使用了 `.mdx` 扩展名，但正确应为 `.md`。

**正确做法：**
输出文件必须使用 `.md` 扩展名。

**❌ 错误示例：**
```
XIAO_nRF54L15_Zigbee-getting-started-final.mdx
XIAO_nRF54L15_Zigbee-getting-started-en.mdx
```

**✅ 正确示例：**
```
XIAO_nRF54L15_Zigbee-getting-started-final.md
XIAO_nRF54L15_Zigbee-getting-started-en.md
```

---

## ✅ 正确做法（需保持）

以下做法已验证正确，每次生成时必须保持：

### 1. 代码块前后需要空行

代码块（```cpp、```sh 等）与其前后的正文之间**必须有空行**，确保文档可读性。

**✅ 正确示例：**
```markdown
### Function

- `函数名称` —— 功能说明

```cpp
// 代码内容
```

> 代码说明文字。
```

### 2. 图片使用 HTML 格式

```html
<div style={{textAlign:'center'}}><img src="图片URL" style={{width:800, height:'auto'}}/></div>
<!-- 备注：预备链接，本网页不可用，请替换为实际图片链接 -->
```

### 3. 购买链接按钮使用 class

```html
<div class="get_one_now_container" style={{textAlign: 'center'}}>
    <a class="get_one_now_item" href="购买链接" target="_blank">
        <strong><span><font color={'FFFFFF'} size={"4"}> Get One Now 🖱️</font></span></strong>
    </a>
</div>
```

### 4. GitHub 链接按钮使用 class

```html
<div class="github_container" style={{textAlign: 'center'}}>
    <a class="github_item" href="GitHub链接" target="_blank">
    <strong><span><font color={'FFFFFF'} size={"4"}> Download the Library</font></span></strong>
    </a>
</div>
```

### 5. 提示/警告模块使用 ::: 语法

```markdown
:::note
内容
:::

:::tip
内容
:::

:::caution
内容
:::

:::danger
内容
:::
```

### 6. Frontmatter 不允许小标题

```yaml
---
description: xxx
title: xxx
---
<!-- 不要在 --- 和 --- 之间添加任何小标题，如 ## Frontmatter -->
```

---

## 更新日志

| 日期 | 更新内容 | 负责人 |
|------|---------|--------|
| 2026-03-24 | 初始版本：记录表格HTML格式、输出.md扩展名等错误 | 2 Yuan |
