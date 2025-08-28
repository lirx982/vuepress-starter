---
date: 2024-08-13
category:
  - nginx
tag:
  - tag A
sticky: 1
---

# Nginx相关

包括配置文件、代理模式、负载均衡...

<!-- more -->

## Nginx常用命令

```js
cd /usr/local/nginx/sbin/
./nginx  启动
./nginx -s stop  停止
./nginx -s quit  安全退出
./nginx -s reload  重新加载配置文件
ps aux|grep nginx  查看nginx进程
```

## 配置文件

配置文件.

### ifame

Here is the content.

## 代理模式

配置文件.

### 正向代理

比如vpn，客户端正向代理
国内 --代理访问--> nginx香港 --访问--> 美国

### 反向代理

客户端 ---访问---> nginx代理服务器 ---访问---> 地区的服务器

## 负载均衡

轮询

加权轮询：服务器加权重

iphash

## 动静分离

客户端 ---访问---> Nginx ---静态请求本地---> Nginx

## 流程

### 服务器安装nginx

```js
yum install nginx
```