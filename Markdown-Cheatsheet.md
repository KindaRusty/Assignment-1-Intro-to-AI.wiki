# Markdown Cheatsheet for GitHub Wiki

## Quick Reference Guide for Writing Wiki Pages

This cheatsheet covers all the Markdown syntax you'll need to format your GitHub Wiki pages professionally.

---

## Table of Contents
1. [Headings](#headings)
2. [Text Formatting](#text-formatting)
3. [Lists](#lists)
4. [Links](#links)
5. [Images](#images)
6. [Tables](#tables)
7. [Code](#code)
8. [Blockquotes](#blockquotes)
9. [Horizontal Rules](#horizontal-rules)
10. [Special Elements](#special-elements)
11. [Checklists](#checklists)
12. [Internal Wiki Links](#internal-wiki-links)

---

## Headings

### Syntax
```markdown
# Heading 1 (Largest)
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6 (Smallest)
```

### Result
# Heading 1 (Largest)
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6 (Smallest)

### Usage Tips
- Use `#` for main titles/page titles
- Use `##` for major sections
- Use `###` and below for subsections
- Don't skip heading levels (e.g., don't jump from `#` to `###`)

---

## Text Formatting

### Syntax and Result

| Format | Markdown | Result |
|--------|----------|--------|
| Bold | `**bold text**` | **bold text** |
| Italic | `*italic text*` | *italic text* |
| Bold + Italic | `***bold and italic***` | ***bold and italic*** |
| Strikethrough | `~~strikethrough~~` | ~~strikethrough~~ |
| Underline | `<u>underline</u>` | <u>underline</u> |
| Monospace | `` `monospace` `` | `monospace` |

### Usage Tips
- Use **bold** for important terms and definitions
- Use *italic* for emphasis and references
- Use ~~strikethrough~~ to show removed/deprecated items
- Use `monospace` for code, variables, or technical terms

---

## Lists

### Unordered Lists (Bullet Points)

#### Syntax
```markdown
- Item 1
- Item 2
  - Nested item 2.1
  - Nested item 2.2
- Item 3
```

#### Result
- Item 1
- Item 2
  - Nested item 2.1
  - Nested item 2.2
- Item 3

#### Alternative Bullets
```markdown
* Item with asterisk
+ Item with plus sign
- Item with hyphen
```

### Ordered Lists (Numbered)

#### Syntax
```markdown
1. First item
2. Second item
   1. Nested item 2.1
   2. Nested item 2.2
3. Third item
```

#### Result
1. First item
2. Second item
   1. Nested item 2.1
   2. Nested item 2.2
3. Third item

### Mixed Lists

```markdown
1. First item
   - Bullet under numbered item
   - Another bullet
2. Second item
   - Sub-item
```

### Usage Tips
- Use `-` for bullet points (most common)
- Use numbers for step-by-step instructions
- Indent nested items with 2-3 spaces
- You can mix ordered and unordered lists

---

## Links

### Basic Link

#### Syntax
```markdown
[Link text](https://www.example.com)
```

#### Result
[Link text](https://www.example.com)

### Link with Title (Hover Text)

#### Syntax
```markdown
[Link text](https://www.example.com "Page Title")
```

#### Result
[Link text](https://www.example.com "Page Title")

### Email Link

#### Syntax
```markdown
[Email me](mailto:your.email@example.com)
```

#### Result
[Email me](mailto:your.email@example.com)

### Direct URL

#### Syntax
```markdown
https://www.example.com
```

#### Result (Auto-linked)
https://www.example.com

### Usage Tips
- Use descriptive link text (not "click here")
- Always include `https://` for external links
- Add descriptive titles for important links
- Use relative paths for internal files

---

## Images

### Basic Image

#### Syntax
```markdown
![Alt text](image-url.jpg)
```

#### Result
Displays the image with alt text fallback

### Image with Link

#### Syntax
```markdown
[![Alt text](image-url.jpg)](https://www.example.com)
```

#### Usage Tips
- Always include alt text for accessibility
- Use descriptive alt text
- Supported formats: JPG, PNG, GIF, WebP, SVG
- Images must be hosted online (use URLs)
- Limit image size for better loading

### Note
GitHub Wiki supports images from:
- External URLs
- GitHub repository files
- Direct image links

---

## Tables

### Basic Table

#### Syntax
```markdown
| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |
```

#### Result
| Header 1 | Header 2 | Header 3 |
|----------|----------|----------|
| Cell 1   | Cell 2   | Cell 3   |
| Cell 4   | Cell 5   | Cell 6   |

### Table with Alignment

#### Syntax
```markdown
| Left-aligned | Center-aligned | Right-aligned |
|:-------------|:--------------:|---------------:|
| L1           | C1             | R1            |
| L2           | C2             | R2            |
```

#### Result
| Left-aligned | Center-aligned | Right-aligned |
|:-------------|:--------------:|---------------:|
| L1           | C1             | R1            |
| L2           | C2             | R2            |

#### Alignment Options
- `:---` for left alignment
- `:---:` for center alignment
- `---:` for right alignment
- `---` for default (left)

### Complex Table Example

```markdown
| Feature | Support | Notes |
|---------|---------|-------|
| Sorting | ✓ | Use pipes properly |
| Merging | ✗ | Not available |
| Styling | Limited | Basic markdown only |
```

### Usage Tips
- Minimum 3 columns required for proper display
- Use consistent column count
- Pipes (`|`) must align properly
- You can use markdown formatting inside cells

---

## Code

### Inline Code

#### Syntax
```markdown
Use `variable_name` in your code.
```

#### Result
Use `variable_name` in your code.

### Code Blocks (Multiple Lines)

#### Syntax
````markdown
```
This is a simple code block
No syntax highlighting
```
````

#### Result
```
This is a simple code block
No syntax highlighting
```

### Code Blocks with Syntax Highlighting

#### Syntax for Python
````markdown
```python
def hello_world():
    print("Hello, World!")
    return True
```
````

#### Result
```python
def hello_world():
    print("Hello, World!")
    return True
```

### Code Blocks with Other Languages

#### JavaScript
````markdown
```javascript
const greeting = "Hello, World!";
console.log(greeting);
```
````

#### HTML
````markdown
```html
<div class="container">
  <h1>Hello, World!</h1>
</div>
```
````

#### SQL
````markdown
```sql
SELECT * FROM users WHERE id = 1;
```
````

#### Bash/Shell
````markdown
```bash
$ cd my-project
$ git add .
$ git commit -m "Initial commit"
```
````

### Supported Languages
- python, javascript, java, c, cpp, csharp, ruby, php
- go, rust, swift, kotlin, typescript, sql, bash, shell
- markdown, yaml, json, xml, html, css, scss, and many more

### Usage Tips
- Always specify the language for syntax highlighting
- Use code blocks for multiple lines
- Use inline code for single terms or commands
- Code blocks are great for showing examples

---

## Blockquotes

### Single-line Blockquote

#### Syntax
```markdown
> This is a blockquote.
```

#### Result
> This is a blockquote.

### Multi-line Blockquote

#### Syntax
```markdown
> This is a blockquote.
> It can span multiple lines.
> Each line starts with >
```

#### Result
> This is a blockquote.
> It can span multiple lines.
> Each line starts with >

### Nested Blockquote

#### Syntax
```markdown
> This is a blockquote.
> > This is a nested blockquote.
> Back to the first level.
```

#### Result
> This is a blockquote.
> > This is a nested blockquote.
> Back to the first level.

### Blockquote with Markdown

#### Syntax
```markdown
> **Important:** This blockquote contains:
> - Bold text
> - A list
> - *Italic text*
```

#### Result
> **Important:** This blockquote contains:
> - Bold text
> - A list
> - *Italic text*

### Usage Tips
- Use blockquotes for important information or warnings
- Use for highlighting quoted material
- Can combine with other markdown formatting
- Great for call-out boxes

---

## Horizontal Rules

### Syntax (Multiple Options)
```markdown
---

***

___
```

### Result

---

### Usage Tips
- Use to visually separate sections
- Typically use `---` for consistency
- Must have blank lines before and after

---

## Special Elements

### Emphasis Box (using blockquote)

```markdown
> 💡 **Tip**: This is an important tip for your work.
```

### Warning Box

```markdown
> ⚠️ **Warning**: This is a critical warning.
```

### Info Box

```markdown
> ℹ️ **Note**: Additional information goes here.
```

### Success Message

```markdown
> ✅ **Success**: This task is complete.
```

### Emoji Supported
```markdown
✓ ✗ ✓/✗ ← ↑ → ↓
😀 😃 😄 😁 👍 👎
📝 📄 📋 📊 📈 📉
🎯 🔔 ⚡ 🚀 🔥 💯
```

---

## Checklists

### Basic Checkbox List

#### Syntax
```markdown
- [x] Completed task
- [ ] Incomplete task
- [x] Another completed task
```

#### Result
- [x] Completed task
- [ ] Incomplete task
- [x] Another completed task

### Nested Checklist

```markdown
- [x] Main task completed
  - [x] Subtask 1
  - [ ] Subtask 2
- [ ] Another main task
```

### Usage Tips
- `[x]` for completed items
- `[ ]` for incomplete items
- Great for tracking progress
- Use for milestone tracking

---

## Internal Wiki Links

### Link to Another Wiki Page

#### Syntax
```markdown
[[Home]]
[[Introduction Draft]]
[[Research Findings]]
```

### Link with Different Text

#### Syntax
```markdown
[[Home|Click here to go home]]
```

#### Result
Links to "Home" but displays as "Click here to go home"

### Link to Section in Same Page

#### Syntax
```markdown
[[#headings]]
[[#usage-tips]]
```

### Link with Anchor

```markdown
[Jump to Code Section](#code)
```

### Usage Tips
- Page names are case-sensitive
- Use for navigation between wiki pages
- Great for creating table of contents
- Use for cross-referencing related pages

---

## Commonly Used Combinations

### Progress Update Example

```markdown
## Week 1 Progress

### Status
- [x] Read base documents
- [x] Identify research topic
- [ ] Start writing introduction
- [ ] Submit first draft

### Key Findings
1. **Issue 1**: [Description]
2. **Issue 2**: [Description]
3. **Issue 3**: [Description]

### Resources Found
| Source | Type | Reliability |
|--------|------|-------------|
| Paper 1 | Journal | High |
| Paper 2 | Website | Medium |

### Notes
> Important point discovered during research

### Next Steps
- [ ] Continue research on Issue 2
- [ ] Find at least 3 more sources
- [ ] Draft findings section
```

### Research Note Example

```markdown
## Research Note: [Topic]

**Source**: [Citation]

### Key Points
- First important point
- Second important point
  - Sub-point explaining further
  - Another clarification

### Quotes
> "Important quote from the source"

### My Analysis
[Your interpretation and synthesis]

### Related Topics
- [[Related Topic 1]]
- [[Related Topic 2]]

---
**Date Added**: January 16, 2026
```

### Milestone Tracking Example

```markdown
# Assignment 1 - Milestone 2 Progress

## Current Status: 60% Complete

### Completed
- [x] Research plan finalized
- [x] 8 sources identified
- [x] Initial analysis done

### In Progress
- [ ] Writing findings section
- [ ] Synthesizing information

### Not Started
- [ ] Conclusion draft
- [ ] Final review

### Word Count
- Target: 1,800-2,500 words
- Current: 1,200 words
- Remaining: 600-1,300 words

### Timeline
- [ ] **Week 1-2**: Research ✓
- [ ] **Week 3**: Analysis and drafting (IN PROGRESS)
- [ ] **Week 4**: Finalization

> ⚠️ On track but need to increase writing pace
```

---

## Quick Tips Summary

### DO's ✓
- ✓ Use consistent formatting
- ✓ Be generous with whitespace
- ✓ Use headers to organize
- ✓ Link between related pages
- ✓ Use emoji for visual interest
- ✓ Keep paragraphs short and scannable

### DON'Ts ✗
- ✗ Don't overuse **bold** or *italic*
- ✗ Don't create overly complex tables
- ✗ Don't forget blank lines between sections
- ✗ Don't use too many heading levels
- ✗ Don't embed images without context
- ✗ Don't mix markdown syntax inconsistently

---

## Preview Before Publishing

**Always use the Preview tab** before saving to:
- Check formatting is correct
- Ensure links work
- Verify images display
- Confirm layout looks good

---

## GitHub-Specific Markdown Features

### Mention a User
```markdown
@username will be notified
```

### Reference an Issue or PR
```markdown
This fixes #123
Related to #456
```

### Mention a Team
```markdown
@organization/team-name
```

### Task Lists in Issues
```markdown
- [x] Task 1
- [ ] Task 2
```

### Footnotes
```markdown
Here is a footnote reference[^1].

[^1]: This is the footnote content.
```

---

## Useful Keyboard Shortcuts in GitHub Wiki Editor

| Shortcut | Action |
|----------|--------|
| `Ctrl+B` | Make selected text bold |
| `Ctrl+I` | Make selected text italic |
| `Ctrl+Alt+1` | Insert H1 heading |
| `Ctrl+Alt+2` | Insert H2 heading |
| `Ctrl+Space` | Insert code block |
| `Tab` | Indent list item |
| `Shift+Tab` | Outdent list item |

---

## Common Mistakes and How to Fix Them

### Mistake 1: Forgetting spaces around links
```markdown
❌ WRONG: [Link](https://example.com)text
✓ RIGHT: [Link](https://example.com) text
```

### Mistake 2: Unaligned table pipes
```markdown
❌ WRONG:
| Header 1 | Header 2 |
| Cell 1 | Cell 2 |

✓ RIGHT:
| Header 1 | Header 2 |
|----------|----------|
| Cell 1   | Cell 2   |
```

### Mistake 3: Code block language not specified
```markdown
❌ WRONG:
```
code here
```

✓ RIGHT:
```python
code here
```
```

### Mistake 4: Internal links with wrong syntax
```markdown
❌ WRONG: [Introduction Draft](Introduction Draft)
✓ RIGHT: [[Introduction Draft]]
```

---

## Additional Resources

- **Official GitHub Markdown Guide**: https://guides.github.com/features/mastering-markdown/
- **GitHub Flavored Markdown Spec**: https://github.github.com/gfm/
- **Markdown Tutorial**: https://www.markdowntutorial.com/
- **Emoji Cheat Sheet**: https://www.webfx.com/tools/emoji-cheat-sheet/

---

## Practice Exercise

Try creating a wiki page with:
1. Three different heading levels
2. At least one table with alignment
3. A mixed ordered and unordered list
4. A code block with syntax highlighting
5. A blockquote with markdown inside
6. Internal links to other pages
7. An emoji in a checkbox list

---

**Last Updated**: January 16, 2026
**Version**: 1.0