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
When using linux, applications such as QQ Music, QQ, WeChat and IDEs often crash unexpectedly.
This happens because this apps run on Electron/Chromium engine.Systems like Debian and LinuxMint enforce strict restrictions on Chromium sandbox permissions.Electron programs enable the sandbox by default,which causes conflicts and results in an immediate exit.
The workaround[^workaround] is to launch the program from the terminal with an additional argument[^argument].
```
--no-sandbox
```
For example, to temporarily test QQ Music, QQ and WeChat:
```
qqmusic --no-sandbox
qq --no-sandbox
wechat --no-sandbox
```
If this works, you can confirm that the issue is caused by the sandbox.
For a permenant fix, we will use QQ Music as an example.
1.Enter the command in the terminal
```
sudo nano /usr/share/applications/qqmusic.desktop
```
2.Modify the Exec launch line
```
Exec=/opt/qqmusic/qqmusic %U
```
Replace the original content above with
```
Exec=/opt/qqmusic/qqmusic --nosandbox
```
3.Save the file and refresh the system cache
```
update-desktop-database /usr/share/applications/
```

[^workaround]:临时解决办法
[^argument]:命令行参数