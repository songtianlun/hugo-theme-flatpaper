---
title: Markdown 元素一览
date: 2026-05-18
categories: ["文档"]
tags: ["Markdown", "FlatPaper"]
cover: /images/cover/notebook.webp
---

这篇文章把主题支持的排版元素集中放在一起，方便调样式时对照。

<!--more-->

## 提示块

用短代码写：

{{< note warning "注意事项" >}}
提供标题时，note 会渲染为可折叠的 disclosure。
{{< /note >}}

{{< note success >}}
不提供标题时，note 是一个普通的提示块。
{{< /note >}}

也可以直接用 GitHub 的 alert 语法：

> [!TIP]
> 这段会渲染成同样的提示块样式。

## 标签页

{{< tabs "包管理器" >}}
{{< tab "npm" >}}
```bash
npm install
```
{{< /tab >}}
{{< tab "pnpm" >}}
```bash
pnpm install
```
{{< /tab >}}
{{< /tabs >}}

## 代码块

```go
package main

import "fmt"

// 单击行号高亮整行，双击复制该行。
func main() {
	names := []string{"paper", "tape", "ink"}
	for i, name := range names {
		fmt.Printf("%d: %s\n", i, name)
	}
}
```

```python
def greet(name: str = "world") -> str:
    """A short docstring."""
    return f"hello, {name}"
```

行内代码写作 `const x = 1`。

## 列表与引用

- 无序列表项
- 另一项
  - 嵌套项

1. 有序列表
2. 第二项

> 普通引用块保持原样，不会变成提示块。

## 表格

| 配置项 | 默认值 | 说明 |
| --- | --- | --- |
| `color` | `green` | 主题色 |
| `code.theme` | `simple` | 代码块外观 |
| `note.style` | `sticky` | 提示块外观 |

## 其他

**加粗文本**默认使用主题色，*斜体*、~~删除线~~ 与 [链接](https://gohugo.io/) 也都有样式。
