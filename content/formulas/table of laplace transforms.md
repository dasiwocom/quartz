---
title:
aliases:
description:
tags:
  - laplace-transform
cssclasses:
permalink:
---

| No. | Time function $f(t),\ t\ge0$ | Laplace transform $F(s)=\mathcal L{f(t)}$ |
| --- | ---------------------------- | ----------------------------------------- |
| 1   | Unit impulse $\delta(t)$     | $1$                                       |
| 2   | Unit step $u(t)$             | $\dfrac1s$                                |
| 3   | Ramp $t$                     | $\dfrac{1}{s^2}$                          |
| 4   | $t^n,\ n=1,2,3\dots$         | $\dfrac{n!}{s^{n+1}}$                     |
| 5   | Exponential $e^{-at}$        | $\dfrac{1}{s+a}$                          |
| 6   | $te^{-at}$                   | $\dfrac{1}{(s+a)^2}$                      |
| 7   | $\sin(at)$                   | $\dfrac{a}{s^2+a^2}$                      |
| 8   | $\cos(at)$                   | $\dfrac{s}{s^2+a^2}$                      |
| 9   | $e^{-at}\sin(bt)$            | $\dfrac{b}{(s+a)^2+b^2}$                  |
| 10  | $e^{-at}\cos(bt)$            | $\dfrac{s+a}{(s+a)^2+b^2}$                |

## Important properties

| Property          | $f(t)$                       | $F(s)$                       |
| ----------------- | ---------------------------- | ---------------------------- |
| Linearity         | $\alpha f_1(t)+\beta f_2(t)$ | $\alpha F_1(s)+\beta F_2(s)$ |
| First derivative  | $f'(t)$                      | $sF(s)-f(0^-)$               |
| Second derivative | $f''(t)$                     | $s^2F(s)-sf(0^-)-f'(0^-)$    |
| Time shift        | $f(t-T),u(t-T)$              | $e^{-sT}F(s)$                |
| Frequency shift   | $e^{-at}f(t)$                | $F(s+a)$                     |
