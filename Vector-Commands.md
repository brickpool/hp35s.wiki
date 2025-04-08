Number Theory and Algebra
=========================

- [Vector Commands](#1)
  - [Absolute value of the vector](#2)
  - [Building a two-dimensional vector](#3)
  - [Building a three-dimensional vector](#4)
  - [Decomposing a two-dimensional vector](#5)
  - [Decomposing a three-dimensional vector](#6)

>Source: HP 35s User's Guide HP part number F2215AA-90001  
>Source: HP 49g+ Advanced User's Reference Manual HP part number F2228-90010

---

<a name="1"></a>
Vector Commands
===============

A vector is an array of 2 or 3 elements arranged into a column. Examples are
shown below:

v<sub>2</sub> = [a,b] = [1.5,-2.2]  
v<sub>3</sub> = [a,b,x] = [-1,3,6]

<a name="2"></a>
Absolute value of the vector
----------------------------

_Note:_

The HP 35s cannot handle vectors with more than 3 dimensions.

For a vector

<div align="center">
x&#8407; = (x<sub>1</sub>, x<sub>2</sub>, &hellip;, x<sub>n</sub>)
</div>

the magnitude is defined as

<div align="center">
| x&#8407; | = &radic;( x<sub>1</sub><sup>2</sup> +
x<sub>2</sub><sup>2</sup> + &hellip; + x<sub>n</sub><sup>2</sup> )
</div>


_Example:_

Absolute value of vector [1,-2,6] = 6.40

LINE  | DATA              | OPERATIONS                | DISPLAY | REMARKS
----- | ----------------- | ------------------------- | ------- | ------------------------------------
1     |                   | ![\+>] `CLEAR` `4'Σ`      |         |
**2** | **x<sub>i</sub>** | `Σ+`                      | **i**   | **Perform 2-3 for i=1,2,&hellip;,n**
3     |                   | ![\+>] `SUMS` `4'Σx²` `x` |         |


<a name="3"></a>
Building a two-dimensional vector
---------------------------------

Build a vector with the values of Register X and Y (`→V2`).

_Example:_

-2, -6 = [-6.00,-2.00]

LINE  | DATA  | OPERATIONS                      | DISPLAY       | REMARKS
----- | ----- | ------------------------------- | ------------- | ----------------
1     | b     | `ENTER`                         |               | 
2     | a     | `MODE` `4'ALG` ![\+>] `[]` `R↓` |               | set ALG mode
3     |       | `1'X` ![\<+] `,` `R↓` `2'Y`     |               | 
4     |       | `MODE` `5'RPN`                  | v<sub>2</sub> | back to RPN mode

```assembly
; XEQ 3 ENTER
LBL Z
  ABS
  CLx
  eqn '[LASTx,REGY]'
RTN
```


<a name="4"></a>
Building a three-dimensional vector
-----------------------------------

Build a vector with the values of Register X, Y and Z (`→V3`).

_Example:_

2, 6, 8 = [8.00,6.00,2.00]

LINE  | DATA  | OPERATIONS                      | DISPLAY       | REMARKS
----- | ----- | ------------------------------- | ------------- | ----------------
1     | x     | `ENTER`                         |               | 
2     | b     | `ENTER`                         |               | 
3     | a     | `MODE` `4'ALG` ![\+>] `[]` `R↓` |               | set ALG mode
4     |       | `1'X` ![\<+] `,` `R↓` `2'Y`     |               | 
5     |       | ![\<+] `,` `R↓` `3'Z`           |               | 
6     |       | `MODE` `5'RPN`                  | v<sub>3</sub> | back to RPN mode

```assembly
; XEQ 4 ENTER
LBL U
  ABS
  CLx
  eqn '[LASTx,REGY,REGZ]'
RTN
```


<a name="5"></a>
Decomposing a two-dimensional vector
------------------------------------

Decompose a two-dimensional vector into its elements or components (`V→`).

_Example:_

[2,3] = 3.00, 2.00

LINE  | DATA          | OPERATIONS                      | DISPLAY | REMARKS
----- | ------------- | ------------------------------- | ------- | -------
1     | v<sub>2</sub> | `ENTER` ![\+>] `[]` `0` ![\<+]  |         | 
2     |               | `,` `1` `×`                     | b       | 
3     |               | `x<>y` ![\+>] `[]` `1` ![\<+]   |         | 
4     |               | `,` `0` `×`                     | a       | 

```assembly
; XEQ 5 ENTER
LBL V
  ABS
  CLx
  eqn 'LASTx*[0,1]'
  eqn 'LASTx*[1,0]'
RTN
```


<a name="6"></a>
Decomposing a three-dimensional vector
--------------------------------------

Decompose a three-dimensional vector into its elements or components (`V→`).

_Example:_

[1,-5,2] = 2.00, -5.00, 1.00

LINE  | DATA          | OPERATIONS                      | DISPLAY | REMARKS
----- | ------------- | ------------------------------- | ------- | -------
1     | v<sub>3</sub> | ![\+>] `[]` `0` ![\<+] `,`      |         | 
2     |               | `0` ![\<+] `,` `1` `x<>y`       |         | 
3     |               | `×`                             | x       | 
4     |               | ![\+>] `LASTx` ![\+>] `[]` `0`  |         | 
5     |               | ![\<+] `,` `1` ![\<+] `,`       |         | 
6     |               | `0` `x<>y` `×`                  | b       | 
7     |               | ![\+>] `LASTx` ![\+>] `[]` `1`  |         | 
8     |               | ![\<+] `,` `0` ![\<+] `,`       |         | 
9     |               | `0` `×`                         | a       | 

```assembly
; XEQ 6 ENTER
LBL W
  ABS
  CLx
  eqn 'LASTx*[0,0,1]'
  eqn 'LASTx*[0,1,0]'
  eqn 'LASTx*[1,0,0]'
RTN
```

[\<+]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/lsh.png
[\+>]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/rsh.png
