Geometry and Trigonometry
=========================

- [Trigonometric Functions](#56-64)
  - [Secondary value of arc sin x](#198)
  - [Secondary value of arc cos x](#199)
  - [Secondary value of arc tan x](#200-1)
  - [Cotangent](#200-2)
  - [Cosecant](#201-1)
  - [Secant](#201-2)
  - [Versine](#202-2)
  - [Coversine](#202-2)
  - [Haversine](#203-1)
  - [Arc cotangent](#203-2)
  - [Arc cosecant](#204-1)
  - [Arc secant](#204-2)


>Source: HP-45 Applications Book (HP 00045-90320 Rev. B Reorder 00045-66001,
Dec 1974)

---

<a name="198-204"></a>
Trigonometric Functions
=======================

Let  
p = principal value  
q = secondary value.

We set the calculator to DEG, RAD, or GRD mode, as desired.

<a name="198"></a>
Secondary value of arc sin x
----------------------------

_Example:_

x = -0.77, find secondary value of arc sin x.

_Answer:_

q = 230.35° = 4.02 radians = 255.95 grads.

LINE  | DATA  | OPERATIONS              | DISPLAY | REMARKS
----- | ----- | ----------------------- | ------- | --------------------
1     | x     |                         |         | If RAD mode, go to 4
&nbsp;|       |                         |         | If GRD mode, go to 6
2     |       | ![\+>] `ASIN`           | p       | 
3     |       | `1` `8` `0` `x<>y` `-`  | q       | Stop
&nbsp;|       |                         |         | 
4     |       | ![\+>] `ASIN`           | p       | 
5     |       | ![\<+] `π` `x<>y` `-`   | q       | Stop
&nbsp;|       |                         |         | 
6     |       | ![\+>] `ASIN`           | p       | 
7     |       | `2` `0` `0` `x<>y` `-`  | q       | 


<a name="199"></a>
Secondary value of arc cos x
----------------------------

_Example:_

x = 0.76, find secondary value of arc cos x.

_Answer:_

q = 319.46° = 5.58 radians = 354.96 grads.

LINE  | DATA  | OPERATIONS              | DISPLAY | REMARKS
----- | ----- | ----------------------- | ------- | --------------------
1     | x     |                         |         | If RAD mode, go to 4
&nbsp;|       |                         |         | If GRD mode, go to 6
2     |       | ![\+>] `ACOS`           | p       | 
3     |       | `3` `6` `0` `x<>y` `-`  | q       | Stop
&nbsp;|       |                         |         | 
4     |       | ![\+>] `ACOS`           | p       | 
5     |       | ![\<+] `π` `2` `×` `÷`  | q       | Stop
&nbsp;|       |                         |         | 
6     |       | ![\+>] `ACOS`           | p       | 
7     |       | `4` `0` `0` `x<>y` `-`  | q       | 


<a name="200-1"></a>
Secondary value of arc tan x
----------------------------

_Example:_

x = 2, find secondary value of arc tan x.

_Answer:_

q = 243.43° = 4.25 radians = 270.48 grads.

LINE  | DATA  | OPERATIONS      | DISPLAY | REMARKS
----- | ----- | --------------- | ------- | --------------------
1     | x     |                 |         | If RAD mode, go to 4
&nbsp;|       |                 |         | If GRD mode, go to 6
2     |       | ![\+>] `ATAN`   | p       | 
3     |       | `1` `8` `0` `+` | q       | Stop
&nbsp;|       |                 |         | 
4     |       | ![\+>] `ATAN`   | p       | 
5     |       | ![\<+] `π` `+`  | q       | Stop
&nbsp;|       |                 |         | 
6     |       | ![\+>] `ATAN`   | p       | 
7     |       | `2` `0` `0` `+` | q       | 


<a name="200-2"></a>
Cotangent
-----------------

_Formula:_

<div align="center">
cot x = <sup>1</sup>&frasl;<sub>tan x</sub>
</div>

_Example:_

x = 37

_Answer:_

cot x = 1.33 (in DEG mode) or  
-1.19 (in RAD mode) or  
1.52 (in GRD mode).

LINE  | DATA  | OPERATIONS  | DISPLAY | REMARKS
----- | ----- | ----------- | ------- | -------
1     | x     | `TAN` `1/x` |         |


<a name="201-1"></a>
Cosecant
--------

_Formula:_

<div align="center">
csc x = <sup>1</sup>&frasl;<sub>sin x</sub>
</div>

_Example:_

x = 30

_Answer:_

csc x = 2.00 (in DEG mode) or  
-1.01 (in RAD mode) or  
2.20 (in GRD mode).

LINE  | DATA  | OPERATIONS  | DISPLAY | REMARKS
----- | ----- | ----------- | ------- | -------
1     | x     | `SIN` `1/x` |         |


<a name="201-2"></a>
Secant
------

_Formula:_

<div align="center">
sec x = <sup>1</sup>&frasl;<sub>cos x</sub>
</div>

_Example:_

x = 45

_Answer:_

sec x = 1.41 (in DEG mode) or  
1.90 (in RAD mode) or  
1.32 (in GRD mode).

LINE  | DATA  | OPERATIONS  | DISPLAY | REMARKS
----- | ----- | ----------- | ------- | -------
1     | x     | `COS` `1/x` |         |


<a name="202-1"></a>
Versine
-------

_Formula:_

<div align="center">
vers x = 1 - cos x
</div>

_Example:_

x = 38

_Answer:_

vers x = 0.21 (in DEG mode) or  
0.04 (in RAD mode) or  
0.17 (in GRD mode).

LINE  | DATA  | OPERATIONS            | DISPLAY | REMARKS
----- | ----- | --------------------- | ------- | -------
1     | x     | `COS` `1` `x<>y` `-`  |         | 


<a name="202-2"></a>
Coversine
---------

_Formula:_

<div align="center">
covers x = 1 - sin x
</div>

_Example:_

x = 38

_Answer:_

covers x = 0.38 (in DEG mode) or  
0.70 (in RAD mode) or  
0.44 (in GRD mode).

LINE  | DATA  | OPERATIONS            | DISPLAY | REMARKS
----- | ----- | --------------------- | ------- | -------
1     | x     | `SIN` `1` `x<>y` `-`  |         | 


<a name="203-1"></a>
Haversine
---------

_Formula:_

<div align="center">
hav x = <sup>1</sup>&frasl;<sub>2</sub>&middot;(1 - cos x)
</div>

_Example:_

x = 42.3

_Answer:_

hay x = 0.13 (in DEG mode) or
0.56 (in RAD mode) or
0.11 (in GRD mode).

LINE  | DATA  | OPERATIONS                | DISPLAY | REMARKS
----- | ----- | ------------------------- | ------- | -------
1     | x     | `COS` `1` `x<>y` `-` `2`  |         | 
2     |       | `÷`                       |         | 


<a name="203-2"></a>
Arc cotangent
-------------

_Formula:_

<div align="center">
arccot x = arctan(<sup>1</sup>&frasl;<sub>x</sub>)
</div>

_Example:_

x = 0.35

_Answer:_

arccot x = 70.71° or 1.23 radians or 78.57 grads.

LINE  | DATA  | OPERATIONS          | DISPLAY | REMARKS
----- | ----- | ------------------- | ------- | -------
1     | x     | `1/x` ![\+>] `ATAN` |         | 


<a name="204-1"></a>
Arc cosecant
--------------------
_Formula:_

<div align="center">
arccsc x = arcsin(<sup>1</sup>&frasl;<sub>x</sub>)
</div>

_Example:_

x = 3.45

_Answer:_

arccsc x = 16.85° or 0.29 radians or 18.72 grads.

LINE  | DATA  | OPERATIONS          | DISPLAY | REMARKS
----- | ----- | ------------------- | ------- | -------
1     | x     | `1/x` ![\+>] `ASIN` |         | 


<a name="204-2"></a>
Arc secant
----------
_Formula:_

<div align="center">
arcsec x = arccos(<sup>1</sup>&frasl;<sub>x</sub>)
</div>

_Example:_

x = 1.1547

_Answer:_

arcsec x  = 30° or 0.52 radians or 33.33 grads.

LINE  | DATA  | OPERATIONS          | DISPLAY | REMARKS
----- | ----- | ------------------- | ------- | -------
1     | x     | `1/x` ![\+>] `ACOS` |         | 


[\<+]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/lsh.png
[\+>]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/rsh.png
