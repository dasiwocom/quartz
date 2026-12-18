---
title:
aliases:
description:
tags:
  - html
  - css
cssclasses:
permalink:
---
在使用AI开发网页时，他会经常漏掉一些很影响美观的设置

在手机点击网页的按钮，链接时，会经常有透明灰色阴影随着点击出现，这让有强迫症的看起来很难受

这是手机浏览器自带的触摸高亮，是浏览器自带的点击反馈，消除方法是将如下CSS加到样式表里面

```
/* 清除移动端点击灰色高亮 */
* {
    -webkit-tap-highlight-color: transparent;
}
/* 顺带清除按钮、链接默认聚焦外框 */
button, a {
    outline: none;
}
```