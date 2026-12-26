---
title:
aliases:
description:
tags:
  - wordpress
cssclasses:
permalink:
---
When first setup wordpress, the link manager option may not appear in the admin dashboard. We need to enable it manually by addig the following code to the theme's functions.php file.

```
//enable link manager
add_filter( 'pre_option_link_manager_enabled', '__return_true' );
```