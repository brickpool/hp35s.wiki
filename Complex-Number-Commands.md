Number Theory and Algebra
=========================

- [Complex Number Commands](#1)
  - [Complex to Real Rectangular Form conversion](#2)
  - [Complex to Real Polar Form conversion](#3)
  - [Real Rectangular Form to Complex conversion](#4)
  - [Real Polar Form to Complex conversion](#5)
  - [Real Rectangular to Real Polar conversion](#6)
  - [Real Polar to Real Rectangular conversion](#7)
  - [Complex conjugate of a complex number](#8)
  - [Complex real component](#3-143)
  - [Complex imaginary component](#3-83)
  - [Complex absolute value](#50-1)
  - [Complex angle argument](#3-11)
  - [Change sign of a complex number](#3-109)
  - [Sign Function for a complex number](#3-163)

>Source: Jeff O. ([122519](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv017.cgi?read=122519))  
>Source: HP 49g+ Advanced User's Reference Manual HP part number F2228-90010

---


<a name="1"></a>
Complex Number Commands
=======================


<a name="2"></a>
Complex to Real Rectangular Form conversion
-------------------------------------------

Decomposition of a complex number into its real and imaginary components, with
those values placed in the stack X and stack Y registers, respectively (`C→R`).

_Example:_

2 + 3&iscr; = 3.00, 2.00

LINE  | DATA      | OPERATIONS                  | DISPLAY | REMARKS
----- | --------- | --------------------------- | ------- | --------------
1     | a+&iscr;b | ![\+>] `ABS`                | Mag     | 
2     |           | ![\+>] `LASTx` ![\<+] `ARG` | Ang     | 
3     |           | `COS` ![\+>] `LASTx` `SIN`  |         | 
4     |           | `R↓` `R↓` `x<>y` `R↓`       |         | Bring z to X
5     |           | `×`                         | b       | Imaginary part
6     |           | `x<>y` ![\+>] `LASTx` `×`   | a       | Real part

>Source: [HP 35s Working with complex numbers – part 2](http://h20331.www2.hp.com/Hpsub/downloads/35_17_Complex_Numbers_2.pdf)

```assembly
; XEQ 2 ENTER
LBL Y
  ABS
  CLx
  eqn 'ABS(LASTx)*SIN(ARG(LASTx))'
  eqn 'ABS(LASTx)*COS(ARG(LASTx))'
RTN
```


<a name="3"></a>
Complex to Real Polar Form conversion
-------------------------------------

Decomposition of a complex number into the magnitude and angle of its polar
form, with those values placed in the stack X and stack Y registers,
respectively (`C→P`).

_Example:_

1 + 1&iscr; = 45.00, 1.41

LINE  | DATA  | OPERATIONS                  | DISPLAY | REMARKS
----- | ----- | --------------------------- | ------- | ---------
1     | _x_   | ![\+>] `ARG`                | Ang     | Angle
2     |       | ![\+>] `LASTx` ![\<+] `ABS` | Mag     | Magnitude

```assembly
; XEQ 3 ENTER
LBL Z
  ARG
  LASTx
  ABS
RTN
```


<a name="4"></a>
Real Rectangular Form to Complex conversion
-------------------------------------------

Formation of a complex number in stack x from real and imaginary components
initially in the stack X and stack Y registers, respectively (`R→C`).

_Example:_

-2, -7 = -7.00 - 2.00&iscr;

LINE  | DATA  | OPERATIONS          | DISPLAY   | REMARKS
----- | ----- | ------------------- | --------- | -------
1     | b     | `ENTER` ![\im] `×`  |           | 
2     | a     | `+`                 | u+&iscr;v | 

>Source: Barry More

```assembly
; XEQ 4 ENTER
LBL U
  ABS		
  Rv
  Rv
  eqn 'LASTx+i*REGT'
  eqn 'REGZ'
  Rv
RTN
```

<a name="5"></a>
Real Polar Form to Complex conversion
-------------------------------------

Formation of a complex number in stack x from a magnitude and angle initially in
the stack X and stack Y registers, respectively (`P→C`).

_Example:_

30, 2 = 1.73 + 1.00&iscr;

_Note:_ Enter &theta; in degrees

LINE  | DATA  | OPERATIONS                      | DISPLAY   | REMARKS
----- | ----- | ------------------------------- | --------- | -----------
1     |       | `MODE` `1'DEG`                  |           | Degree mode
2     | Ang   | ![\<+] `→RAD` ![\im] `×` ![\+>] |           | 
3     |       | `e˟`                            |           | 
4     | Mag   | `×`                             | u+&iscr;v | 

>Source: Barry More

```assembly
; XEQ 5 ENTER
LBL V
  ABS
  Rv
  Rv
  eqn 'LASTx*COS(REGT)+i*LASTx*SIN(REGT)'
  eqn 'REGZ'
  Rv
RTN
```


<a name="6"></a>
Real Rectangular to Real Polar conversion
-----------------------------------------

Conversion of a rectangular representation of complex number in stack X (Real)
and stack Y (imaginary) to a polar representation in stack X (magnitude) and
stack Y (angle) (`R→P`).

_Example:_

3, 2 = 2.00 + 3.00&iscr; = 3.61 e<sup>56.31</sup> = 56.31, 3.61

LINE  | DATA  | OPERATIONS                  | DISPLAY | REMARKS
----- | ----- | --------------------------- | ------- | -------
1     | b     | `ENTER` ![\im] `×`          |         | 
2     | a     | `+`                         |         | 
3     |       | ![\+>] `ARG`                | Ang     | Angle
4     |       | ![\+>] `LASTx` ![\<+] `ABS` | Mag     | Magnitude

```assembly
; XEQ 6 ENTER
LBL W
  ABS
  CLx
  LASTx
  Rv
  Rv
  eqn 'REGZ+i*REGT'
  ENTER
  Rv
  Rv
  eqn 'ARG(REGT)'
  eqn 'ABS(REGT)'
RTN
```


<a name="7"></a>
Real Polar to Real Rectangular conversion
-----------------------------------------

Conversion of a polar representation of complex number in stack X (magnitude)
and stack Y (angle) to a rectangular representation in stack X (real) and stack
Y (imaginary) (`P→R`).

_Example:_

30, 2 = 2.00 e<sup>30.00</sup> = 1.73 + 1.00&iscr; = 1.00, 1.73

LINE  | DATA  | OPERATIONS                        | DISPLAY   | REMARKS
----- | ----- | --------------------------------- | --------- | -----------
1     | Ang   | `ENTER`                           |           | 
2     | Mag   | `x<>y` `COS` ![\+>] `LASTx` `SIN` |           | 
3     |       | `R↓` `R↓` `x<>y` `R↓`             |           | Bring z to X
4     |       | `×`                               | b         | Imaginary part
5     |       | `x<>y` ![\+>] `LASTx` `×`         | a         | Real part

```assembly
; XEQ 7 ENTER
LBL R
  ABS
  Rv
  Rv
  eqn 'LASTx*COS(REGT)+i*LASTx*SIN(REGT)'
  ENTER
  Rv
  Rv
  eqn 'ABS(REGZ)*SIN(ARG(REGZ))'
  eqn 'ABS(REGT)*COS(ARG(REGT))'
RTN
```


<a name="8"></a>
Complex conjugate of a complex number
-------------------------------------

Conversion of a complex number in stack X to its complex conjugate in stack X 
(`CONJ`).

_Example:_

2 + 3&iscr; = 2.00 - 3.00&iscr;

LINE  | DATA      | OPERATIONS                        | DISPLAY   | REMARKS
----- | --------- | --------------------------------- | --------- | -------
1     | a+&iscr;b | `ENTER` ![\+>] `ABS` ![\+>] `x²`  |           | 
2     |           | `x<>y` `÷`                        | u+&iscr;v | 

```assembly
; XEQ 8 ENTER
LBL S
  ABS
  CLx
  eqn 'SQ(ABS(LASTx))/LASTx'
RTN
```


<a name="3-143"></a>
Complex real component
----------------------

Return the real part of a complex argument (`RE`).

_Example:_

4 - 3&iscr; = 4.00

LINE  | DATA      | OPERATIONS                        | DISPLAY | REMARKS
----- | --------- | --------------------------------- | ------- | ---------
1     | a+&iscr;b | `ENTER` ![\<+] `ARG` `COS` `x<>y` |         | 
2     |           | ![\+>] `ABS` `×`                  | a       | Real part

>Source: Antonio Maschio ([140944](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv018.cgi?read=140944))


<a name="3-83"></a>
Complex imaginary component
---------------------------

Return the imaginary part of a complex argument (`IM`).

_Example:_

4 - 3&iscr; = -3.00

LINE  | DATA      | OPERATIONS                        | DISPLAY | REMARKS
----- | --------- | --------------------------------- | ------- | --------------
1     | a+&iscr;b | `ENTER` ![\<+] `ARG` `SIN` `x<>y` |         | 
2     |           | ![\+>] `ABS` `×`                  | b       | Imaginary part

>Source: Antonio Maschio ([140944](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv018.cgi?read=140944))


<a name="50-1"></a>
Complex Magnitude value
-----------------------

_Formula:_

\|a + &iscr;b\| = &radic;(a<sup>2</sup> + b<sup>2</sup>)

_Example:_

\|3 + 4&iscr;\| = 5.00

LINE  | DATA      | OPERATIONS    | DISPLAY | REMARKS
----- | --------- | ------------- | ------- | ---------
1     | a+&iscr;b | ![\+>] `ABS`  | Mag     | Magnitude


<a name="3-11"></a>
Complex angle argument
----------------------

Returns the (real) polar angle of a complex number a + &iscr;b (`ARG`).

_Example:_

1 + 1&iscr; = 45°

LINE  | DATA      | OPERATIONS    | DISPLAY | REMARKS
----- | --------- | ------------- | ------- | -------
1     | a+&iscr;b | ![\<+] `ARG`  | Ang     | Angle


<a name="#3-109"></a>
Change sign of a complex number
-------------------------------

Changes the sign or of a complex number (`NEG`).

_Example:_

2 - 1&iscr; = -2.00 + 1.00&iscr;

LINE  | DATA      | OPERATIONS  | DISPLAY   | REMARKS
----- | --------- | ----------- | --------- | ---------
1     | a+&iscr;b | `+/-`       | u+&iscr;v | 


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

LINE  | DATA      | OPERATIONS                | DISPLAY   | REMARKS
----- | --------- | ------------------------- | --------- | -------
1     | a+&iscr;b | `ENTER` ![\+>] `ABS` `÷`  | u+&iscr;v | 


[\im]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/iscr.png
[\<+]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/lsh.png
[\+>]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/rsh.png
