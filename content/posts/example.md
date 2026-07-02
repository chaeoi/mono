---
title: 示例文章
date: 2016-01-01
tags: [示例, 排版]
math: true
---

### 段落与强调

正文段落直接书写即可。行内可以使用 **加粗**、*斜体*、~~删除线~~ 以及 `行内代码`。

### 列表

无序列表：

- 第一项
- 第二项
    - 嵌套项

有序列表：

1. 步骤一
2. 步骤二
3. 步骤三

### 引用

> 引用用于摘录或强调一段内容。

### 链接与图片

[Hugo 官网](https://gohugo.io/)

![Hugo Logo](https://gohugo.io/images/hugo-logo-wide.svg)

### 代码块

代码块会自动带有复制按钮：

```go
package main

import "fmt"

func main() {
    fmt.Println("hello")
}
```

### 表格

| 名称 | 说明 |
| --- | --- |
| title | 文章标题 |
| date | 发布日期 |
| tags | 标签列表 |

### 数学公式

在 front matter 中加入 `math: true` 后即可渲染公式。

行内公式：$E = mc^2$。

独立公式：

$$
\int_{-\infty}^{\infty} e^{-x^2} \, dx = \sqrt{\pi}
$$
