---
title:
aliases:
description:
tags:
  - lcd1602
  - 51mcu
cssclasses:
permalink:
---
When learning to use the LCD1602 display with the 51mcu from jiangxie，many beginners run into this problem: the code looks correct, complies without errors, but after being flashed to the chip, the screen onlys shows a single row of solid blocks, or just lights up with no text at all.![[1797600336766.webp]]
The LCD1602 screen has sixteen character positions. For a character to appear at each position, a specific driving voltage is required. This voltage controls how dark or light the characters look, which is known as contrast. Contrast is not fixed; it is determined by the voltage on pin 3 of the screen, the VO pin. On the Puzhong development board, this voltage is adjusted using a small white potentiometer[^potentiometer], which you can think of as a manually adjustable resistor[^resistor].![[1797600356397.webp]]
Using a tool to turn the potentiometer clockwise or counterclockwise several times, and you will see the white characters gradually become clear.
![[1797600376945.webp]]

[^potentiometer]:电位器
[^resistor]:电阻器