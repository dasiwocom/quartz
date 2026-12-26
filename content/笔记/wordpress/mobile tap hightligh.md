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
When using AI to develop Web pages, it often omits[^omit] certain styling settings that greatly affect the visual appearance.
On mobile devices, tapping buttons or links on a webpage frequently brings up a translucent[^translucent] gray highlight. This can be quite annoying for those who are about neat visuals.
This is the default mobile browser touch highlight effect, a built-in[^built-in] tap feedback. To remove it, add the following CSS to your stylesheet.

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

[^omit]: to leave somthing out, not include it
[^translucent]: not solid clear;you can partly see throught it 
[^built-in]: already inside a program or device, not added after