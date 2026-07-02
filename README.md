# Mono

一个简洁的 Hugo 主题，修改自 [joway/hugo-theme-yinyang](https://github.com/joway/hugo-theme-yinyang)。

## 特性

- 按年份分组的文章列表
- 标签与标签页
- 代码块一键复制
- KaTeX 数学公式渲染
- LXGW WenKai 字体
- RSS / Atom 订阅
- busuanzi 访问统计
- 社交链接

## 使用

将主题放入站点的 `themes` 目录，或直接以本仓库作为站点根目录使用。

站点配置见 `config.yml`：

```yaml
baseURL: ""
title: Mono
defaultContentLanguage: zh

params:
    author: Mono
    math: false
```

可用的 `params` 字段：

| 字段 | 说明 |
| --- | --- |
| author | 作者名，同时作为默认站点标题 |
| headTitle | 页首标题，未设置时回退到 author |
| description | 站点或副标题描述 |
| math | 是否全局启用数学公式 |
| favicon | 站点图标 |
| socials | 社交链接列表，每项包含 name 与 link |
| extraHead | 注入到 `head` 的额外内容 |
| extraBody | 注入到文章页末尾的额外内容 |

社交链接示例：

```yaml
params:
    socials:
        - name: GitHub
          link: https://github.com/
        - name: Email
          link: mailto:you@example.com
```

## 写作

文章放在 `content/posts` 下，front matter 示例：

```yaml
---
title: 示例文章
date: 2016-01-01
tags: [示例, 排版]
math: true
---
```

各类排版与用法可参考 `content/posts/example.md`。

## 数学公式

公式基于 KaTeX，通过 goldmark 的 passthrough 传递分隔符，再在页面加载后统一渲染。

在 `config.yml` 中将 `params.math` 设为 `true` 可全局启用，或在单篇文章的 front matter 中设置 `math: true` 仅对该文启用。

支持的分隔符：

- 行内：`$...$` 或 `\(...\)`
- 独立：`$$...$$` 或 `\[...\]`

## 许可

沿用上游主题的许可协议。
