Geometry and Trigonometry
=========================

- [Complex Hyperbolic Functions](#38-46)
  - [Complex hyperbolic sine](#39-1)
  - [Complex hyperbolic cosine](#39-2)
  - [Complex hyperbolic tangent](#40-1)
  - [Complex hyperbolic cotangent](#40-2)
  - [Complex hyperbolic cosecant](#41-1)
  - [Complex hyperbolic secant](#41-2)
  - [Complex inverse hyperbolic sine](#42-1)
  - [Complex inverse hyperbolic cosine](#42-2)
  - [Complex inverse hyperbolic tangent](#43)
  - [Complex inverse hyperbolic cotangent](#44-1)
  - [Complex inverse hyperbolic cosecant](#44-2)
  - [Complex inverse hyperbolic secant](#46)


>Source: HP-45 Applications Book (HP 00045-90320 Rev. B Reorder 00045-66001,
Dec 1974)

---

<a name="38-46"></a>
Complex Hyperbolic Functions
============================

_Note:_

In this section, _x_ and _z_ are complex numbers (with _x_ = a+&iscr;b and _z_ = u+&iscr;v).


<a name="39-1"></a>
Complex hyperbolic sine
-----------------------

_Formula:_

sinh(_x_) = <sup>1</sup>&frasl;<sub>2</sub>&middot;(e<sup>_x_</sup> - e<sup>-_x_</sup>) = _z_

_Example:_

sinh(3+2&iscr;) = -4.17 - 9.15&iscr;

LINE  | DATA    | OPERATIONS                        | DISPLAY | REMARKS
----- | ------- | --------------------------------- | ------- | -------
1     | _x_     | `ENTER` ![\+>] `e˟` `x<>y` `+/-`  |         | 
2     |         | ![\+>] `e˟` `-` `2` `÷`           | _z_     |


<a name="39-2"></a>
Complex hyperbolic cosine
-------------------------

_Formula:_

cosh(_x_) = <sup>1</sup>&frasl;<sub>2</sub>&middot;(e<sup>_x_</sup> - e<sup>-_x_</sup>) = _z_

_Example:_

cosh(1+2&iscr;) = -0.64 + 1.07&iscr;

LINE  | DATA  | OPERATIONS                        | DISPLAY | REMARKS
----- | ----- | --------------------------------- | ------- | -------
1     | _x_   | `ENTER` ![\+>] `e˟` `x<>y` `+/-`  |         | 
2     |       | ![\+>] `e˟` `+` `2` `÷`           | _z_     |


<a name="40-1"></a>
Complex hyperbolic tangent
--------------------------

_Formula:_

tanh(_x_) = (e<sup>2&middot;_x_</sup> - 1) &div; (e<sup>2&middot;_x_</sup> + 1) = _z_

_Example:_

tanh(1+2&iscr;) = 1.17 - 0.24&iscr;

LINE  | DATA  | OPERATIONS                  | DISPLAY | REMARKS
----- | ----- | --------------------------- | ------- | -------
1     | _x_   | `2` `×` ![\+>] `e˟` `1`     |         | 
2     |       | `-` `ENTER` `ENTER` `2` `+` |         |
3     |       | `÷`                         | _z_     |


<a name="40-2"></a>
Complex hyperbolic cotangent
----------------------------

_Formula:_

coth(_x_) = (e<sup>2&middot;_x_</sup> + 1) &div; (e<sup>2&middot;_x_</sup> - 1) = _z_

_Example:_

coth(1+2&iscr;) = 0.82 + 0.17&iscr;

LINE  | DATA  | OPERATIONS                  | DISPLAY | REMARKS
----- | ----- | --------------------------- | ------- | -------
1     | _x_   | `2` `×` ![\+>] `e˟` `1`     |         | 
2     |       | `+` `ENTER` `ENTER` `2` `-` |         |
3     |       | `÷`                         | _z_     |


<a name="41-1"></a>
Complex hyperbolic cosecant
---------------------------

_Formula:_

csch(_x_) = 2 &div; (e<sup>_x_</sup> - e<sup>-_x_</sup>) = _z_

_Example:_

csch(1+2&iscr;) = -0.22 - 0.64&iscr;

LINE  | DATA  | OPERATIONS                        | DISPLAY | REMARKS
----- | ----- | --------------------------------- | ------- | -------
1     | _x_   | ![\+>] `e˟` ![\+>] `LASTx` `+/-`  |         | 
2     |       | ![\+>] `e˟` `-` `2` `x<>y`        |         |
3     |       | `÷`                               | _z_     |


<a name="41-2"></a>
Complex hyperbolic secant
-------------------------

_Formula:_

sech(_x_) = 2 &div; (e<sup>_x_</sup> + e<sup>-_x_</sup>) = _z_

_Example:_

sech(1+2&iscr;) = -0.41 - 0.69&iscr;

LINE  | DATA  | OPERATIONS                        | DISPLAY | REMARKS
----- | ----- | --------------------------------- | ------- | -------
1     | _x_   | ![\+>] `e˟` ![\+>] `LASTx` `+/-`  |         | 
2     |       | ![\+>] `e˟` `+` `2` `x<>y`        |         |
3     |       | `÷`                               | _z_     |


<a name="42-1"></a>
Complex inverse hyperbolic sine
-------------------------------

_Formula:_

arsinh(_x_) = ln(_x_ + (_x_<sup>2</sup> + 1)<sup><sup>1</sup>&frasl;<sub>2</sub></sup>) = _z_

_Example:_

arsinh(8+5&iscr;) = 2.94 - 0.56&iscr;

LINE  | DATA  | OPERATIONS                  | DISPLAY | REMARKS
----- | ----- | --------------------------- | ------- | -------
1     | _x_   | `ENTER` `ENTER` `×` `1` `+` |         |
2     |       | `2` `1/x` `y˟` `+` ![\+>]   |         |
3     |       | `ln`                        | _z_     | 


<a name="42-2"></a>
Complex inverse hyperbolic cosine
---------------------------------

_Formula:_

arcosh(_x_) = ln(_x_ + (_x_<sup>2</sup> - 1)<sup><sup>1</sup>&frasl;<sub>2</sub></sup>) = _z_

_Example:_

arcosh(5+8&iscr;) = 2.94 + 1.01&iscr;

LINE  | DATA  | OPERATIONS                  | DISPLAY | REMARKS
----- | ----- | --------------------------- | ------- | -------
1     | _x_   | `ENTER` `ENTER` `×` `1` `-` |         |
2     |       | `2` `1/x` `y˟` `+` ![\+>]   |         |
3     |       | `ln`                        | _z_     | 


<a name="43"></a>
Complex inverse hyperbolic tangent
----------------------------------

_Formula:_

artanh(_x_) = <sup>1</sup>&frasl;<sub>2</sub>&middot;ln((1 + _x_) &div; (1 - _x_)) = _z_

_Example:_

artanh(8-5&iscr;) = 0.09 - 1.51&iscr;

LINE  | DATA  | OPERATIONS                      | DISPLAY | REMARKS
----- | ----- | ------------------------------- | ------- | -------
1     | _x_   | `ENTER` `1` `+` `ENTER` `ENTER` |         |
2     |       | `2` `x<>y` `-`  `÷` ![\+>]      |         |
3     |       | `ln` `2` `÷`                    | _z_     | 


<a name="44-1"></a>
Complex inverse hyperbolic cotangent
------------------------------------

_Formula:_

arcoth(_x_) = <sup>1</sup>&frasl;<sub>2</sub>&middot;ln((_x_ + 1) &div; (_x_ - 1)) = _z_

_Example:_

arcoth(8-5&iscr;) = 0.09 - 0.06&iscr;

LINE  | DATA  | OPERATIONS                      | DISPLAY | REMARKS
----- | ----- | ------------------------------- | ------- | -------
1     | _x_   | `ENTER` `1` `+` `ENTER` `ENTER` |         |
2     |       | `2` `-` `÷` ![\+>] `ln`         |         |
3     |       | `2` `÷`                         | _z_     | 


<a name="44-2"></a>
Complex inverse hyperbolic cosecant
-----------------------------------
_Formula:_

arcsch(_x_) = ln(<sup>1</sup>&frasl;<sub>_x_</sub> + (<sup>1</sup>&frasl;<sub>_x_<sup>2</sup></sub> + 1)<sup><sup>1</sup>&frasl;<sub>2</sub></sup>) = _z_

_Example:_

arcsch(8-5&iscr;) = 0.09 + 0.06&iscr;

LINE  | DATA  | OPERATIONS                    | DISPLAY | REMARKS
----- | ----- | ----------------------------- | ------- | -------
1     | _x_   | `1/x` `ENTER` `ENTER` `×` `1` |         |
2     |       | `+` `2` `1/x` `y˟` `+`        |         |
3     |       | ![\+>] `ln`                   | _z_     | 


<a name="46"></a>
Complex inverse hyperbolic secant
---------------------------------
_Formula:_

arsech(_x_) = ln(<sup>1</sup>&frasl;<sub>_x_</sub> + (<sup>1</sup>&frasl;<sub>_x_<sup>2</sup></sub> - 1)<sup><sup>1</sup>&frasl;<sub>2</sub></sup>) = _z_

_Example:_

arsech(5+8&iscr;) = 0.09 - 1.51&iscr;

LINE  | DATA  | OPERATIONS                    | DISPLAY | REMARKS
----- | ----- | ----------------------------- | ------- | -------
1     | _x_   | `1/x` `ENTER` `ENTER` `×` `1` |         |
2     |       | `-` `2` `1/x` `y˟` `+`        |         |
3     |       | ![\+>] `ln`                   | _z_     | 


[\+>]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/rsh.png
