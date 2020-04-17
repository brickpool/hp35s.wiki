Geometry and Trigonometry
=========================

- [Angle Conversation](#17-20)
  - [Bearing to azimuth](#18)
  - [Azimuth to bearing](#19-1)
  - [Radians to degrees](#19-2)
  - [Degrees to radians](#19-3)
  - [Mils to degrees](#19-4)
  - [Degrees to mils](#19-5)
  - [Grads to degrees](#20-1)
  - [Degrees to grads](#20-2)


>Source: HP-45 Applications Book (HP 00045-90320 Rev. B Reorder 00045-66001,
Dec 1974)

---

<a name="17-20"></a>
Angle Conversation
==================

<a name="18"></a>
Bearing to azimuth
------------------

_Note:_ x = bearing

_Example:_  
S 42.6°E = 137.40° = 137°24'

LINE  | DATA  | OPERATIONS                | DISPLAY | REMARKS
----- | ----- | ------------------------- | ------- | ---------------------------
1     | x     | `MODE` `1'DEG`            |         | If x is in decimal degrees,
&nbsp;|       |                           |         | go to 3
2     |       | ![\<+] `HMS→`             | D       |
3     |       |                           |         | If Sx° E, go to 4,
&nbsp;|       |                           |         | If Sx° W, go to 5,
&nbsp;|       |                           |         | If Nx° W, go to 6,
&nbsp;|       |                           |         | If Nx° E, go to 7.
4     |       | `1` `8` `0` `x<>y` `-`    |         | Go to 7
&nbsp;|       |                           |         |
5     |       | `1` `8` `0` `+`           |         | Go to 7
&nbsp;|       |                           |         |
6     |       | `+/-` `ENTER` `3` `6` `0` |         | Go to 7
&nbsp;|       | `+`                       |         |
7     |       |                           |         | For degrees, minutes,
&nbsp;|       |                           |         | seconds, go to 8.
&nbsp;|       |                           |         | Otherwise, stop.
8     |       | ![\+>] `→HMS`             |         |


<a name="19-1"></a>
Azimuth to bearing
------------------

_Note:_ x = azimuth

_Method:_  
If 0 < x < 90°, convert to ND°E  
If 90 < x < 180°, convert to SD°E  
If 180 < x < 270°, convert to SD°W  
If 270 < x < 360°, convert to ND°W  

_Example:_  
226°23' = S46,38°W = S46°23'W

LINE  | DATA  | OPERATIONS              | DISPLAY | REMARKS
----- | ----- | ----------------------- | ------- | ---------------------------
1     | x     | `MODE` `1'DEC`          |         | If x is in decimal degrees,
&nbsp;|       |                         |         | go to 3
2     |       | ![\<+] `HMS→`           | D       |
3     |       |                         |         | If 0 < x < 90, go to 7,
&nbsp;|       |                         |         | If 90 < x < 180, go to 4,
&nbsp;|       |                         |         | If 180 < x < 270, go to 5,
&nbsp;|       |                         |         | If 270 < x < 360, go to 6.
4     |       | `1` `8` `0` `x<>y` `-`  | D       | Go to 7
&nbsp;|       |                         |         |
5     |       | `1` `8` `0` `-`         | D       | Go to 7
&nbsp;|       |                         |         |
6     |       | `3` `6` `0` `+` `+/-`   | D       | Go to 7
7     |       |                         |         | For degrees, minutes,
&nbsp;|       |                         |         | seconds, go to 8.
&nbsp;|       |                         |         | Otherwise, stop.
8     |       | ![\+>] `→HMS`           |         |


<a name="19-2"></a>
Radians to degrees
------------------
_Note:_ x = input data in radians

_Example:_  
1. 1 radians = 57,30° (To see full display, press ![\<+] `DISPLAY` `4'ALL`)
2. <sup>3</sup>&frasl;<sub>4</sub> &pi; radians = 135°

LINE  | DATA  | OPERATIONS    | DISPLAY | REMARKS
----- | ----- | ------------- | ------- | -------
1     | x     | ![\+>] `→DEG` |         | 


<a name="19-3"></a>
Degrees to radians
------------------
_Note:_ x = input data in degrees

_Example:_  
1. 1° = 0.02 radians (To see full display, press ![\<+] `DISPLAY` `4'ALL`)
2. 266° = 4.64° radians

LINE  | DATA  | OPERATIONS    | DISPLAY | REMARKS
----- | ----- | ------------- | ------- | -------
1     | x     | ![\<+] `→RAD` |         | 


<a name="19-4"></a>
Mils to degrees
---------------
_Example:_ 1571 mils = 90°

LINE  | DATA  | OPERATIONS          | DISPLAY | REMARKS
----- | ----- | ------------------- | ------- | -------
1     | x     | ![\+>] `→DEG`       |         | 
2     |       | `1` `0` `0` `0` `÷` |         | 

>One circle has 6283 mils.  
>The US use 6400 divisions instead.  
>The Russians use 6000 mil divisions.  
>The French use 6280 mils, the Swedens use 6300 mils.


<a name="19-5"></a>
Degrees to mils
---------------
_Note:_ x = input data in degrees

_Example:_ 90° = 1571 mils

LINE  | DATA  | OPERATIONS          | DISPLAY | REMARKS
----- | ----- | ------------------- | ------- | -------
1     | x     | ![\<+] `→RAD`       |         | 
2     |       | `1` `0` `0` `0` `×` |         | 


<a name="20-1"></a>
Grad to degrees
---------------
_Note:_ x = input data in grads

_Example:_ 300 grads = 270°

LINE  | DATA  | OPERATIONS          | DISPLAY | REMARKS
----- | ----- | ------------------- | ------- | -------
1     | x     | `ENTER` `.` `9` `×` |         | 


<a name="20-2"></a>
Degrees to grad
---------------
_Note:_ x = input data in degrees

_Example:_ 360° = 400 grads

LINE  | DATA  | OPERATIONS          | DISPLAY | REMARKS
----- | ----- | ------------------- | ------- | -------
1     | x     | `ENTER` `.` `9` `÷` |         | 


[\<+]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/lsh.png
[\+>]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/rsh.png
