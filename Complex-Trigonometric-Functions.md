Geometry and Trigonometry
=========================

- [Complex Trigonometric Functions](#56-64)
  - [Complex sine](#56-1)
  - [Complex cosine](#56-2)
  - [Complex tangent](#57-1)
  - [Complex cotangent](#57-2)
  - [Complex cosecant](#58-1)
  - [Complex secant](#58-2)
  - [Complex arc sine](#59)
  - [Complex arc cosine](#60)
  - [Complex arc tangent](#61)
  - [Complex arc cotangent](#62)
  - [Complex arc cosecant](#63)
  - [Complex arc secant](#64)


>Source: HP-45 Applications Book (HP 00045-90320 Rev. B Reorder 00045-66001,
Dec 1974)
>Source: [Wikipedia, Inverse trigonometric functions](https://en.wikipedia.org/wiki/Inverse_trigonometric_functions#Logarithmic_forms)

---

<a name="56-64"></a>
Complex Trigonometric Functions
===============================

_Note:_

In this section, _x_ and _z_ are complex numbers (with _x_ = a+&iscr;b and _z_ =
u+&iscr;v).

<a name="56-1"></a>
Complex sine
------------

_Formula:_

sin(a+&iscr;b) = sin a cosh b + &iscr; cos a sinh b = u+&iscr;v

_Example:_

sin(2+3&iscr;) = 9.15 - 4.17&iscr;

LINE  | DATA  | OPERATIONS  | DISPLAY   | REMARKS
----- | ----- | ----------- | --------- | -------
1     | a     | ![\im]      |           |
2     | b     | `SIN`       | u+&iscr;v |


<a name="56-2"></a>
Complex cosine
--------------

_Formula:_

cos(a+&iscr;b) = cos a cosh b + &iscr; sin a sinh b = u+&iscr;v

_Example:_

cos(2+3&iscr;) = -4.19 - 9.11&iscr;

LINE  | DATA  | OPERATIONS  | DISPLAY   | REMARKS
----- | ----- | ----------- | --------- | -------
1     | a     | ![\im]      |           |
2     | b     | `COS`       | u+&iscr;v |


<a name="57-1"></a>
Complex tangent
---------------

_Formula:_

tan(a+&iscr;b) = (sin 2a + &iscr; sinh 2b) &div; (cos 2a + &iscr; cosh 2b) =
u+&iscr;v

_Example:_

tan(2+3&iscr;) = -0.004 + 1.003&iscr;

(Press ![\<+] ![\.<] `1'FIX` `4` to see the answeres.)

LINE  | DATA  | OPERATIONS  | DISPLAY   | REMARKS
----- | ----- | ----------- | --------- | -------
1     | a     | ![\im]      |           |
2     | b     | `TAN`       | u+&iscr;v |


<a name="57-2"></a>
Complex cotangent
-----------------

_Formula:_

cot(a+&iscr;b) = (sin 2a - &iscr; sinh 2b) &div; (cosh 2b - &iscr; cos 2a) =
u+&iscr;v

_Example:_

cot(2+3&iscr;) = -0.004 - 0.997&iscr;

LINE  | DATA  | OPERATIONS  | DISPLAY   | REMARKS
----- | ----- | ----------- | --------- | -------
1     | a     | ![\im]      |           |
2     | b     | `TAN` `1/x` | u+&iscr;v |


<a name="58-1"></a>
Complex cosecant
----------------

_Formula:_

csc(a+&iscr;b) = <sup>1</sup>&frasl;<sub>sin(a+&iscr;b)</sub> = u+&iscr;v

_Example:_

csc(2+3&iscr;) = 0.09 + 0.04&iscr;

LINE  | DATA  | OPERATIONS  | DISPLAY   | REMARKS
----- | ----- | ----------- | --------- | -------
1     | a     | ![\im]      |           |
2     | b     | `SIN` `1/x` | u+&iscr;v |


<a name="58-2"></a>
Complex secant
--------------

_Formula:_

sec(a+&iscr;b) = <sup>1</sup>&frasl;<sub>cos(a+&iscr;b)</sub> = u+&iscr;v

_Example:_

sec(2+3&iscr;) = -0.04 + 0.09&iscr;

LINE  | DATA  | OPERATIONS  | DISPLAY   | REMARKS
----- | ----- | ----------- | --------- | -------
1     | a     | ![\im]      |           |
2     | b     | `COS` `1/x` | u+&iscr;v |


<a name="59"></a>
Complex arc sine
----------------

_Formula:_

arcsin(_x_) = -&iscr;&middot;ln[&iscr;_x_ + &radic;(1 - _x_<sup>2</sup>)] = _z_

_Example:_

arcsin(5+8&iscr;) = 0.56 + 2.94&iscr;

LINE  | DATA  | OPERATIONS                    | DISPLAY | REMARKS
----- | ----- | ----------------------------- | ------- | -------
1     | _x_   | `ENTER` `ENTER` `×` `+/-` `1` |         |
2     |       | `+` `2` `1/x` `y˟` `x<>y`     |         |
3     |       | ![\im] `×` `+` ![\+>] `LN`    |         | 
4     |       | ![\im] `×` `+/-`              | _z_     | 

>Source: Bart (UK) ([154843](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv019.cgi?read=154843))

<a name="60"></a>
Complex arc cosine
------------------

_Formula:_

arccos(_x_) = -&iscr;&middot;ln[_x_ + &radic;(_x_<sup>2</sup> - 1)] = _z_

_Example:_

arccos(5+8&iscr;) = 1.01 - 2.94&iscr;

LINE  | DATA  | OPERATIONS                  | DISPLAY | REMARKS
----- | ----- | --------------------------- | ------- | -------
1     | _x_   | `ENTER` `ENTER` `×` `1` `-` |         |
2     |       | `2` `1/x` `y˟` `+` ![\+>]   |         |
3     |       | `LN` ![\im] `×` `+/-`       | _z_     | 


<a name="61"></a>
Complex arc tangent
-------------------

_Formula:_

arctan(_x_) = <sup>&iscr;</sup>&frasl;<sub>2</sub>&middot;ln[(&iscr; + _x_) &div; (&iscr; - _x_)] = _z_

_Example:_

arctan(5+8&iscr;) = 1.51 + 0.09&iscr;

LINE  | DATA  | OPERATIONS                        | DISPLAY | REMARKS
----- | ----- | --------------------------------- | ------- | -------
1     | _x_   | `ENTER` `ENTER` ![\im] `+` `x<>y` |         |
2     |       | ![\im] `x<>y` `-` `÷` ![\+>]      |         |
3     |       | `LN` ![\im] `×` `2` `÷`           | _z_     | 


<a name="62"></a>
Complex arc cotangent
---------------------

_Formula:_

arccot(_x_) = <sup>&iscr;</sup>&frasl;<sub>2</sub>&middot;ln[(_x_ - &iscr;) &div; (_x_ + &iscr;)] = _z_

_Example:_

arccot(5+8&iscr;) = 0.06 - 0.09&iscr;

LINE  | DATA  | OPERATIONS                        | DISPLAY | REMARKS
----- | ----- | --------------------------------- | ------- | -------
1     | _x_   | `ENTER` `ENTER` ![\im] `-` `x<>y` |         |
2     |       | ![\im] `+` `÷` ![\+>] `LN`        |         |
3     |       | ![\im] `×` `2` `÷`                | _z_     | 


<a name="63"></a>
Complex arc cosecant
--------------------
_Formula:_

arccsc(_x_) = arcsin(<sup>1</sup>&frasl;<sub>_x_</sub>) = _z_

_Example:_

arccsc(5+8&iscr;) = 0.06 - 0.09&iscr;

LINE  | DATA  | OPERATIONS                      | DISPLAY | REMARKS
----- | ----- | ------------------------------- | ------- | -------
1     | _x_   | `1/x` `ENTER` `ENTER` `×` `+/-` |         |
2     |       | `1` `+` `2` `1/x` `y˟`          |         |
3     |       | `x<>y` ![\im] `×` `+` ![\+>]    |         | 
4     |       | `LN` ![\im] `×` `+/-`           | _z_     | 


<a name="64"></a>
Complex arc secant
------------------
_Formula:_

arcsec(_x_) = arccos(<sup>1</sup>&frasl;<sub>_x_</sub>) = _z_

_Example:_

arcsec(5+8&iscr;) = 1.51 + 0.09&iscr;

LINE  | DATA  | OPERATIONS                    | DISPLAY | REMARKS
----- | ----- | ----------------------------- | ------- | -------
1     | _x_   | `1/x` `ENTER` `ENTER` `×` `1` |         |
2     |       | `-` `2` `1/x` `y˟` `+`        |         |
3     |       | ![\+>] `LN` ![\im] `×` `+/-`  | _z_     | 


[\.<]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/left.png
[\im]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/iscr.png
[\<+]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/lsh.png
[\+>]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/rsh.png
