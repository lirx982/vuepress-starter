---
date: 2024-08-14
category:
  - http
tag:
  - tag A
sticky: 1
---

# 网络&浏览器

<!-- more -->

## 同源策略
同源策略 是浏览器的一种安全策略。
1.  协议相同
2.  主机ip相同
3.  端口相同
其中有一个不相同就视作非同源请求，这时候就会产生跨域。

## 跨域
### VUE项目中处理跨域问题如下
**Proxy**

代理（proxy）也称网络代理，是一种特殊的网络服务，允许一个（一般为客户端）通过这个服务与另一个网络终端（一般为服务器）进行非直接的连接。

*方案一*

通过vue-cli脚手架工具搭建项目，我们可以通过webpack为我们起一个本地服务器作为请求代理对象通过该服务器转发请求至目标服务器，得到结果再转发给前端，但是最终发布上线时如果web应用和接口服务器不再一起仍会跨域。

在vue.config.js文件，新增以下代码

````js
amodule.exports = {
  devServer: {
    host: '128.0.0.1',
    port: 8081,
    open: true, // vue项目启动自动打开浏览器
    proxy：{
      '/api': { // '/api'是代理标识，用于告诉node，url前面是/api的就是使用代理的
        target: "http://xxx.xxx.xx.xx:8080", // 目标地址，一般指后台服务器地址
        changeOrigin: true, // 允许跨域
        pathRewrite: { // pathRewrite 的作用是把实际Request Url中'/api'用" "代替
          '^/api': ''
        }
      }
    }
  }
}
````
通过axios发送请求中，配置请求的跟路径

````js
axios.defaults.baesURL = '/api'
````

*方案二*

此外，还可以通过服务器实现代理请求转发
以<font face="微软雅黑" color="#005cc5" size=3>文章</font>框架为例

````js
const express = require('express');
const app = express();
const { createProxyMiddleware } = require('http-proxy-middleware');
// 跨域访问
app.use('/api', createProxyMiddleware({
    target: 'http://localhost:4000',  // 目标服务器
    changeOrigin: true, // 是否改变请求头中的 Origin
    pathRewrite: {
        '^/api': '', // 将 '/api' 重写为空，这样请求会被代理到 'http://api.example.com/'
    },
    onProxyReq: (proxyReq, req, res) => {
        // 这里可以修改请求，比如添加头信息等
        // proxyReq.setHeader('Authorization', 'Bearer token');
    },
    onError: (err, req, res) => {
        res.status(500).send('Proxy error');
    },
}));
````
*方案三*
通过配置<font face="微软雅黑" color="#005cc5" size=3>Nginx</font>实现代理

````js
serve {
  listen 80;
  server_name  localhost;
  
  #baidu代理
  location /baidu {
    proxy_pass http://www.baidu.com/;
    proxy_set_header Host www.baidu.com;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
    
    # 对百度的重定向进行处理
    proxy_redirect http://www.baidu.com/ /baidu/;
  }
}
````