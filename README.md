# GitHub Markdown (GFM) - Allowed HTML and Examples
All HTML tags allowed in the GitHub Markdown (GFM) that is used on GitHub.

> **Notes (important):**  
> • **No `<script>`, `<style>`, `iframe`**, or inline CSS styles 
> • **`class`/`id`** are stripped.  
> • Many HTML attributes are allowed (e.g., `href`, `src`, `width`, `height`, `align`, `title`, `target`),
>   but **only safe URL schemes** in links/images (`http`, `https`, `mailto`, and relative e.g. ./ ).  
> • **Collapsible sections** with `<details><summary>` are explicitly supported by GitHub.  

---

## Headings

```html
<h1>Project Title</h1>
<h2>Section</h2>
```

<b>For example:</b>
<h4>Project Title</h4>
<h5>Section</h5>

---

## Text emphasis & edits

```html
<b>Bold</b> <strong>Strong</strong>
<i>Italic</i> <em>Emphasis</em>
<s>Old</s> <strike>Old (legacy)</strike>
<ins cite="https://example.com/changelog">Added</ins>
<del cite="https://example.com/changelog">Removed</del>
```

For example:\
<b>Bold</b> <strong>Strong</strong><br>
<i>Italic</i> <em>Emphasis</em><br>
<s>Old</s> <strike>Old (legacy)</strike><br>
<ins cite="https://example.com/changelog">Added</ins><br>
<del cite="https://example.com/changelog">Removed</del><br>

---

## Superscript / Subscript

```html
E = mc<sup>2</sup> and H<sub>2</sub>O
```

For example:\
E = mc<sup>2</sup> and H<sub>2</sub>O

---

## Code & preformatted

```html
<code>npm i</code>

<pre>
line 1
line 2
</pre>

<tt>Monospace (tt)</tt>
<kbd>Ctrl</kbd> + <kbd>C</kbd>
<samp>sample output</samp>
<var>variableName</var>
```

For example:\
<code>npm i</code>

<pre>
line 1
line 2
</pre>

<tt>Monospace (tt)</tt><br>
<kbd>Ctrl</kbd> + <kbd>C</kbd><br>
<samp>sample output</samp><br>
<var>variableName</var><br>

---

## Quotes

```html
<q cite="https://example.com">Inline quoted text</q>

<blockquote cite="https://example.com">
  Block quoted text
</blockquote>
```

For example:\
<q cite="https://example.com">Inline quoted text</q>

<blockquote cite="https://example.com">
  Block quoted text
</blockquote>

---

## Links (safe schemes only)

```html
<a href="https://github.com" title="GitHub" target="_blank">GitHub</a>
```

For example:\
<a href="https://github.com" title="GitHub" target="_blank">GitHub</a>

---

## Images

```html
<img src="https://placehold.co/100x100.png" alt="Placeholder" width="100" height="100" title="Image 1">
```

For example:\
<img src="https://placehold.co/100x100.png" alt="Placeholder" width="100" height="100" title="Image 1">

---

## Lists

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
<ol>
  <li>First</li>
  <li>Second</li>
</ol>

<ul>
  <li>A</li>
  <li>B</li>
</ul>

---

## Tables

```html
<table>
  <thead><tr><th>Col1</th><th>Col2</th></tr></thead>
  <tbody><tr><td>A</td><td>B</td></tr></tbody>
  <tfoot><tr><td colspan="2">Foot</td></tr></tfoot>
</table>
```

For example:
<table>
  <thead><tr><th>Col1</th><th>Col2</th></tr></thead>
  <tbody><tr><td>A</td><td>B</td></tr></tbody>
  <tfoot><tr><td colspan="2">Foot</td></tr></tfoot>
</table>

---

## Definition lists

```html
<dl>
  <dt>Term</dt>
  <dd>Definition text</dd>
</dl>
```

For example:
<dl>
  <dt>Term</dt>
  <dd>Definition text</dd>
</dl>

---

## Horizontal rule & line breaks

```html
<hr>
Line 1<br>Line 2
```

For example:
<hr>
Line 1<br>Line 2

---

## Block container & alignment

```html
<div align="center" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <p itemprop="name">Centered blurb</p>
  <img src="https://placehold.co/100x100.png" alt="Placeholder" width="100" height="100" title="icon">
</div>
```

For example:
<div align="center" itemscope itemtype="https://schema.org/SoftwareSourceCode">
  <p itemprop="name">Centered blurb</p>
  <img src="https://placehold.co/100x100.png" alt="Placeholder" width="100" height="100" title="icon">
</div>

---

## Collapsible sections (GitHub feature)

```html
<details>
  <summary>Click to expand</summary>

  You can put **Markdown**, code blocks, images, and more here.

  ![example image](https://placehold.co/100x100.png)

</details>
```

### For example:
<details>
  <summary>Click to expand</summary>

  You can put **Markdown**, code blocks, images, and more here.

  ```bash
  echo "Hello from inside details"
  ```
  ![example image](https://placehold.co/100x100.png)

</details>

---

## Ruby annotations (East Asian)

```html
<ruby>漢<rt>hàn</rt></ruby>
<ruby>漢<rp>(</rp><rt>hàn</rt><rp>)</rp></ruby>
```

For example:\
<ruby>漢<rt>hàn</rt></ruby>
<ruby>漢<rp>(</rp><rt>hàn</rt><rp>)</rp></ruby>

---

# What’s **NOT** allowed (or unreliable)

- **Scripts, iframes, embedded objects**: `<script>`, `<iframe>`, `<embed>`, `<object>` → removed.  
- **Inline CSS & classes/ids**: `style=""`, `class=""`, `id=""` are stripped.  
- **Unsafe link schemes**: e.g., `javascript:` are stripped.  
- Some HTML5 media like `<video>`/**`<audio>`** are **not** on the allow-list (don’t rely on them in READMEs).  

---

## Commonly allowed attributes (high-value subset)

- **Links/Images:** `href`, `src`, `title`, `target` (links), sizes (`width`, `height`)  
- **Global-ish:** `align`, `lang`, `title`, `tabindex`  
- **Microdata:** `itemscope`, `itemtype`, `itemprop`  

---

## Tips & gotchas

- Prefer Markdown for headings/lists/code; use HTML only when Markdown can’t express something (e.g., `<details>`, `<kbd>`, precise image sizing).  
- For collapsibles, keep a blank line after `<summary>` before content for the most reliable Markdown parsing.  
- Keep links/images to safe schemes; `target="_blank"` works, but don’t expect `rel=` auto-insertion.  

---

