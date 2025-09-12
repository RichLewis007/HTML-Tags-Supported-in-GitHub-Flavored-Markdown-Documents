# GitHub Flavored Markdown (GFM): Allowed HTML Tags & Examples

> Replace `RichLewis007/
HTML-Tags-Supported-in-GitHub-Flavored-Markdown-Documents
Public` below with your repository path for the badges.

![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)
![GitHub repo size](https://img.shields.io/github/repo-size/RichLewis007/
HTML-Tags-Supported-in-GitHub-Flavored-Markdown-Documents
Public)
![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/RichLewis007/
HTML-Tags-Supported-in-GitHub-Flavored-Markdown-Documents
Public)
![CI](https://github.com/RichLewis007/
HTML-Tags-Supported-in-GitHub-Flavored-Markdown-Documents
Public/actions/workflows/lint-and-check.yml/badge.svg)
![Docs](https://github.com/RichLewis007/
HTML-Tags-Supported-in-GitHub-Flavored-Markdown-Documents
Public/actions/workflows/deploy-pages.yml/badge.svg)
![Release Drafter](https://github.com/RichLewis007/
HTML-Tags-Supported-in-GitHub-Flavored-Markdown-Documents
Public/actions/workflows/release-drafter.yml/badge.svg)
![Dependabot](https://img.shields.io/badge/Dependabot-enabled-brightgreen.svg)

A **definitive reference** for using HTML inside **GitHub Flavored Markdown (GFM)**.  
Includes **allowed tags**, **examples**, **best practices**, and **reliable references**.

---

## 🛡 Project Shields

| Badge | Meaning |
|-------|---------|
| ![CI](https://github.com/RichLewis007/
HTML-Tags-Supported-in-GitHub-Flavored-Markdown-Documents
Public/actions/workflows/lint-and-check.yml/badge.svg) | Continuous Integration: Markdown lint + link checks run automatically |
| ![Docs](https://github.com/RichLewis007/
HTML-Tags-Supported-in-GitHub-Flavored-Markdown-Documents
Public/actions/workflows/deploy-pages.yml/badge.svg) | Docs auto-deploy to GitHub Pages via MkDocs |
| ![Release Drafter](https://github.com/RichLewis007/
HTML-Tags-Supported-in-GitHub-Flavored-Markdown-Documents
Public/actions/workflows/release-drafter.yml/badge.svg) | Draft release notes automatically from merged PRs |
| ![Dependabot](https://img.shields.io/badge/Dependabot-enabled-brightgreen.svg) | Automated dependency updates for GitHub Actions |
| ![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg) | Licensed under Creative Commons Attribution 4.0 |
| ![GitHub repo size](https://img.shields.io/github/repo-size/RichLewis007/
HTML-Tags-Supported-in-GitHub-Flavored-Markdown-Documents
Public) | **Total repo size** (includes full Git history) |
| ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/RichLewis007/
HTML-Tags-Supported-in-GitHub-Flavored-Markdown-Documents
Public) | **Current code snapshot** size (no history) |

> **Note:** The “repo size” badge measures the stored Git object database. For the closest “what users download” size, prefer the **code size** badge or provide a release asset size.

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
- [📏 Horizontal Rules & Breaks](#-horizontal-rules--line-breaks)  
- [📦 Block Containers & Alignment](#-block-containers--alignment)  
- [📂 Collapsible Sections](#-collapsible-sections)  
- [🈶 Ruby Annotations](#-ruby-annotations)  
- [❌ What’s NOT Allowed](#-whats-not-allowed)  
- [✅ Quick Reference Table](#-quick-reference-table)  
- [⚠️ Gotchas & Best Practices](#-gotchas--best-practices)  
- [🤝 How to Contribute](#-how-to-contribute)  
- [🔗 References](#-references)  
- [📄 License](#-license)  

---

## 🚦 Key Rules

- ❌ **Not allowed:** `<script>`, `<style>`, `<iframe>`, `<embed>`, `<object>`  
- ❌ **Inline CSS styles, `class`, and `id` are stripped** by sanitization  
- ✅ **Allowed attributes:** `href`, `src`, `title`, `alt`, `width`, `height`, `align`, `target`, `lang`, `itemscope`, `itemtype`, `itemprop`  
- ✅ **Safe URL schemes:** `http`, `https`, `mailto`, and relative (`./file.md`)  
- ✅ **Collapsibles work:** `<details><summary>` supported across README/issues/PRs

> Prefer Markdown for most formatting. Use HTML only when Markdown can’t express your intent (e.g., collapsibles, ruby annotations, complex tables, keyboard keys).

---

## 📑 Headings

```html
<h1>Main Title</h1>
<h2>Section</h2>
```

For example:  
<h3>Main Title</h3>  
<h4>Section</h4>  

*(Prefer `#` Markdown headings for readability; HTML headings are fine when needed inline.)*

---

## ✍ Text Emphasis & Edits

```html
<b>Bold</b> <strong>Strong</strong>
<i>Italic</i> <em>Emphasis</em>
<s>Strike</s> <del>Deleted</del>
<ins>Inserted</ins>
<mark>Highlight</mark>
```

For example:  
<b>Bold</b>, <strong>Strong</strong>, <i>Italic</i>, <em>Emphasis</em>, <s>Strike</s>, <del>Deleted</del>, <ins>Inserted</ins>, <mark>Highlight</mark>

---

## 🔢 Superscript & Subscript

```html
E = mc<sup>2</sup>, H<sub>2</sub>O
```

For example:  
E = mc<sup>2</sup>, H<sub>2</sub>O

---

## ⌨ Code & Preformatted

```html
<code>npm install</code>

<pre>
line 1
line 2
</pre>

<kbd>Ctrl</kbd> + <kbd>C</kbd>
<samp>output sample</samp>
<var>x</var>
<tt>Monospace text</tt>
```

For example:  
<code>npm install</code>  
<pre>line 1
line 2</pre>  
<kbd>Ctrl</kbd> + <kbd>C</kbd>  
<samp>output sample</samp>  
<var>x</var>  
<tt>Monospace text</tt>  

---

## 💬 Quotes

```html
<q cite="https://example.com">Inline quote</q>

<blockquote cite="https://example.com">
  Block quote example with citation.
</blockquote>
```

For example:  
<q cite="https://example.com">Inline quote</q>  
<blockquote cite="https://example.com">Block quote example with citation.</blockquote>  

---

## 🔗 Links

```html
<a href="https://github.com" title="GitHub" target="_blank">GitHub</a>
```

For example:  
<a href="https://github.com" title="GitHub" target="_blank">GitHub</a>  

---

## 🖼 Images

```html
<img src="https://placehold.co/120x80.png" alt="Placeholder" width="120" height="80" title="Example image">
```

For example:  
<img src="https://placehold.co/120x80.png" alt="Placeholder" width="120" height="80" title="Example image">  

---

## 📋 Lists

```html
<ol>
  <li>First</li>
  <li>Second</li>
</ol>

<ul>
  <li>A</li>
  <li>B</li>
</ul>
```

For example:  
<ol><li>First</li><li>Second</li></ol>  
<ul><li>A</li><li>B</li></ul>  

---

## 📊 Tables

```html
<table>
  <thead>
    <tr><th>Col1</th><th>Col2</th><th>Col3</th></tr>
  </thead>
  <tbody>
    <tr><td rowspan="2">Rowspan</td><td>A</td><td>B</td></tr>
    <tr><td colspan="2">Colspan example</td></tr>
  </tbody>
  <tfoot><tr><td colspan="3">Footer</td></tr></tfoot>
</table>
```

For example:  
<table>
  <thead><tr><th>Col1</th><th>Col2</th><th>Col3</th></tr></thead>
  <tbody>
    <tr><td rowspan="2">Rowspan</td><td>A</td><td>B</td></tr>
    <tr><td colspan="2">Colspan example</td></tr>
  </tbody>
  <tfoot><tr><td colspan="3">Footer</td></tr></tfoot>
</table>  

---

## 📖 Definition Lists

```html
<dl>
  <dt>Term</dt>
  <dd>Definition</dd>
</dl>
```

For example:  
<dl><dt>Term</dt><dd>Definition</dd></dl>  

---

## 📏 Horizontal Rules & Line Breaks

```html
<hr>
Line 1<br>Line 2
```

For example:  
<hr>  
Line 1<br>Line 2  

---

## 📦 Block Containers & Alignment

```html
<div align="center">
  <p>Centered paragraph</p>
  <img src="https://placehold.co/80x80.png" alt="icon">
</div>
```

For example:  
<div align="center"><p>Centered paragraph</p><img src="https://placehold.co/80x80.png" alt="icon"></div>  

---

## 📂 Collapsible Sections

```html
<details>
  <summary>Click to expand</summary>

  You can include **Markdown**, lists, code blocks, and images inside.

  ```bash
  echo "Hello"
  ```

  ![image](https://placehold.co/80x80.png)
</details>
```

For example:  
<details><summary>Click to expand</summary>

You can include **Markdown**, lists, code blocks, and images inside.

```bash
echo "Hello"
```

![image](https://placehold.co/80x80.png)
</details>  

**Tips:**  
- Leave a blank line after `<summary>` for Markdown to render inside.  
- Leave a blank line before `</details>` for consistency.  

---

## 🈶 Ruby Annotations

```html
<ruby>漢<rt>hàn</rt></ruby>
<ruby>漢<rp>(</rp><rt>hàn</rt><rp>)</rp></ruby>
```

For example:  
<ruby>漢<rt>hàn</rt></ruby>  
<ruby>漢<rp>(</rp><rt>hàn</rt><rp>)</rp></ruby>  

---

# ❌ What’s NOT Allowed

- `<script>`, `<style>`, `<iframe>`, `<embed>`, `<object>` → stripped  
- Inline CSS styles (`style="..."`) and `class`/`id` → stripped  
- Unsafe link schemes (`javascript:`, `vbscript:`) → stripped  
- `<video>` and `<audio>` not consistently supported  

---

## ✅ Quick Reference Table

| Tag | Allowed? | Attributes | Notes |
|-----|----------|------------|-------|
| `<a>` | ✅ | href, title, target | Safe schemes only |
| `<img>` | ✅ | src, alt, width, height, title | style/class stripped |
| `<details>/<summary>` | ✅ | open | Great for collapsibles |
| `<sup>/<sub>` | ✅ | – | Good for math, chemistry |
| `<kbd>/<code>/<pre>` | ✅ | – | For code & input |
| `<table>` + children | ✅ | colspan, rowspan, align | Complex tables work |
| `<div>` | ✅ | align, itemscope, itemtype | style/class ignored |
| `<ruby>/<rt>/<rp>` | ✅ | – | East Asian annotations |
| `<script>/<iframe>/<style>` | ❌ | – | Removed |

---

## ⚠️ Gotchas & Best Practices

- Prefer Markdown where possible  
- Always preview on GitHub.com  
- Use blank lines around HTML blocks for reliable parsing  
- Blank lines around `<details>` content improve parsing 
- Stick to safe, absolute or relative links  

---

## 🤝 How to Contribute

See **[CONTRIBUTING.md](CONTRIBUTING.md)** for guidelines.  
By contributing, you agree your contributions are licensed under **CC BY 4.0**.

---

## 🔗 References

- **GitHub Docs – Writing on GitHub**: https://docs.github.com/github/writing-on-github  
- **GitHub Docs – Basic writing and formatting syntax**: https://docs.github.com/github/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax  
- **StackOverflow – Allowed HTML tags in GitHub Markdown**: https://stackoverflow.com/questions/14951321/how-to-display-html-content-in-github-readme-md  
- **StackOverflow – Which inline HTML styles are allowed**: https://stackoverflow.com/questions/44831505/which-inline-html-styles-does-github-markdown-accept  
- **Advanced Markdown Examples**: https://github.com/DavidWells/advanced-markdown  
- **CC BY 4.0 License**: https://creativecommons.org/licenses/by/4.0/

---

## 📄 License

**Creative Commons Attribution 4.0 International (CC BY 4.0)**  
You are free to **share** and **adapt**, including commercial use, with **attribution**.  
See: https://creativecommons.org/licenses/by/4.0/

**Last Verified:** 2025‑09‑11 (America/Chicago)  
**Confidence:** High
