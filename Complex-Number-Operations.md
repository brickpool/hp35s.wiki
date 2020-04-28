Number Theory and Algebra
=========================

- [Complex Number Operations](#47-55)
  - [Complex add](#47-1)
  - [Complex subtract](#47-2)
  - [Complex multiply](#48-1)
  - [Multiplication of n complex numbers](#48-2)
  - [Complex divide](#49-1)
  - [Complex reciprocal](#49-2)
  - [Complex absolute value](#50-1)
  - [Complex square](#50-2)
  - [Complex square root](#50-3)
  - [Complex natural logarithm (base e)](#51-1)
  - [Complex exponential](#51-2)
  - [Complex exponential (t<sup>a + &iscr;b</sup>)](#52-1)
  - [Integral power of a complex number](#52-2)
  - [Integral roots of a complex number](#53)
  - [Complex number to a complex power](#54-1)
  - [Complex root of a complex number](#54-2)
  - [Logarithm of a complex number to a complex base](#55)


>Source: HP-45 Applications Book (HP 00045-90320 Rev. B Reorder 00045-66001,
Dec 1974)

---


<a name="47-55"></a>
Complex Number Operations
=========================

_Note:_

In this section, _x_ and _z_ are complex numbers (with _x_ = a+&iscr;b and _z_
= u+&iscr;v) and _r_ and _&theta;_ are used for polar decomposition of a complex
number.

<a name="47-1"></a>
Complex add
-----------

_Formula:_

(a<sub>1</sub> + &iscr;b<sub>1</sub>) + (a<sub>2</sub> + &iscr;b<sub>2</sub>) =
(a<sub>1</sub> + a<sub>2</sub>) + &iscr;(b<sub>1</sub> + b<sub>2</sub>) =
u+&iscr;v

_Example:_

(3 + 4&iscr;) + (7.4 - 5.6&iscr;) = 10.40 - 1.60&iscr;

LINE  | DATA            | OPERATIONS  | DISPLAY | REMARKS
----- | --------------- | ----------- | ------- | -------
1     | _x_<sub>1</sub> | `ENTER`     |         | 
2     | _x_<sub>2</sub> | `+`         | _z_     |


<a name="47-2"></a>
Complex subtract
----------------

_Formula:_

(a<sub>1</sub> + &iscr;b<sub>1</sub>) - (a<sub>2</sub> + &iscr;b<sub>2</sub>) =
(a<sub>1</sub> - a<sub>2</sub>) + &iscr;(b<sub>1</sub> - b<sub>2</sub>) =
u+&iscr;v

_Example:_

(3 + 4&iscr;) - (7.4 - 5.6&iscr;) = -4.4 + 9.6&iscr;

LINE  | DATA            | OPERATIONS  | DISPLAY | REMARKS
----- | --------------- | ----------- | ------- | -------
1     | _x_<sub>1</sub> | `ENTER`     |         | 
2     | _x_<sub>2</sub> | `-`         | _z_     |


<a name="48-1"></a>
Complex multiply
----------------

_Formula:_

(a<sub>1</sub> + &iscr;b<sub>1</sub>)(a<sub>2</sub> + &iscr;b<sub>2</sub>) =
(a<sub>1</sub>a<sub>2</sub> - b<sub>1</sub>b<sub>2</sub>) +
(a<sub>1</sub>b<sub>2</sub> + a<sub>1</sub>b<sub>2</sub>) =
u+&iscr;v

_Example:_

(3 + 4&iscr;)(7 - 2&iscr;) = 29.00 + 22.00&iscr;

LINE  | DATA            | OPERATIONS  | DISPLAY | REMARKS
----- | --------------- | ----------- | ------- | -------
1     | _x_<sub>1</sub> | `ENTER`     |         | 
2     | _x_<sub>2</sub> | `×`         | _z_     |


<a name="48-2"></a>
Multiplication of n complex numbers
-----------------------------------

_Formula:_
<!-- https://www.codecogs.com/latex/eqneditor.php -->
![\prod_{k=1}^{n}( a_{k} + i b_{k} ) = \left (\, \prod_{k=1}^{n} r_{k} \right ) e^{ i \sum_{k=1}^{n} \Theta_{k} } = u + i v](https://latex.codecogs.com/gif.latex?%5Cprod_%7Bk%3D1%7D%5E%7Bn%7D%28%20a_%7Bk%7D%20&plus;%20i%20b_%7Bk%7D%20%29%20%3D%20%5Cleft%20%28%5C%2C%20%5Cprod_%7Bk%3D1%7D%5E%7Bn%7D%20r_%7Bk%7D%20%5Cright%20%29%20e%5E%7B%20i%20%5Csum_%7Bk%3D1%7D%5E%7Bn%7D%20%5CTheta_%7Bk%7D%20%7D%20%3D%20u%20&plus;%20i%20v)

where a<sub>k</sub> + &iscr;b<sub>k</sub> = r<sub>k</sub> e<sup>&iscr;&theta;<sub>k</sub></sup> .

_Example:_

(3 + 4&iscr;) (7 - 2&iscr;) (4.38 + 7&iscr;) (12.3 - 5.44&iscr;) = 1296.66 + 3828.90 &iscr;

LINE  | DATA                | OPERATIONS  | DISPLAY | REMARKS
----- | ------------------- | ----------- | ------- | ------------------------------------
1     | _x_<sub>1</sub>     | `ENTER`     |         | 
**2** | **_x_<sub>k</sub>** | `×`         | **_z_** | **Perform 2 for k=2,3, &hellip;, n**


<a name="49-1"></a>
Complex divide
--------------

_Formula:_

(a<sub>1</sub> + &iscr;b<sub>1</sub>) &div; (a<sub>2</sub> + &iscr;b<sub>2</sub>) =
(r<sub>1</sub>/r<sub>2</sub>) e<sup>&iscr;(&theta;<sub>1</sub> - &theta;<sub>2</sub>)</sup> =
u+&iscr;v

where

a<sub>1</sub> + &iscr;b<sub>1</sub> = r<sub>1</sub> e<sup>&iscr;&theta;<sub>1</sub></sup>  
a<sub>2</sub> + &iscr;b<sub>2</sub> = r<sub>2</sub> e<sup>&iscr;&theta;<sub>2</sub></sup> &ne; 0

_Example:_

(3 + 4&iscr;) &div; (7 - 2&iscr;) = 0.25 + 0.64&iscr;

LINE  | DATA            | OPERATIONS  | DISPLAY | REMARKS
----- | --------------- | ----------- | ------- | -------
1     | _x_<sub>1</sub> | `ENTER`     |         | 
2     | _x_<sub>2</sub> | `÷`         | _z_     |


<a name="49-2"></a>
Complex reciprocal
------------------

_Formula:_

1 &div; (a<sub>1</sub> + &iscr;b<sub>1</sub>) =
(a - &iscr;b) &div; (a<sup>2</sup> + b<sup>2</sup>) =
u+&iscr;v

_Example:_

1 &div; (2 + 3&iscr;) = 0.15 - 0.23&iscr;

LINE  | DATA  | OPERATIONS  | DISPLAY | REMARKS
----- | ----- | ----------- | ------- | -------
1     | _x_   | `1/x`       | _z_     |


<a name="50-1"></a>
Complex absolute value
----------------------

_Formula:_

\|a + &iscr;b\| = &radic;(a<sup>2</sup> + b<sup>2</sup>)

_Example:_

\|3 + 4&iscr;\| = 5.00

LINE  | DATA  | OPERATIONS    | DISPLAY | REMARKS
----- | ----- | ------------- | ------- | -------
1     | _x_   | ![\+>] `ABS`  | r       |


<a name="50-2"></a>
Complex square
--------------

_Formula:_

(a + &iscr;b)<sup>2</sup> = (a<sup>2</sup> - b<sup>2</sup>) + &iscr;(2ab) = 
u+&iscr;v

_Example:_

(7 - 2&iscr;)<sup>2</sup> = 45.00 - 28.00&iscr;

LINE  | DATA  | OPERATIONS  | DISPLAY | REMARKS
----- | ----- | ----------- | ------- | -------
1     | _x_   | `ENTER` `×` | _z_     |


<a name="50-3"></a>
Complex square root
-------------------

_Formula:_

&radic;(a + &iscr;b) = &pm; r<sup>&frac12;</sup> e<sup>&iscr;<sup>&theta;</sup>&frasl;<sub>2</sub></sup>

where

a+&iscr;b = r e<sup>&iscr;&theta;</sup>

_Example:_

&radic;(7 + 6&iscr;) = &pm;(2.85 - 1.05&iscr;)

LINE  | DATA  | OPERATIONS                | DISPLAY | REMARKS
----- | ----- | ------------------------- | ------- | -------
1     | _x_   | `ENTER` `0` `.` `5` `y˟`  | _z_     |


<a name="51-1"></a>
Complex natural logarithm (base e)
----------------------------------

_Formula:_

ln(a + &iscr;b) = ln &radic;(a<sup>2</sup> + b<sup>2</sup>) + &iscr; atan(<sup>b</sup>&frasl;<sub>a</sub>) =
ln r + &iscr;&theta; = u+&iscr;v (&theta; is in radians)

_Example:_

ln &iscr; = 1.57&iscr;

_Note:_ a + &iscr;b = r e<sup>&iscr;&theta;</sup> = r(cos &theta;+ &iscr; sin
&theta;)

LINE  | DATA  | OPERATIONS  | DISPLAY | REMARKS
----- | ----- | ----------- | ------- | -------
1     | _x_   | ![\+>] `LN` | _z_     |


<a name="51-2"></a>
Complex exponential
-------------------

_Formula:_

e<sup>a + &iscr;b</sup> = e<sup>a</sup> e<sup>&iscr;b</sup> = u+&iscr;v

_Example:_

e<sup>1.57&iscr;</sup> = 1.00&iscr;

LINE  | DATA  | OPERATIONS  | DISPLAY | REMARKS
----- | ----- | ----------- | ------- | -------
1     | _x_   | ![\+>] `e˟` | _z_     |


<a name="52-1"></a>
Complex exponential (t<sup>a + &iscr;b</sup>)
---------------------------------------------

_Formula:_

t<sup>a + &iscr;b</sup> = e<sup>(a + &iscr;b)ln t</sup> = u+&iscr;v (t > 0)

_Example:_

2<sup>3 + 4&iscr;</sup> = -7.46 + 2.89&iscr;

LINE  | DATA  | OPERATIONS  | DISPLAY | REMARKS
----- | ----- | ----------- | ------- | -------
1     | t     | `ENTER`     |         |
2     | _x_   | `y˟`        | _z_     |


<a name="52-2"></a>
Integral power of a complex number
----------------------------------

_Formula:_

(a + &iscr;b)<sup>n</sup> = r<sup>n</sup> (cos n&theta; + &iscr; sin n&theta;) =
u+&iscr;v

where r = &radic;(a<sup>2</sup> + b<sup>2</sup>),
&theta; = atan(<sup>b</sup>&frasl;<sub>a</sub>) and n is a positive integer.

_Example:_

(3 + 4&iscr;)<sup>5</sup> = -7.46 + 2.89&iscr;

LINE  | DATA  | OPERATIONS  | DISPLAY | REMARKS
----- | ----- | ----------- | ------- | -------
1     | _x_   | `ENTER`     |         |
2     | n     | `y˟`        | _z_     |


<a name="53"></a>
Integral roots of a complex number
----------------------------------

_Formula:_

(a + &iscr;b)<sup><sup>1</sup>&frasl;<sub>n</sub></sup> =
r<sup><sup>1</sup>&frasl;<sub>n</sub></sup> (cos <sup><sup>(&theta;+360k)</sup>&frasl;<sub>n</sub></sup> + &iscr; sin <sup><sup>(&theta;+360k)</sup>&frasl;<sub>n</sub></sup>) =
u<sub>k</sub>+&iscr;v<sub>k</sub>

where n is a positive integer and k = 0,1, &hellip;, n -1. (&theta; is in degrees)

_Example:_

5 + 3&iscr; has three cube roots:  
u<sub>0</sub>+&iscr;v<sub>0</sub> = 1.77 + 0.32&iscr;  
u<sub>1</sub>+&iscr;v<sub>1</sub> = -1.16 + 1.37&iscr;  
u<sub>2</sub>+&iscr;v<sub>2</sub> = -0.61 - 1.69&iscr;

LINE  | DATA  | OPERATIONS                    | DISPLAY             | REMARKS
----- | ----- | ----------------------------- | ------------------- | --------------------------------------
1     | _x_   | `ENTER`                       |                     |
2     | n     | `1/x` `y˟`                    | _z<sub>0</sub>_     | k = 0
3     |       | ![\+>] `LASTx` `2` `×` ![\<+] |                     | 
4     |       | `π` `×` ![\im] `×` ![\+>]     |                     | 
5     |       | `e˟` `×`                      | _z<sub>1</sub>_     | k = 1
6     |       | ![\+>] `LASTx` `×`            | **_z<sub>k</sub>_** | **Perform 6 for k=2,3, &hellip;, n-1**


<a name="54-1"></a>
Complex number to a complex power
---------------------------------

_Formula:_

(a<sub>1</sub> + &iscr;b<sub>1</sub>)<sup>(a<sub>2</sub> + &iscr;b<sub>2</sub>)</sup> =
e<sup>(a<sub>2</sub> + &iscr;b<sub>2</sub>)ln(a<sub>1</sub> + &iscr;b<sub>1</sub>)</sup> =
u+&iscr;v

where a<sub>1</sub> + &iscr;b<sub>1</sub> &ne; 0

_Example:_

(1 + &iscr;)<sup>(2 - &iscr;)</sup> = 1.49 + 4.13&iscr;

LINE  | DATA            | OPERATIONS  | DISPLAY | REMARKS
----- | --------------- | ----------- | ------- | -------
1     | _x<sub>1</sub>_ | `ENTER`     |         |
2     | _x<sub>2</sub>_ | `y˟`        | _z_     |


<a name="54-2"></a>
Complex root of a complex number
--------------------------------

_Formula:_

(a<sub>1</sub> + &iscr;b<sub>1</sub>)<sup><sup>1</sup>&frasl;<sub>(a<sub>2</sub> + &iscr;b<sub>2</sub>)</sub></sup> =
e<sup>\[ln(a<sub>1</sub> + &iscr;b<sub>1</sub>) / (a<sub>2</sub> + &iscr;b<sub>2</sub>)\]</sup> =
u+&iscr;v

where a<sub>1</sub> + &iscr;b<sub>1</sub> &ne; 0

_Example:_

Find the (2 - &iscr;)<sup>th</sup> root of 1.49 + 4.13&iscr;

_Answer:_

1.00 + 1.00&iscr;

LINE  | DATA            | OPERATIONS  | DISPLAY | REMARKS
----- | --------------- | ----------- | ------- | -------
1     | _x<sub>1</sub>_ | `ENTER`     |         |
2     | _x<sub>2</sub>_ | `1/x` `y˟`  | _z_     |


<a name="55"></a>
Logarithm of a complex number to a complex base
-----------------------------------------------

_Formula:_

log<sub>(a<sub>1</sub> + &iscr;b<sub>1</sub>)</sub>(a<sub>2</sub> + &iscr;b<sub>2</sub>) =
ln(a<sub>2</sub> + &iscr;b<sub>2</sub>) &div; ln(a<sub>1</sub> + &iscr;b<sub>1</sub>) =
u+&iscr;v

where a<sub>1</sub> + &iscr;b<sub>1</sub> &ne; 0

_Example:_

log<sub>(1 + &iscr;)</sub>(1.49 + 4.13&iscr;) = 2.00 - 1.00&iscr;

LINE  | DATA            | OPERATIONS              | DISPLAY | REMARKS
----- | --------------- | ----------------------- | ------- | -------
1     | _x<sub>1</sub>_ | ![\+>] `LN`             |         |
2     | _x<sub>2</sub>_ | ![\+>] `LN` `x<>y` `÷`  | _z_     |


[\im]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/iscr.png
[\<+]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/lsh.png
[\+>]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/rsh.png

