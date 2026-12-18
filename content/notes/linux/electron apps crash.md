---
title:
aliases:
description:
tags:
  - linux
  - electron
  - sandbox
  - chromium
cssclasses:
permalink:
---
在使用Linux系统时，常常会出现应用闪退的情况，例如：QQ音乐，QQ，微信，IDE。

原因是软件使用的是Electron/Chromium内核，而Debian，LinuxMint等系统对Chromium沙箱权限（sandbox）限制严格，Electron程序默认开启沙箱会冲突，直接崩溃退出。

解决方法是使用终端使用启动命令加参数:

```
--no-sandbox
```

例如，临时测试QQ音乐，QQ和微信：

```
qqmusic --no-sandbox
qq --no-sandbox
wechat --no-sandbox
```

如果这个方法有用的话可以确定是沙箱问题

永久修复这里以以QQ音乐为例子：

1.终端输入命令

```
sudo nano /usr/share/applications/qqmusic.desktop
```

2.修改Exec启动行

```
Exec=/opt/qqmusic/qqmusic %U
```

将上面原内容替换为

```
Exec=/opt/qqmusic/qqmusic --nosandbox
```

3.保存并刷新系统缓存

```
update-desktop-database /usr/share/applications/
```