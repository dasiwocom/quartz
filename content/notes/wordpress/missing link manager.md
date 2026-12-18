---
title:
aliases:
description:
tags:
  - wordpress
cssclasses:
permalink:
---
刚搭建WordPress时，后台会没有链接管理，这就需要我们手动开启，在主题的functions.php文件里添加如下代码

```
//开启后台链接管理
add_filter( 'pre_option_link_manager_enabled', '__return_true' );
```