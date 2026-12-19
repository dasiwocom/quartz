---
title:
aliases:
description:
tags:
  - windows
  - network
cssclasses:
permalink:
---
在安装Windows系统或者新电脑初次启动的时候，可能出现一个困境：电脑需要联网才能进行下一步，但新系统还没有网络驱动没有办法联网

在联网页面，键盘按下Shift+F10，如果没弹出黑框，笔记本就按Fn + Shift + F10弹出黑色命令窗口，输入这一行，直接敲回车：

```
OOBE\BYPASSNRO
```

回车之后电脑会自动重启，重新回到这个联网界面，这时候页面会多出来一个选项：我没有Internet连接，点击在之后就可以继续系统安装引导进入桌面

OOBE：Windows开箱初始化设置界面

BYPASSNRO（Bypass Network Requirement Override）：绕过联网强制检验

OOBE\BYPASSNRO：调用系统内置脚本，写入注册表标记，重启OOBE并解锁离线安装选项，属于微软自带功能，并非破解，可以放心使用。