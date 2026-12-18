---
title:
aliases:
description:
tags:
  - laplace-transform
cssclasses:
permalink:
---
咱们分开两层说： 第一：**公式 $\boldsymbol{\mathcal L[y']=sY(s)-y(0^-)}$ 是怎么来的（书上那个积分硬推出来的）** 第二：**我们做题的时候，为什么直接拿来用？**

---

## 1、来源：用拉普拉斯的定义 + 分部积分（就是书上那个积分）

拉普拉斯定义： $$\mathcal L[f(t)]=\int_{0}^{\infty} f(t)e^{-st}dt$$ 现在我们要算 $\mathcal L[y'(t)]=\displaystyle\int_{0}^{\infty} y'(t),e^{-st}dt$

高数里有个方法叫**分部积分**： $$\int_{a}^{b} u,dv = uv\Big|_{a}^{b}-\int_{a}^{b}v,du$$

令 $u=e^{-st},\quad dv=y'(t)dt$ $du=-s e^{-st}dt,\quad v=y(t)$

代进去： $$ \int_{0}^{\infty} y'(t)e^{-st}dt =\left.y(t)e^{-st}\right|_{0}^{\infty} - \int_{0}^{\infty} y(t)\cdot(-s e^{-st})dt $$

先看第一项 $\left.y(t)e^{-st}\right|_{0}^{\infty}$

- 上限无穷远：只要s满足收敛条件，$e^{-st}$ 会趋向0，这一项=0
- 下限0：代入t=0，得到 $-y(0^-)\cdot e^{0}=-y(0^-)$

再看后面那一项：负负得正，把s提出来 $$ +s\int_{0}^{\infty}y(t)e^{-st}dt $$ 而 $\displaystyle\int_{0}^{\infty}y(t)e^{-st}dt$ 正好就是 $Y(s)$！

拼在一起： $$ \mathcal L[y'] = 0 - y(0^-) + sY(s) = sY(s)-y(0^-) $$ 