---
date: 2024-08-13
category:
  - HTML
tag:
  - tag A
sticky: 1
---

# <img src="./public/icon/html.png" width=25px>HTML相关

包括html、css、js...

<!-- more -->

## HTML

超文本标记语言（英语：HyperText Markup Language，简称：HTML）是一种用来结构化 Web 网页及其内容的标记语言。

### ifame

HTML 内联框架元素 (\<iframe\>\) 表示嵌套的browsing context。它能够将另一个 HTML 页面嵌入到当前页面中。
#### 脚本
在框架内部，脚本可以通过 window.parent 引用父窗口对象。

脚本访问框架内容必须遵守同源策略，并且无法访问非同源的 window 对象的几乎所有属性。同源策略同样适用于子窗体访问父窗体的 window 对象。跨域通信可以通过 window.postMessage 来实现。
