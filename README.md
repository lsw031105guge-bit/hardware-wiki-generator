# Hardware Wiki Generator

[![OpenClaw Skill](https://img.shields.io/badge/OpenClaw-Skill-blue)](https://github.com/openclaw)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

An **OpenClaw skill** for generating bilingual (Chinese/English) hardware product wiki documentation. Built for embedded development boards, hardware modules, and IoT products — generates Docusaurus-ready documentation from product specs, GitHub demos, and test images.

## 🎯 Overview

This tool automates wiki documentation creation for hardware products by combining:

- **Product Commercial Details / PRD** — Extract core specs, features, hardware overview
- **Demo GitHub Repository** — Pull code examples, library installation, function references
- **AE Test Images** — Step-by-step testing workflow screenshots

Output: **Bilingual `.md` wiki files** ready for Docusaurus / Seeed Studio / Adafruit platforms.

## 📋 Input Requirements

### Required (3 items)

| # | Input | Description |
|---|-------|-------------|
| 1 | Product Commercial Page / PRD | Official product page link or PRD doc for specs & features |
| 2 | Demo GitHub Repository | Official repo with sample code, driver libraries, demo code |
| 3 | AE Test Images | Feishu doc link or `.docx` with testing workflow screenshots |

### Optional

- Product official images (main image, pinout diagram, component close-ups)
- Product datasheet PDF
- Official purchase link

> ⚠️ **Execution will halt** if any required input is missing. The tool will list exactly what's missing.

## 📁 Output Structure

Output to `wiki-output/` directory:

```
wiki-output/
├── [Product-Name]-getting-started.md      # Chinese wiki
├── [Product-Name]-getting-started-en.md   # English wiki
└── [Product-Name]-wiki-exec-log.txt       # Execution log
```

## 📄 Document Structure

Both Chinese and English versions share identical structure:

1. **Frontmatter** — description, title, image, slug, last_update
2. **Product Hero Image + Purchase Link**
3. **Introduction** — Product positioning, core advantages, use cases
4. **Features** — Core features list (3-6 items, 100% from commercial source)
5. **Hardware Overview** — Specs table, pinout diagram, component descriptions
6. **Getting Started** — AE test workflow (step-by-step with images)
7. **Arduino Library Overview** — Library intro, GitHub link, functions, installation
8. **Example Code** — Per-demo with code blocks (100% from GitHub, unmodified)
9. **Resources** — PDF datasheet, GitHub repo links
10. **Tech Support & Product Discussion** — Fixed template format

## 🖼️ Image Format

- **One step = one image** — Never pile multiple images in one section
- Naming: `1.png`, `2.png`, `3.png`... (sequential)
- Style: Center-aligned, 800px width

```html
<div style={{textAlign:'center'}}>
  <img src="imageURL" style={{width:800, height:'auto'}}/>
</div>
```

## ⚙️ Quick Start

### Prerequisites

- OpenClaw agent runtime
- Python 3.7+

### Installation

This is an OpenClaw skill. Install via ClawHub:

```bash
clawhub install hardware-wiki-generator
```

### Usage

1. Prepare your 3 required inputs (product page, GitHub repo, test images)
2. Trigger the skill via OpenClaw:
   - "Write a Wiki" / "Generate Wiki" / "Generate Documentation"
   - Hardware product / development board English documentation
   - Docusaurus / Seeed Wiki / Adafruit Learning
   - Any mention of bilingual docs or Getting Started guides

3. The skill will:
   - Collect and validate inputs
   - Extract and reorganize content
   - Generate bilingual documentation
   - Output to `wiki-output/`

## 🔧 Configuration

Edit `memory/config.json` (created on first run):

```json
{
  "memory": {
    "short_term": {
      "enabled": true,
      "window_size": 10
    },
    "medium_term": {
      "enabled": true,
      "summary_threshold": 4000
    },
    "long_term": {
      "enabled": true,
      "backend": "chromadb"
    }
  }
}
```

## ⚠️ Core Rules

- **No fabrication** — All specs, parameters, features must come 100% from provided materials
- **All images are placeholder links** — Marked for replacement by design team
- **Code blocks are exact copies from GitHub** — No modifications, no added comments
- **Bilingual structure must match exactly** — Same sections, same order, same components
- **Output files use `.md` extension** — Not `.mdx`

## 📂 Project Structure

```
hardware-wiki-generator/
├── SKILL.md              # Main skill definition
├── README.md             # This file
├── LICENSE               # MIT License
└── references/
    ├── V2.md             # Docusaurus format template (all components)
    └── COMMON_ERRORS.md  # Common mistakes to avoid
```

## 👀 References

- [Seeed Studio Wiki](https://wiki.seeedstudio.com/)
- [Adafruit Learning System](https://learn.adafruit.com/)
- [Docusaurus](https://docusaurus.io/)
- [OpenClaw Documentation](https://docs.openclaw.ai/)

## 📜 License

MIT License — See [LICENSE](LICENSE) for details.

---

**Author:** 2 Yuan (2元)  
**Platform:** [OpenClaw](https://github.com/openclaw/openclaw)  
**Registry:** [ClawHub](https://clawhub.com)