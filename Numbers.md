Machine Related Operations
==========================

- [Numbers](#26-121)
  - [Fibonacci numbers](#113-1)
  - [Finding the n<sup>th</sup> Fibonacci number](#113-2)
  - [Harmonic numbers](#121-1)
  - [n<sup>th</sup> harmonic number](#121-2)
  - [Bernoulli numbers](#26)
  - [Euler numbers](#104)


>Source: HP-45 Applications Book (HP 00045-90320 Rev. B Reorder 00045-66001,
Dec 1974)

---

<a name="26-121"></a>
Numbers
=======


<a name="113-1"></a>
Fibonacci numbers
-----------------

_Formula:_

In a Fibonacci sequence, each term is the sum of the two preceding terms.

<div align="center">
f<sub>i</sub> = f<sub>i-1</sub> + f<sub>i-2</sub>
</div>

f<sub>i</sub> represents the i<sup>th</sup> term in the sequence.

_Example:_

Develop the Fibonacci sequence with f<sub>1</sub> = 1, f<sub>2</sub> = 1.

_Answer:_

1, 1, 2, 3, 5, 8, 13, 21, &hellip;


LINE  | DATA          | OPERATIONS                    | DISPLAY       | REMARKS
----- | ------------- | ----------------------------- | ------------- | --------------------------------
1     | f<sub>1</sub> | `ENTER`                       |               | 
2     | f<sub>2</sub> |                               |               | 
**3** |               | `ENTER` `ENTER` `R↓` `R↓` `+` | f<sub>i</sub> | **Perform 3 for i=3,4,&hellip;**

```assembly
; XEQ F ENTER
        LBL     F
        CLx
        ENTER
        !
@005:   PSE
        eqn     'REGX+REGY'
        GTO     @005
```

>Source: Morten Nygaard Åsnes ([208623](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv020.cgi?read=208623))


<a name="113-2"></a>
Finding the n<sup>th</sup> Fibonacci number
-------------------------------------------

_Formula:_

<!-- https://www.codecogs.com/latex/eqneditor.php -->
![f_{n}=\left\lfloor\frac{1}{\sqrt{5}}\left(\frac{1+\sqrt{5}}{2}\right)^{n}+\frac{1}{2}\right\rfloor](https://latex.codecogs.com/gif.latex?f_%7Bn%7D%3D%5Cleft%5Clfloor%5Cfrac%7B1%7D%7B%5Csqrt%7B5%7D%7D%5Cleft%28%5Cfrac%7B1&plus;%5Csqrt%7B5%7D%7D%7B2%7D%5Cright%29%5E%7Bn%7D&plus;%5Cfrac%7B1%7D%7B2%7D%5Cright%5Crfloor)

_Example:_

Find the 12<sup>th</sup> Fibonacci number in the sequence 1, 1, 2, 3, 5, 8 &hellip;

_Answer:_

144

LINE  | DATA  | OPERATIONS                        | DISPLAY | REMARKS
----- | ----- | --------------------------------- | ------- | -------
1     | n     | `ENTER` `5` `√x` ![\+>] `STO`     |         | 
2     |       | `A` `ENTER` `1` `+` `2`           |         | 
3     |       | `÷` `x<>y` `y˟` `RCL` `A`         |         | 
4     |       | `÷` ![\<+] `DISPLAY` `1'FIX` `0`  |         | 


<a name="121-1"></a>
Harmonic numbers
----------------

_Formula:_

The Harmonic numbers H<sub>i</sub> (i = 1, 2, &hellip;) are

<div align="center">
1,
1+<sup>1</sup>&frasl;<sub>2</sub>,
1+<sup>1</sup>&frasl;<sub>2</sub>+<sup>1</sup>&frasl;<sub>3</sub>,
1+<sup>1</sup>&frasl;<sub>2</sub>+<sup>1</sup>&frasl;<sub>3</sub>+<sup>1</sup>&frasl;<sub>4</sub>,
&hellip;
</div>

or

<div align="center">
1,
<sup>3</sup>&frasl;<sub>2</sub>,
<sup>11</sup>&frasl;<sub>6</sub>,
<sup>25</sup>&frasl;<sub>12</sub>,
&hellip;
</div>

_Example:_

Display the sequence in decimal form.

_Answer:_

1.00, 1.50, 1.83, 2.08, &hellip;

LINE  | DATA  | OPERATIONS                      | DISPLAY           | REMARKS
----- | ----- | ------------------------------- | ----------------- | ----------------------------------
1     |       | ![\CC] `ENTER` ![\+>] `STO` `H` |                   | 
**2** |       | ![\CC]                          |                   | **Perform 2-4 for i=1,2,&hellip;**
**3** |       | `1` `+` `ENTER` `1/x` `RCL`     |                   | 
**4** |       | `H` `+` ![\+>] `STO` `H`        | **H<sub>i</sub>** | 


<a name="121-2"></a>
n<sup>th</sup> harmonic number
------------------------------

_Formula:_

<!-- https://www.codecogs.com/latex/eqneditor.php -->
![H_{n}=\sum_{k=1}^{1}\frac{1}{k}=\ln{n}+\gamma+\frac{1}{2n}-\frac{1}{12n^{2}}+\frac{1}{120n^{4}}-\cdots](https://latex.codecogs.com/gif.latex?H_%7Bn%7D%3D%5Csum_%7Bk%3D1%7D%5E%7B1%7D%5Cfrac%7B1%7D%7Bk%7D%3D%5Cln%7Bn%7D&plus;%5Cgamma&plus;%5Cfrac%7B1%7D%7B2n%7D-%5Cfrac%7B1%7D%7B12n%5E%7B2%7D%7D&plus;%5Cfrac%7B1%7D%7B120n%5E%7B4%7D%7D-%5Ccdots)

_Example:_

Find the 7<sup>th</sup> Harmonic number.

_Answer:_

2.59

_Note:_

E = 0.5772156649 is Euler's constant (usually denoted by the lowercase Greek letter &gamma;).

LINE  | DATA  | OPERATIONS                      | DISPLAY           | REMARKS
----- | ----- | ------------------------------- | ----------------- | -------
1     |       | ![\+>] `STO` `A` `1/x` `ENTER`  |                   | 
2     |       | `ENTER` `ENTER` `1` `2` `0`     |                   | 
3     |       | `1/x` `×` `×` `1` `2`           |                   | 
4     |       | `1/x` `-` `×` `2` `1/x`         |                   | 
5     |       | `+` `×`                         |                   | 
6     | E     | `+` `RCL` `A` ![\+>] `ln`       |                   | 
7     |       | `+`                             |                   | 


<a name="26"></a>
Bernoulli Numbers
-----------------

The Bernoulli numbers B<sub>l</sub>, B<sub>2</sub>, B<sub>3</sub> &hellip; are
defined by

<!-- https://www.codecogs.com/latex/eqneditor.php -->
![B_{n}=\frac{2(2n)!}{(2^{2n}-1)\pi^{2n}}\left[1+\frac{1}{3^{2n}}+\frac{1}{5^{2n}}+\cdots\right]](https://latex.codecogs.com/gif.latex?B_%7Bn%7D%3D%5Cfrac%7B2%282n%29%21%7D%7B%282%5E%7B2n%7D-1%29%5Cpi%5E%7B2n%7D%7D%5Cleft%5B1&plus;%5Cfrac%7B1%7D%7B3%5E%7B2n%7D%7D&plus;%5Cfrac%7B1%7D%7B5%5E%7B2n%7D%7D&plus;%5Ccdots%5Cright%5D)

specifically

<sup>1</sup>&frasl;<sub>6</sub>,
<sup>1</sup>&frasl;<sub>30</sub>,
<sup>1</sup>&frasl;<sub>42</sub>,
<sup>1</sup>&frasl;<sub>30</sub>,
<sup>5</sup>&frasl;<sub>66</sub>,
<sup>691</sup>&frasl;<sub>2730</sub>,
<sup>7</sup>&frasl;<sub>6</sub>, &hellip;

_Example:_

The 16<sup>th</sup> Bernoulli number = 7.09 (i takes the values 1, 2).

LINE  | DATA  | OPERATIONS                      | DISPLAY           | REMARKS
----- | ----- | ------------------------------- | ----------------- | ----------------------------------------------
1     | n     | `ENTER` `2` `×` `ENTER` `ENTER` |                   | 
2     |       | `ENTER` `ENTER`                 |                   | 
**3** |       | ![\+>] `STO` `B` ![\CC]         |                   | **Perform 3-6 for i=1,2,&hellip;**
**4** | **i** | `ENTER` `2` `×` `1` `+`         |                   | **until change A<sub>i</sub> does not change**
**5** |       | `x<>y` `y˟` `1/x` `RCL` `B`     |                   | 
**6** |       | `+`                             | **A<sub>i</sub>** | 
7     |       | `R↓` ![\+>] `!` `2` `×`         |                   | 
8     |       | `RCL` `B` `×` `R↓` `R↓`         |                   | 
9     |       | `2` `x<>y` `y˟` `1` `-`         |                   | 
10    |       | `x<>y` ![\<+] `π` `x<>y` `y˟`   |                   | 
11    |       | `×` `÷`                         |                   | 


```assembly
; XEQ B ENTER
        LBL     B
        STO     C
        1
        x>y?
        RTN
        STO     X
        RCL+    X
        x<=y?
        GTO     @12
        1/x
        +/-
        RTN
@12:
        x!=y?
        GTO     @18
        6
        1/x
        RTN
@18:
        RMDR
        0
        x!=y?
        RTN
        4
        RCL     C
        x!=y?
        GTO     @31
        30
        1/x
        +/-
        RTN
@31:
        6
        x!=y?
        GTO     @38
        42
        1/x
        RTN
@38:
        x<>y
        FIX     9
        XEQ     ZETA
        STO     X
        RCL+    X
        1
        +/-
        RCL     C
        2
        /
        y^x
        *
        +/-
        pi
        STO     X
        RCL+    X
        1e-9
        -
        RCL     C
        y^x
        /
@58:
        RCL     C
        *
        DSE     C
        GTO     @58
        RTN
ZETA:
        +/-
        STO     B
        1
        STO     A
        ENTER
@07:
        CLx
        !               ; REGX = 1
        RCL     A
        +
        STO     A
        RCL     B
        y^x
        -
        +/-
        LASTx
        RND             ; the accuracy is determined by the display format.
        x!=0?
        GTO     @07
        !               ; REGX = 1
        2
        RCL     B
        y^x
        STO     X
        RCL+    X
        -
        /
        ABS
        RTN
```

>Source: Jean-Marc Baillard ([41bernu](https://www.hpmuseum.org/software/41/41bernu.htm))


<a name="104"></a>
Euler Numbers
-------------

**Compute the n<sub>th</sub> Euler number**

_Note:_

The Euler numbers are 1, 5, 61, 1385, 50521, &hellip;

_Formula:_

The Euler numbers E<sup>1</sup>, E<sup>2</sup>, E<sup>3</sup>, &hellip; are
defined by

<!-- https://www.codecogs.com/latex/eqneditor.php -->
![E_{n}=\frac{2^{2n+2}\,(2n)!}{\pi^{2n+1}}\left[1-\frac{1}{3^{2n+1}}+\frac{1}{5^{2n+1}}-\frac{1}{7^{2n+1}}+\cdots\right]](https://latex.codecogs.com/gif.latex?E_%7Bn%7D%3D%5Cfrac%7B2%5E%7B2n&plus;2%7D%5C%2C%282n%29%21%7D%7B%5Cpi%5E%7B2n&plus;1%7D%7D%5Cleft%5B1-%5Cfrac%7B1%7D%7B3%5E%7B2n&plus;1%7D%7D&plus;%5Cfrac%7B1%7D%7B5%5E%7B2n&plus;1%7D%7D-%5Cfrac%7B1%7D%7B7%5E%7B2n&plus;1%7D%7D&plus;%5Ccdots%5Cright%5D)

_Example:_

The 5<sup>th</sup> Euler number = 50521.

LINE  | DATA  | OPERATIONS                        | DISPLAY | REMARKS
----- | ----- | --------------------------------- | ------- | -------
1     | n     | `ENTER` `2` `×` `ENTER` `ENTER`   |         | 
2     |       | `ENTER` ![\+>] `!` `x<>y` `2`     |         | 
3     |       | `+` `2` `x<>y` `y˟` `×`           |         | 
4     |       | `x<>y` `1` `÷` ![\<+] `π`         |         | 
5     |       | `x<>y` `y˟` `÷` ![\<+] `DISPLAY`  |         | 
6     |       | `1'FIX` `0`                       |         | 


[\<+]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/lsh.png
[\+>]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/rsh.png
[\CC]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/cancel.png
