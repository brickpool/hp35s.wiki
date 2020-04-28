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

LINE  | DATA                | OPERATIONS                      | DISPLAY | REMARKS
----- | ------------------- | ------------------------------- | ------- | --------------------------------
1     |                     | ![\<+] `DISPLAY` ![\<+] `9'xiy` |         | Display Mode x+&iscr;y
2     | m<sub>k</sub>       | ![\+>] ![\Gh]                   |         | Perform 2-3 for k=1,2,&hellip;,n
3     | &theta;<sub>k</sub> | `+`                             | V       | as x+&iscr;y 

[\Gh]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/theta.png
[\<+]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/lsh.png
[\+>]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/rsh.png
