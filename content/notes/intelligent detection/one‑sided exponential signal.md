---
title:
aliases:
description:
tags:
  - fourier-transform
cssclasses:
permalink:
---

$$
x(t)=\begin{cases}
0, & t<0\\[4pt]
e^{-t}, & t\ge 0
\end{cases}
$$

翻译成人话：

- 时间还没到 0（$t<0$）的时候，信号是 0，什么都没有；
- 时间到了 0 以后（$t\ge0$），信号按 $e^{-t}$ 往下掉，是一条从 1 开始、慢慢衰减到 0 的曲线。

这种信号叫"单边指数信号"。题目要我们画出它的幅频图和相频图。

## 第一步：先求这个信号的傅里叶变换 $X(\omega)$

**为什么要先求它？** 因为幅频图、相频图，都是从 $X(\omega)$ 里拆出来的。$X(\omega)$ 是一个复数，复数拆成两半：一半叫"大小"（幅值），一半叫"角度"（相位）。

傅里叶变换的公式是：

$$
X(\omega)=\int_{-\infty}^{+\infty}x(t)\,e^{-j\omega t}\,dt
$$

**这里怎么算？** 注意 $t<0$ 时 $x(t)=0$，积分那一段对结果没贡献，所以积分下限可以直接从 0 开始：

$$
X(\omega)=\int_{0}^{+\infty}e^{-t}e^{-j\omega t}\,dt
$$

两个指数相乘，指数可以加起来：

$$
X(\omega)=\int_{0}^{+\infty}e^{-(1+j\omega)t}\,dt
$$

套积分公式 $\int e^{at}dt=\frac{1}{a}e^{at}$，这里 $a=-(1+j\omega)$。代入上下限 0 和 $+\infty$（$t\to+\infty$ 时指数那项趋于 0），得到：

$$
X(\omega)=\frac{1}{1+j\omega}
$$

✅ 这就是这个信号的傅里叶变换。它是个复数，分母里既有实数 1，又有虚数 $j\omega$。

## 第二步：把复数整理成"实部 + 虚部"的样子

**为什么要整理？** 因为要算一个复数的"大小"和"角度"，先得知道它的实部、虚部分别是多少。

给 $\frac{1}{1+j\omega}$ 分子分母同乘 $(1-j\omega)$（这叫有理化）：

$$
X(\omega)=\frac{1}{1+j\omega}\cdot\frac{1-j\omega}{1-j\omega}
=\frac{1-j\omega}{1+\omega^2}
$$

拆开写：

$$
X(\omega)=\underbrace{\frac{1}{1+\omega^2}}_{\text{实部 }R}
-j\underbrace{\frac{\omega}{1+\omega^2}}_{\text{虚部 }I}
$$

记住这两个数：

- 实部 $R=\dfrac{1}{1+\omega^2}$
- 虚部 $I=\dfrac{\omega}{1+\omega^2}$（前面有个负号）

## 第三步：求幅频特性（幅值随频率怎么变）

**什么是幅值？** 一个复数 $R+jI$，它的"大小"就是 $\sqrt{R^2+I^2}$，相当于直角三角形的斜边。

代入上面的 $R$、$I$：

$$
|X(\omega)|=\sqrt{R^2+I^2}
=\sqrt{\left(\frac{1}{1+\omega^2}\right)^2+\left(\frac{\omega}{1+\omega^2}\right)^2}
$$

根号里提公因式化简后：

$$
|X(\omega)|=\frac{1}{\sqrt{1+\omega^2}}
$$

**这条曲线怎么读（对应幅频图）**

- 当 $\omega=0$（直流）：$|X|=\frac{1}{\sqrt{1+0}}=1$，最大；
- 当 $\omega=1$：$|X|=\frac{1}{\sqrt2}\approx0.707$；
- 当 $\omega$ 越来越大：分母越来越大，$|X|$ 越来越小，趋近 0；
- $\omega$ 取负数和正数，结果一样（因为 $\omega$ 平方了），所以曲线左右对称，是个偶函数。

一句话：频率越低，信号幅度越大；频率越高，幅度被压得越小。

## 第四步：求相频特性（相位随频率怎么变）

**什么是相位？** 复数在复平面上和实轴的夹角，公式是 $\varphi=\arctan\dfrac{I}{R}$。

把 $R$、$I$ 代进去：

$$
\varphi(\omega)=\arctan\left(\frac{-\omega}{1}\right)=-\arctan(\omega)
$$

**这条曲线怎么读（对应相频图）**

- 当 $\omega=0$：$\varphi=0$，不超前也不滞后；
- 当 $\omega>0$（正频率）：$\varphi$ 是负的，表示输出相位滞后；
- 当 $\omega=1$：$\varphi=-\arctan(1)=-45^\circ$；
- 当 $\omega=-1$：$\varphi=+45^\circ$；
- 当 $\omega\to+\infty$：$\varphi\to-90^\circ$；当 $\omega\to-\infty$：$\varphi\to+90^\circ$。

曲线关于原点对称：正频率在下面、负频率在上面，是个奇函数。

## 第五步：合起来看图

![[1797580961593.webp]]
- 最上面：时域波形，$t<0$ 是 0，$t\ge0$ 按 $e^{-t}$ 衰减；
- 中间（幅频）：中间最高是 1，往两边越掉越低；
- 最下面（相频）：穿过原点，正频率往下走（负相位），负频率往上走（正相位）。

最终三个公式背下来就行：

$$
X(\omega)=\frac{1}{1+j\omega},\qquad
|X(\omega)|=\frac{1}{\sqrt{1+\omega^2}},\qquad
\varphi(\omega)=-\arctan(\omega)
$$

