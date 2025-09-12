# HTML Tags Supported in GitHub Flavored Markdown (GFM) Documents on GitHub
<b>What Works (with Examples)</b>

![GitHub last commit](https://img.shields.io/github/last-commit/github/docs)
![GitHub repo size](https://img.shields.io/github/repo-size/github/docs)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

A **definitive reference** for using HTML inside **GitHub Flavored Markdown (GFM) documents on GitHub**.  
Includes **allowed tags**, **examples**, **best practices**, and **reliable references**.  

---

## 📚 Table of Contents

- [🚦 Key Rules](#-key-rules)  
- [📑 Headings](#-headings)  
- [✍ Text Emphasis & Edits](#-text-emphasis--edits)  
- [🔢 Superscript & Subscript](#-superscript--subscript)  
- [⌨ Code & Preformatted](#-code--preformatted)  
- [💬 Quotes](#-quotes)  
- [🔗 Links](#-links)  
- [🖼 Images](#-images)  
- [📋 Lists](#-lists)  
- [📊 Tables](#-tables)  
- [📖 Definition Lists](#-definition-lists)  
- [📏 Horizontal Rules & Breaks](#-horizontal-rule--line-breaks)  
- [📦 Block Containers & Alignment](#-block-containers--alignment)  
- [📂 Collapsible Sections](#-collapsible-sections)  
- [🈶 Ruby Annotations](#-ruby-annotations-east-asian-text)  
- [❌ What’s NOT Allowed](#-whats-not-allowed)  
- [✅ Quick Reference Table](#-quick-reference-table)  
- [⚠️ Gotchas & Best Practices](#-gotchas--best-practices)  
- [🔗 References](#-references)  

---

## 🚦 Key Rules

- ❌ Not allowed: `<script>`, `<style>`, `<iframe>`, `<embed>`, `<object>`  
- ❌ CSS styles, `class`, and `id` stripped  
- ✅ Allowed attributes: `href`, `src`, `title`, `alt`, `width`, `height`, `align`, `target`, `lang`, `itemscope`, `itemtype`, `itemprop`  
- ✅ Safe protocols: `http`, `https`, `mailto`, relative (`./file.md`)  
- ✅ Collapsibles: `<details><summary>`  

---

## 📑 Headings

```html
<h1>Main Title</h1>
<h2>Section</h2>
```

<h3>Main Title</h3>  
<h4>Section</h4>  

---

## ✍ Text Emphasis & Edits

```html
<b>Bold</b> <strong>Strong</strong>
<i>Italic</i> <em>Emphasis</em>
<s>Strike</s> <del>Deleted</del>
<ins>Inserted</ins>
<mark>Highlight</mark>
```

<b>Bold</b>, <strong>Strong</strong>, <i>Italic</i>, <em>Emphasis</em>, <s>Strike</s>, <del>Deleted</del>, <ins>Inserted</ins>, <mark>Highlight</mark>

---

## 📊 Quick Reference Table

| Tag | Allowed? | Attributes | Notes |
|-----|----------|------------|-------|
| `<a>` | ✅ | href, title, target | Safe schemes only |
| `<img>` | ✅ | src, alt, width, height, title | No style/class |
| `<details>/<summary>` | ✅ | open | Great for collapsibles |
| `<sup>/<sub>` | ✅ | – | Good for math/chemistry |
| `<kbd>/<code>/<pre>` | ✅ | – | For code & input |
| `<table>` | ✅ | colspan, rowspan, align | Complex tables supported |
| `<div>` | ✅ | align, itemscope, itemtype | style/class ignored |
| `<ruby>/<rt>/<rp>` | ✅ | – | For East Asian text |
| `<script>/<iframe>/<style>` | ❌ | – | Removed |

---

## ⚠️ Gotchas & Best Practices

- Prefer Markdown where possible  
- Always preview on GitHub.com  
- Blank lines around `<details>` content improve parsing  
- Avoid inline CSS / classes — stripped anyway  

---

## 🔗 References

- [GitHub Docs – Writing on GitHub](https://docs.github.com/github/writing-on-github)  
- [GitHub Docs – Basic writing and formatting syntax](https://docs.github.com/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax)  
- [StackOverflow – Allowed HTML tags in GitHub Markdown](https://stackoverflow.com/questions/14951321/how-to-display-html-content-in-github-readme-md)  
- [GitHub Advanced Markdown Examples](https://github.com/DavidWells/advanced-markdown)  

---

**Last Verified:** September 11, 2025  
**Confidence:** High  
