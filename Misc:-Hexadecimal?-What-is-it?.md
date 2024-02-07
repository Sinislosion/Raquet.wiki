# Misc: Hexadecimal? What is it?
## Warning: This page is unfinished, document not complete.
## Introduction
Raquet uses a lot of hex values internally, and we don't want any confusion with that, so we feel it's a good idea to include a small rundown on what hexadecimal is.<br><br>
## How to count in Hexadecimal
Essentially, Hexadecimal (or Hex for short) is a way to represent binary numbers, in a more human readable format. Hexadecimal is a base 16 counting system, as opposed to the usual base 10 that most people are used to.<br>
In base 10, we use the numbers: 
`0, 1, 2, 3, 4, 5, 6, 7, 8, 9`<br>
In base 16 (or hex) we use the numbers:
`0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F`<br>
This may seem weird, but it's important to note that:<br>
```
A = 10
B = 11
C = 12
D = 13
E = 14
F = 15
```
So really, when I say I have `0x0B cookies`, I just have `11 cookies`. With `0x` meaning this is a hex number, and the number of digits defining how many bits our number contains (more on that in the next section).
## Why Hex?
Hexadecimal notation is essentially an easier way to write binary numbers. In computing language, everything is stored in a binary format, so it can be useful to be able to write some of these exact values ourselves (specifically when it comes to bitwise or bitmasks, but those are more advanced uses).
### A comparison using 8 Bits
A bit is an array of bytes. A byte is just either a 1 or a 0. We read a binary bit's value from right to left, aka the least significant bit to the highest significant bit. Each bit is a power of 2, starting at 0 and going on until we reach the most significant bit. 
It can be hard to exactly describe, but let's take a look at a binary number, and compare its value with the equivilant hex number, and the base 10 number.
```
Binary:
0   0   0   0   0   0   0   0

Hex:
0x00

Decimal:
0
```
Let's make the number 96 in binary/hex!
```
Binary:
0   1   1   0   0   0   0   0

Hex:
0x60

Decimal:
96
```
Okay, so what happened here?<br>
Well, lets take a look at that binary number.
`0   1   1   0   0   0   0   0`