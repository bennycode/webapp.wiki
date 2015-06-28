**Ideas**
- [Concept: Markdown with YAML Front Matter](http://learn.getgrav.org/content/content-pages#page-file)
- https://github.com/bradfrost/atomic-design/blob/master/chapter-1.md

## Separate pages

```markdown
# Page
This is page 1
---
# Page2
This is page 2
```

## Define properties

```markdown
name: agenda
class: middle, center

# Agenda
The name of this slide is {{ name }}.
```

## Content classes

- Inspired by [Remark](http://remarkjs.com/#12)

```markdown
.footnote[.red.bold[*] Important footnote]
```

## List in lists

```markdown
- Use some simple functions
- - $toUpper
- - $toLower
- - $add
- - $multiply
```
