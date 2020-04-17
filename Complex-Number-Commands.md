Number Theory and Algebra
=========================

- [Complex Number Commands](#4-1)
  - [Change sign of a complex number](#3-109)
  - [Complex conjugate of a complex number](#3-34)
  - [Compose complex number from real and imaginary part](#3-156)
  - [Compose complex number from argument and polar angle](#3-156)
  - [Decompose complex number into real and imaginary part](#3-39)
  - [Extract the imaginary part of a complex number](#3-83)
  - [Extract the polar angle of a complex number `ARG`](#3-11)
  - [Extract the real part of a complex number `RE`](#3-143)
  - [Sign Function for a complex number](#3-163)


>Source: Advanced User’s Reference Manual HP part number F2228-90010

---


<a name="4-1"></a>
Complex Number Commands
=======================

<a name="#3-109"></a>
Change sign of a complex number
-------------------------------

Changes the sign or of a complex number (`NEG`).

_Example:_

2 - 1&iscr; = -2 + 1&iscr;

LINE  | DATA  | OPERATIONS  | DISPLAY | REMARKS
----- | ----- | ----------- | ------- | ---------
1     | _x_   | `+/-`       | _z_     | 


<a name="3-34"></a>
Complex conjugate of a complex number
-------------------------------------

Conjugation is the negation (sign reversal) of the imaginary part of a complex
number (`CONJ`).

_Example:_

2 + 3&iscr; = 2 - 3&iscr;

LINE  | DATA  | OPERATIONS                        | DISPLAY | REMARKS
----- | ----- | --------------------------------- | ------- | -------
1     | _x_   | `ENTER` ![\+>] `ABS` ![\+>] `x²`  |         | 
1     |       | `x<>y` `÷`                        | _z_     | 

>Source: Karl Schneider ([121176](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv017.cgi?read=121176))


<a name="3-156"></a>
Compose complex number from real and imaginary part
---------------------------------------------------

Combines two real numbers into a single complex number (`R→C`).

_Example:_

-7, -2 = -7 - 2&iscr;

LINE  | DATA  | OPERATIONS              | DISPLAY | REMARKS
----- | ----- | ----------------------- | ------- | -------
1     | a     | `ENTER`                 |         | 
2     | b     | `ENTER` ![\im] `×` `+`  | _z_     | 

>Source: Barry More


Compose complex number from argument and polar angle
----------------------------------------------------

Combines two real numbers into a single complex number (`P→C`).

_Example:_

2, 30 = 1.73 + 1.00&iscr;

_Note:_ Enter &theta; in degrees

LINE  | DATA    | OPERATIONS                        | DISPLAY | REMARKS
----- | ------- | --------------------------------- | ------- | -----------
1     | r       | `ENTER` `MODE` `1'DEG`            |         | Degree mode
2     | &theta; | `ENTER` ![\<+] `→RAD` ![\im] `×`  |         | 
3     |         |  ![\+>] `e˟` `×`                  | _z_     | 

>Source: Barry More


<a name="3-39"></a>
Decompose complex number into real and imaginary part
-----------------------------------------------------

Separates the real and imaginary parts of a complex number (`C→R`).

_Example:_

2 + 3&iscr; = 2, 3

LINE  | DATA  | OPERATIONS                  | DISPLAY | REMARKS
----- | ----- | --------------------------- | ------- | --------------
1     | _x_   | ![\+>] `ABS`                | r       | 
2     |       | ![\+>] `LASTx` ![\<+] `ARG` | &theta; | 
3     |       | `SIN` ![\+>] `LASTx` `COS`  |         | 
4     |       | `R↓` `R↓` `x<>y` `R↓`       |         | Bring z to X
5     |       | `×`                         | a       | Real part
6     |       | `x<>y` ![\+>] `LASTx` `×`   | b       | Imaginary part

>Source: [HP 35s Working with complex numbers – part 2](http://h20331.www2.hp.com/Hpsub/downloads/35_17_Complex_Numbers_2.pdf)


<a name="3-83"></a>
Extract the imaginary part of a complex number
----------------------------------------------

Return the imaginary part of a complex argument (`IM`).

_Example:_

4 - 3&iscr; = -3

LINE  | DATA  | OPERATIONS                        | DISPLAY | REMARKS
----- | ----- | --------------------------------- | ------- | --------------
1     | _x_   | `ENTER` ![\<+] `ARG` `SIN` `x<>y` |         | 
2     |       | ![\+>] `ABS` `×`                  | b       | Imaginary part

>Source: Antonio Maschio ([140944](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv018.cgi?read=140944))


<a name="3-11"></a>
Extract the polar angle of a complex number
-------------------------------------------

Returns the (real) polar angle &theta; of a complex number a + &iscr;b (`ARG`).

_Example:_

1 + 1&iscr; = 45°

LINE  | DATA  | OPERATIONS    | DISPLAY | REMARKS
----- | ----- | ------------- | ------- | -------
1     | _x_   | ![\<+] `ARG`  | &theta; | 


<a name="3-143"></a>
Extract the real part of a complex number
-----------------------------------------

Return the real part of a complex argument (`RE`).

_Example:_

4 - 3&iscr; = 4

LINE  | DATA  | OPERATIONS                        | DISPLAY | REMARKS
----- | ----- | --------------------------------- | ------- | ---------
1     | _x_   | `ENTER` ![\<+] `ARG` `COS` `x<>y` |         | 
2     |       | ![\+>] `ABS` `×`                  | a       | Real part

>Source: Antonio Maschio ([140944](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv018.cgi?read=140944))


<a name="3-163"></a>
Sign Function for a complex number
----------------------------------

Return the unit vector in the direction of a complex number argument (`SIGN`).

_Formular:_

SIGN(a + &iscr;b) =
<sup>a</sup>&frasl;<sub>&radic;(a<sup>2</sup> + b<sup>2</sup>)</sub> + 
<sup>&iscr;b</sup>&frasl;<sub>&radic;(a<sup>2</sup> + b<sup>2</sup>)</sub>

_Example:_

3 + 4&iscr; = 0.60 + 0.80&iscr;

LINE  | DATA  | OPERATIONS                | DISPLAY | REMARKS
----- | ----- | ------------------------- | ------- | -------
1     | _x_   | `ENTER` ![\+>] `ABS` `÷`  | _z_     | 


[\im]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/iscr.png
[\<+]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/lsh.png
[\+>]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/rsh.png
