Machine Related Operations
==========================

- [Conversions](#65-70)
  - [Centigrade to Fahrenheit](#65)
  - [Fahrenheit to centigrade](#66-1)
  - [Feet and inches to centimeters](#66-2)
  - [Centimeters to feet and inches](#67-1)
  - [Gallons to liters](#67-2)
  - [Liters to gallons](#68-1)
  - [Miles to kilometers](#68-2)
  - [Kilometers to miles](#69-1)
  - [Pounds to kilograms](#69-2)
  - [Kilograms to pounds](#70)


>Source: HP-45 Applications Book (HP 00045-90320 Rev. B Reorder 00045-66001,
Dec 1974)

---

<a name="65-70"></a>
Conversations
=============

***Repetitive use of formulas with two constants***

_Note:_  
The technique used here is storing constants (in register A, B, ...), after
which the formulas can be used repeatedly.

<a name="65"></a>
Centigrade to Fahrenheit
------------------------

_Formula:_

<div align="center">
a °C &rarr; b °F
</div>

where

b = <sup>9</sup>&frasl;<sub>5</sub>&middot;a + 32

_Examples:_

a     | b
----- | -------
-30   | -22.00
0     | 32.00
28    | 82.40
100   | 212.00
539   | 1002.20


LINE  | DATA  | OPERATIONS    | DISPLAY | REMARKS
----- | ----- | ------------- | ------- | -------------------
1     | a     | ![\<+] `→°F`  | b       | Stop. For new case,
&nbsp;|       |               |         | go to 1


<a name="66-1"></a>
Fahrenheit to centigrade
------------------------

_Formula:_

<div align="center">
b °F &rarr; a °C
</div>

where

a = <sup>5</sup>&frasl;<sub>9</sub>&middot;b - 32

_Examples:_

b     | a
----- | -------
-460  | -273.33
-40   | -40.00


LINE  | DATA  | OPERATIONS    | DISPLAY | REMARKS
----- | ----- | ------------- | ------- | -------------------
1     | b     | ![\+>] `→°C`  | a       | Stop. For new case,
&nbsp;|       |               |         | go to 1


<a name="66-2"></a>
Feet and inches to centimeters
------------------------------

_Formula:_

<div align="center">
1 foot = 12 inches<br />
1 inch = 2.54 cm
</div>

_Examples:_

4'8" = 142.24 cm  
5'5" = 165.10 cm  
6'3" = 190.50 cm  

LINE  | DATA  | OPERATIONS                      | DISPLAY | REMARKS
----- | ----- | ------------------------------- | ------- | -------------------
1     |       | `1` `2` `ENTER` `ENTER` `ENTER` |         | 
2     |       | ![\CC]                          |         | 
3     | Ft    | `×`                             |         | 
4     | In    | `+` ![\+>] `→cm`                | Cm      | Stop. For new case,
&nbsp;|       |                                 |         | go to 2


<a name="67-1"></a>
Centimeters to feet and inches
------------------------------

_Examples:_

164 cm = 5'4.57"  
180 cm = 5'10.87"  

LINE  | DATA  | OPERATIONS                          | DISPLAY | REMARKS
----- | ----- | ----------------------------------- | ------- | -------------------
1     |       | `1` `2` ![\+>] `STO` `A`            |         | 
2     |       | ![\+>] `→cm` `1/x` `ENTER` `ENTER`  |         | 
3     |       | `ENTER`                             |         | 
4     |       | ![\CC]                              |         | 
5     | Cm    | `×` `ENTER` ![\<+] `INTG` `6'IP`    | Feet    | 
6     |       | `-` `RCL` `A` `×`                   | Inches  | Stop. For new case,
&nbsp;|       |                                     |         | go to 4


<a name="67-2"></a>
Gallons to liters
-----------------

_Formula:_

<div align="center">
1 gallon = 3.785411784 liters
</div>

_Notation:_

<div align="center">
gal = gallons<br />
ltr = liters
</div>

_Examples:_

<div align="center">
5.3 gal = 20.06 ltr<br />
61.55 gal = 232.99 ltr
</div>

LINE  | DATA  | OPERATIONS  | DISPLAY | REMARKS
----- | ----- | ----------- | ------- | -------------------
1     | gal   | ![\+>] `→l` | ltr     | Stop. For new case,
&nbsp;|       |             |         | go to 1


<a name="68-1"></a>
Liters to gallons
-----------------

_Notation:_

<div align="center">
gal = gallons<br />
ltr = liters
</div>

_Examples:_

<div align="center">
20 ltr = 5.28 gal<br />
232.99 ltr = 61.55 gal
</div>

LINE  | DATA  | OPERATIONS    | DISPLAY | REMARKS
----- | ----- | ------------- | ------- | -------------------
1     | ltr   | ![\<+] `→gal` | gal     | Stop. For new case,
&nbsp;|       |               |         | go to 1


<a name="68-2"></a>
Miles to kilometers
-------------------

_Formula:_

<div align="center">
1 mile = 1.609344 kilometers
</div>

_Notation:_

<div align="center">
mi = miles<br />
km = kilometers
</div>

_Examples:_

<div align="center">
40 mi = 64.37 km<br />
12.34 mi = 19.86 km
</div>

LINE  | DATA  | OPERATIONS    | DISPLAY | REMARKS
----- | ----- | ------------- | ------- | -------------------
1     | mi    | ![\+>] `→km`  | km      | Stop. For new case,
&nbsp;|       |               |         | go to 1


<a name="69-1"></a>
Miles to kilometers
-------------------

_Notation:_

<div align="center">
mi = miles<br />
km = kilometers
</div>

_Examples:_

<div align="center">
65 km = 40.39 mi<br />
24.44 km = 15.19 mi
</div>

LINE  | DATA  | OPERATIONS      | DISPLAY | REMARKS
----- | ----- | --------------- | ------- | -------------------
1     | km    | ![\<+] `→MILE`  | mi      | Stop. For new case,
&nbsp;|       |                 |         | go to 1


<a name="69-2"></a>
Pounds to kilograms
-------------------

_Formula:_

<div align="center">
1 pound = 0.45359237 kilograms
</div>

_Notation:_

<div align="center">
lb = pounds<br />
kg = kilograms
</div>

_Examples:_

<div align="center">
150 lb = 68.04 kg<br />
120.5 lb = 54.66 kg
</div>

LINE  | DATA  | OPERATIONS    | DISPLAY | REMARKS
----- | ----- | ------------- | ------- | -------------------
1     | lb    | ![\+>] `→kg`  | kg      | Stop. For new case,
&nbsp;|       |               |         | go to 1


<a name="70"></a>
Kilograms to pounds
-------------------

_Notation:_

<div align="center">
lb = pounds<br />
kg = kilograms
</div>

_Examples:_

<div align="center">
60 kg = 132.28 lb<br />
51.34 kg = 113.l9 lb
</div>

LINE  | DATA  | OPERATIONS    | DISPLAY | REMARKS
----- | ----- | ------------- | ------- | -------------------
1     | kg    | ![\<+] `→lb`  | lb      | Stop. For new case,
&nbsp;|       |               |         | go to 1


[\<+]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/lsh.png
[\+>]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/rsh.png
[\CC]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/cancel.png
