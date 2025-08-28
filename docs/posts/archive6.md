---
date: 2024-08-16
category:
  - Node
tag:
  - tag A
sticky: 1
---

# NodeJS
可以运行javaScript的开源框架

## 终端命令
输入指令让终端用谷歌浏览器打开百度网页
````js
open -a "Google Chrome" http://baidu.com 
````
## Buffer
>缓冲区，Buffer就是一段固定长度的内存空间，用于处理二进制数据

**特点**
1. Buffer大小是固定且无法调整
2. Buffer性能较好，可以直接对计算机内存进行操作
3. 每个元素的大小为1字节

**创建方法**
1. alloc，创建的buffer二进制对象都会归零
2. allocUnsafe，直意不安全，在创建的时候不会清空之前数据，所以会存留老数据。
3. from，创建的规则是讲每个字符转为ASCII码表的数字，然后讲数字再转为十六进制数。
**操作方法**
1. toString，buffer与字符串的转换
2. [], 对元素的读取、修改
3. 溢出，二进制的数据，会舍弃高于八位的数据
4. 中文，会转为utf-8，每个汉字会转为3个字节

## fs模块


### 写入文件 writeFile 
- write/raɪt/ File/faɪl/
````js
// 1. 引入fs
cosnt fs = require('fs')
// 2. 写入文件
fs.writeFile('./***.txt', '文件内容', err => {
    if (err) {
        // 写入失败
        return
    }
    // 写入成功
})
````

### 同步与异步
