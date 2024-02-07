# Misc: Hexadecimal? What is it?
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