Welcome to the py-ulord-api wiki!

欢迎使用py-ulord-api。

# 目录

- [概述](#概述)
- [组织结构](#组织结构)
- [项目特点](#项目特点)
- [代办事项](#代办事项)
- [贡献](#贡献)
  - [bug提交](#bug提交)
  - [拉取请求](#拉取请求)
- [想读懂本项目？](#想读懂本项目？)
- [教程](#教程)

# 概述

一个ulord平台层http客户端工具包，

在阅读本文档之前，你应该注意以下几点：

**重要**：py-ulord-api包目前只支持ulord平台层0.1版本，适用python2.7。

**注意**：这个库会随时更改以兼容ulord平台层http接口。目前已经和平台层0.1版本的接口进行适配并测试。如果你用了和平台层对应版本不一致时可能会有一些问题。

# 组织结构

这个包包含三大功能，包含命令行，python接口以及web接口。

python接口也是一个python包，支持大部分的功能。推荐你使用这种方式。

命令行是对python接口的一个简单封装。推荐你测试接口的时候用这种方式。

web接口也是对python接口的一个简单封装。对python接口提供web服务，便于开发。

# 项目特点

1、封装ulord平台层http接口。自动处理数据加密等问题，确保接口访问的安全性。

2、资源可以存储在[UDFS](https://github.com/UlordChain/Ulord-platform/blob/master/doc/ulord_paas_zh.md#ulord%E5%88%86%E5%B8%83%E5%BC%8F%E6%96%87%E4%BB%B6%E7%B3%BB%E7%BB%9Fudfs)中。

3、对资源的价格、简介等信息都可存储在[ulord原链](https://github.com/UlordChain/Ulord-platform/blob/master/doc/ulord_paas_zh.md#ulord%E5%8C%BA%E5%9D%97%E9%93%BE)中。

4、提供一些创建数据库、RSA前后端加密等功能。

# 代办事项
* [x] 添加代办事项
* [ ] 更新文档
* [ ] 支持python3
* [ ] 更友好的接口表现
* [ ] 多线程下载
* [ ] 添加单元测试
* [ ] docker 环境

# 贡献

## bug提交

你可以在[https://github.com/UlordChain/py-ulord-api/issues](https://github.com/UlordChain/py-ulord-api/issues)下提交bug。

## 拉取请求

非常欢迎拉取请求。在提交一个新的拉取请求时，请等待格式的说明。

# 想读懂本项目？

一些你可以开始的地方。

初级程序员接口主文件：[ulordapi/user.py](https://github.com/UlordChain/py-ulord-api/blob/master/ulordapi/user.py#L237)

中级程序员接口主文件：[ulordapi/user.py](https://github.com/UlordChain/py-ulord-api/blob/master/ulordapi/user.py#L254)

命令行主文件：[ulordapi/daemonCLI.py](https://github.com/UlordChain/py-ulord-api/blob/master/ulordapi/daemonCLI.py)

web接口主文件：[ulordapi/webServer.py](https://github.com/UlordChain/py-ulord-api/blob/master/ulordapi/webServer.py)

# 教程
这是一个如何使用SDK(该项目)开发博客的[教程](https://github.com/UlordChain/py-ulord-api/wiki/%E5%A6%82%E4%BD%95%E4%BD%BF%E7%94%A8SDK%E5%BC%80%E5%8F%91%E4%B8%80%E4%B8%AA%E5%8D%9A%E5%AE%A2)

