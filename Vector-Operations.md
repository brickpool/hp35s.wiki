Number Theory and Algebra
=========================

- [Vector Operations](#209-212)
  - [Vector addition](#209)
  - [Vector angles](#210)
  - [Vector cross product](#211)
  - [Vector dot product](#212)


>Source: HP-45 Applications Book (HP 00045-90320 Rev. B Reorder 00045-66001,
Dec 1974)  
>Source: HP 35s User's Guide HP part number F2215AA-90001  

---

<a name="209-212"></a>
Vector Operations
=================

<a name="209"></a>
Vector addition
---------------

_Note:_

The HP 35s cannot handle vectors with more than 3 dimensions.

Suppose vector V<sub>k</sub> (in 2-dimensional space) has magnitude
m<sub>k</sub> and direction &theta;<sub>k</sub> (k = 1,2, &hellip;, n). Find the
sum

<!-- https://www.codecogs.com/latex/eqneditor.php -->
![V = \sum_{k=1}^{n} V_{k} = x \vec{i} + y \vec{j}](https://latex.codecogs.com/gif.latex?V%20%3D%20%5Csum_%7Bk%3D1%7D%5E%7Bn%7D%20V_%7Bk%7D%20%3D%20x%20%5Cvec%7Bi%7D%20&plus;%20y%20%5Cvec%7Bj%7D)

_Example:_

m<sub>k</sub> | &theta;<sub>k</sub>
:-----------: | :-----------------:
2             | 30°
6.2           | -45°
7.6           | 125°
10.7          | 232°

_Answer:_

V = -4.83i&#8407; - 5.59j&#8407;

LINE  | DATA                    | OPERATIONS                      | DISPLAY           | REMARKS
----- | ----------------------- | ------------------------------- | ----------------- | ------------------------------------
1     |                         | ![\<+] `DISPLAY` ![\<+] `9'xiy` |                   | Display Mode x+&iscr;y
**2** | **m<sub>k</sub>**       | ![\+>] ![\Gh]                   |                   | **Perform 2-3 for k=1,2,&hellip;,n**
**3** | **&theta;<sub>k</sub>** | `+`                             | **V<sub>k</sub>** | **displayed as x+&iscr;y**


<a name="210"></a>
Vector angles
-------------

Suppose

<div align="center">
x&#8407; = (x<sub>1</sub>, x<sub>2</sub>, x<sub>3</sub>)<br />
y&#8407; = (y<sub>1</sub>, y<sub>2</sub>, y<sub>3</sub>)
</div>

then the angle between these two vecors is

<div align="center">
&theta; = arccos [ ( x&#8407; &middot; y&#8407; ) &divide; ( | x&#8407; || y&#8407; | ) ] =
arccos [ (x<sub>1</sub>y<sub>1</sub> + x<sub>2</sub>y<sub>2</sub> + x<sub>3</sub>y<sub>3</sub>) &divide;
( &radic;(x<sub>1</sub><sup>2</sup>+x<sub>2</sub><sup>2</sup>+x<sub>3</sub><sup>2</sup>)
&radic;(y<sub>1</sub><sup>2</sup>+y<sub>2</sub><sup>2</sup>+y<sub>3</sub><sup>2</sup>) ) ]
</div>

_Example:_

Find the angle between

<div align="center">
x&#8407; = (5, -6.2, -7),<br />
y&#8407; = (3.15, 2.22, -0.3)
</div>

_Answer:_

&theta;= 84.28 degrees = 1.47 radians = 93.64 grads.

LINE  | DATA  | OPERATIONS                    | DISPLAY | REMARKS
----- | ----- | ----------------------------- | ------- | ------------------------------------
1     | x     | `ENTER`                       |         | 
2     | y     | `ENTER` `ENTER` `1` `×` `R↓`  |         | Copy y and x into Z and T
3     |       | `×`                           | xy      | Dot product of x&#8407; and y&#8407;
4     |       | `x<>y` ![\+>] `ABS`           | Mag     | Absolute value of x&#8407;
5     |       | `÷` `x<>y` ![\+>] `ABS`       | Mag     | Absolute value of y&#8407;
6     |       | `÷` ![\+>] `ACOS`             | Ang     | Angle &theta;

```assembly
; XEQ \Gh ENTER
LBL G
  ABS
  CLx
  eqn 'ACOS(LASTx*REGY/ABS(LASTx)/ABS(REGY))'
RTN
```

<a name="211"></a>
Vector cross product
--------------------

_Formula:_

If x&#8407; = (x<sub>1</sub>, x<sub>2</sub>, x<sub>3</sub>) and y&#8407; =
(y<sub>1</sub>, y<sub>2</sub>, y<sub>3</sub>) are two vectors, then cross
product z&#8407; is also a vector.

z&#8407; = x&#8407; &#10799; y&#8407;  
= (x<sub>2</sub>y<sub>3</sub> - x<sub>3</sub>y<sub>2</sub>,
x<sub>3</sub>y<sub>1</sub> - x<sub>1</sub>y<sub>3</sub>,
x<sub>a</sub>y<sub>2</sub> - x<sub>2</sub>y<sub>1</sub>)  
= (z<sub>1</sub>, z<sub>2</sub>, z<sub>3</sub>)

_Example:_

If  
<div align="center">
x&#8407; = (2.34, 5,17, 7.43),<br />
y&#8407; = (0.072, 0.231, 0.409)
</div>

Find x&#8407; &#10799; y&#8407;

_Answer:_

x&#8407; &#10799; y&#8407; = (0.40, -0.42, 0.17)

LINE  | DATA          | OPERATIONS                  | DISPLAY       | REMARKS
----- | ------------- | --------------------------- | ------------- | -------
1     | x<sub>2</sub> | ![\+>] `STO` `B`            |               | 
2     | y<sub>3</sub> | ![\+>] `STO` `Y` `×`        |               | 
3     | x<sub>3</sub> | ![\+>] `STO` `X`            |               | 
4     | y<sub>2</sub> | ![\+>] `STO` `D` `×` `-`    | z<sub>1</sub> | 
5     | y<sub>1</sub> | ![\+>] `STO` `C` `RCL` `×`  |               | 
6     |               | `X`                         |               | 
7     | x<sub>1</sub> | ![\+>] `STO` `A` `RCL` `×`  |               | 
8     |               | `Y` `-`                     | z<sub>2</sub> | 
9     |               | `RCL` `A` `RCL` `×` `D`     |               | 
10    |               | `RCL` `B` `RCL` `×` `C`     |               | 
11    |               | `-`                         | z<sub>3</sub> | 

```assembly
; XEQ 1 ENTER
LBL X
  ABS
  CLx
  eqn 'LASTx*[1,0,0]\|>C'
  CLx
  eqn 'LASTx*[0,1,0]\|>D'
  CLx
  eqn 'LASTx*[0,0,1]\|>Y'
  CLx
  eqn 'REGY*[1,0,0]\|>A'
  CLx
  eqn 'REGY*[0,1,0]\|>B'
  CLx
  eqn 'REGY*[0,0,1]\|>X'
  CLx
  eqn '[B*Y-X*D,X*C-A*Y,A*D-B*C]'
RTN
```


<a name="212"></a>
Vector dot product
------------------

_Note:_

The HP 35s cannot handle vectors with more than 3 dimensions.

_Formulas:_

Given two vectors x&#8407; , y&#8407; an n-dimensional vector space

<div align="center">
x&#8407; = (x<sub>1</sub>, x<sub>2</sub>, &hellip;, x<sub>n</sub>)<br />
y&#8407; = (y<sub>1</sub>, y<sub>2</sub>, &hellip;, y<sub>n</sub>)
</div>

the dot product is

<div align="center">
x&#8407; &middot; y&#8407; = x<sub>1</sub>y<sub>1</sub> +
x<sub>2</sub>y<sub>2</sub> + &hellip; + x<sub>n</sub>y<sub>n</sub>
</div>

_Example:_

If  
<div align="center">
x&#8407; = (2.34, 5.17, 7.43, 9.11, 11.41),<br />
y&#8407; = (0.072, 0.231, 0.409, 0.703, 0.891)
</div>

then x&#8407; &middot; y&#8407; = 20.97

LINE  | DATA              | OPERATIONS            | DISPLAY | REMARKS
----- | ----------------- | --------------------- | ------- | ------------------------------------
1     |                   | ![\+>] `CLEAR` `4'Σ`  |         |
**2** | **y<sub>i</sub>** | `ENTER`               |         | **Perform 2-3 for i=1,2,&hellip;,n**
**3** | **x<sub>i</sub>** | `Σ+`                  | **i**   |
4     |                   | ![\+>] `SUMS` `6'Σxy` |         |


[\Gh]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/theta.png
[\<+]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/lsh.png
[\+>]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/rsh.png
