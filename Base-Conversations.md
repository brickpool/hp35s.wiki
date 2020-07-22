Number Theory and Algebra
=========================

- [Base Conversations](#21-25)
  - [Decimal integer to any base](#21)
  - [Integer without exponent in base b to decimal](#23)
  - Integer with exponent in base b to decimal
  - Fractional decimal number to base b
  - Fractional number in base b to decimal


>Source: HP-45 Applications Book (HP 00045-90320 Rev. B Reorder 00045-66001,
Dec 1974)

---

<a name="21-25"></a>
Base Conversations
==================

_Note:_  
Base conversation algorithms are given for positive values only. To convert a
negative number, change sign, convert, and change sign result.

<a name="21"></a>
Decimal integer to integer in any base
--------------------------------------

<div align="center">
I<sub>10</sub> &rarr; J<sub>b</sub>
</div>

In the following key sequence, f+1 is the number of digits in J<sub>b</sub>.  
d<sub>i</sub> (i=1, &hellip;, f+1) represents the i<sup>th</sup> digit in
J<sub>b</sub>, counting from left to right, i.e.

<div align="center">
J<sub>b</sub> = (d<sub>1</sub>d<sub>2</sub> --- d<sub>f+1</sub>)<sub>b</sub>
</div>

For large numbers, J<sub>b</sub> = (d<sub>1</sub>&middot;d<sub>2</sub> ---
d<sub>f+1</sub>)<sub>b</sub> * b<sup>f</sup>, see example 3.

LINE  | DATA              | OPERATIONS                        | DISPLAY             | REMARKS
----- | ----------------- | --------------------------------- | ------------------- | ---------------------------------------------
1     | b                 | `ENTER` `ENTER`                   |                     |
2     | I                 | ![\+>] `STO` `A` ![\+>] `LN`      |                     |
3     |                   | `x<>y` `LN` `÷`                   | D                   |
4     |                   | ![\<+] `INTG` `6'IP`              | f                   | Let f be the largest
&nbsp;|                   |                                   |                     | integer &les; D
5     |                   | `x<>y` `ENTER` `ENTER` `RCL` `A`  |                     |
6     |                   | `R↓` `R↓` `x<>y` `y˟` `÷`         | E<sub>1</sub>       | d<sub>i</sub> = integer part of E<sub>i</sub>
&nbsp;|                   |                                   |                     | (i=1, &hellip;, f)
7     | d<sub>1</sub>     | `-` `×`                           | E<sub>2</sub>       | 
**8** | **d<sub>i</sub>** | `-` `×`                           | **E<sub>i+1</sub>** | **Perform 8 for i=2, &hellip;, f**
9     |                   | ![\<+] `DISPLAY` `4'ALL`          | E<sub>f+1</sub>     |


_Example 1:_
Convert 1206 to hexadecimal (base 16).  
(The hexadecimal digits are 0,1,2,3,4,5,6,7,8,9,A,B,C,D,E,F)

_Answer:_
1206<sub>10</sub> = 4B6<sub>16</sub> (f = 2)

LINE  | DATA  | OPERATIONS              | DISPLAY | REMARKS
----- | ----- | ----------------------- | ------- | ----------------
1     |       | ![\+>] `BASE` `2'HEX`   |         | hexadecimal mode
2     | 1206  | `1` `2` `0` `6` `ENTER` | 4B6h    |


_Example 2:_
Convert 513 to octal (base 8).

_Answer:_
513<sub>10</sub> = 1001<sub>8</sub>

LINE  | DATA  | OPERATIONS              | DISPLAY | REMARKS
----- | ----- | ----------------------- | ------- | ----------
1     |       | ![\+>] `BASE` `3'OCT`   |         | octal mode
2     | 513   | `1` `2` `0` `6` `ENTER` | 1001o   |


_Example 3:_
Convert 6.023 &times; 10<sup>23</sup> to octal.

_Answer:_
6.023 &times; 10<sup>23</sup> = 1.7743<sub>8</sub> &times; 8<sup>26</sup>

_Note:_
If we consider 6.023 &times; 10<sup>23</sup> to be a scientific mesurement good
only to 4 significant digits, it is meaningless for the octal representation to
contain more than 5 significant digits. Therefore, we stop before the loop is
completed.

LINE  | DATA  | OPERATIONS                        | DISPLAY | REMARKS
----- | ----- | --------------------------------- | ------- | --------------------------------
1     | 8     | `ENTER` `ENTER` `6` `.` `0`       |         |
2     |       | `2` `3` `E` `2` `3`               |         |
3     |       | ![\+>] `STO` `A` ![\+>] `LN`      |         |
4     |       | `x<>y` ![\+>] `LN` `÷`            | 26.33   | 
5     |       | ![\<+] `INTG` `6'IP`              | 26      | f=26 (Note: this gives
&nbsp;|       |                                   |         | the exponent in base 8)
6     |       | `x<>y` `ENTER` `ENTER` `RCL` `A`  |         |
7     |       | `R↓` `R↓` `x<>y` `y˟` `÷`         | 1.99    | d<sub>1</sub>=1
8     | 1     | `-` `×`                           | 7.94    | d<sub>2</sub>=7
9     | 7     | `-` `×`                           | 7.54    | d<sub>3</sub>=7
10    | 7     | `-` `×`                           | 4.34    | d<sub>4</sub>=4
11    | 4     | `-` `×`                           | 2.69    | d<sub>5</sub>=5 (rounded), stop


<a name="23"></a>
Integer without exponent in base b to decimal
---------------------------------------------

<div align="center">
(d<sub>1</sub>d<sub>2</sub> --- d<sub>n-1</sub>d<sub>n</sub>)<sub>b</sub> &rarr;
I<sub>10</sub>
</div>

LINE  | DATA              | OPERATIONS              | DISPLAY | REMARKS
----- | ----------------- | ----------------------- | ------- | ------------------------------------
1     | b                 | `ENTER` `ENTER` `ENTER` |         |
2     | d<sub>1</sub>     | `×`                     |         |
**3** | **d<sub>i</sub>** | `+` `×`                 |         | **Perform 3 for i=2, &hellip;, n-1**
4     | d<sub>n</sub>     | `×`                     |         |


_Examples:_
1. 730020461<sub>8</sub> = 123740465<sub>10</sub>
2. 7D0F<sub>16</sub> = 32015<sub>10</sub>
(A = `SIN`, B = `COS`, C = `TAN`, D = `√x`, E = `y˟`, F = `1/x` input in
hexadecimal mode)

LINE  | DATA        | OPERATIONS              | DISPLAY     | REMARKS
----- | ----------- | ----------------------- | ----------- | -----------
1     |             | ![\+>] `BASE` `3'OCT`   |             | octal input
2     | 730020461o  | `7` `3` `0` `0` `2`     |             |
&nbsp;|             | `0` `4` `6` `1` ![\+>]  |             |
&nbsp;|             | `BASE` `7'o`            | 730020461o  |
3     |             | ![\+>] `BASE` `1'DEC`   |             | decimal mode


LINE  | DATA        | OPERATIONS                  | DISPLAY | REMARKS
----- | ----------- | --------------------------- | ------- | -----------------
1     |             | ![\+>] `BASE` `2'HEX`       |         | hexadecimal input
2     | 7D0Fh       | `7` `SIN` `0` `1/x` ![\+>]  |         |
&nbsp;|             | `BASE` `6'h`                | 7D0Fh   |
3     |             | ![\+>] `BASE` `1'DEC`       | 32015   | decimal mode


[\<+]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/lsh.png
[\+>]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/rsh.png
