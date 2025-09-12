# Welcome to the GitHub Flavored Markdown (GFM) HTML Reference

👋 Welcome! This site is your **complete guide** to using **HTML inside GitHub Flavored Markdown (GFM)**.  

GitHub supports a **safe subset of HTML tags and attributes** in Markdown files.  
This reference provides:

✅ A full list of allowed tags  
✅ Examples with rendered output  
✅ Best practices & gotchas  
✅ Quick reference tables  
✅ Links to official docs & reliable sources  

---

## 🚀 Quick Start Examples

Here are some of the most useful HTML tricks you can use in GitHub Markdown:

### Collapsible Sections
```html
<details>
  <summary>Click to expand</summary>

  Hidden text, **Markdown formatting**, and even code blocks!

  ```bash
  echo "Hello"
  ```
</details>
```

<details>
  <summary>Click to expand</summary>

  Hidden text, **Markdown formatting**, and even code blocks!

  ```bash
  echo "Hello"
  ```
</details>

---

### Tables with Rowspan/Colspan

```html
<table>
  <tr><th>Feature</th><th colspan="2">Support</th></tr>
  <tr><td>Tables</td><td>✅</td><td>With HTML</td></tr>
  <tr><td rowspan="2">Rowspan</td><td>Yes</td><td>Example</td></tr>
  <tr><td>No</td><td>Example</td></tr>
</table>
```

<table>
  <tr><th>Feature</th><th colspan="2">Support</th></tr>
  <tr><td>Tables</td><td>✅</td><td>With HTML</td></tr>
  <tr><td rowspan="2">Rowspan</td><td>Yes</td><td>Example</td></tr>
  <tr><td>No</td><td>Example</td></tr>
</table>

---

### Keyboard Shortcuts

```html
Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to copy.
```

Press <kbd>Ctrl</kbd> + <kbd>C</kbd> to copy.

---

## 📖 Learn More

- [Full Reference (README)](../README.md)  
- [GitHub Docs: Writing on GitHub](https://docs.github.com/github/writing-on-github)  
- [Creative Commons Attribution 4.0 License](https://creativecommons.org/licenses/by/4.0/)  

---

💡 **Tip:** Always preview your Markdown on GitHub.com — rendering may differ from local editors.
