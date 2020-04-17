Miscellany
==========

- [Weekday](#213)
  - Day of the week for any date since September 14, 1752


>Source: HP-45 Applications Book (HP 00045-90320 Rev. B Reorder 00045-66001,
Dec 1974)

---


<a name="213"></a>
Weekday
=======

Day of the week for any date since September 14, 1752
-----------------------------------------------------

d = day of month

m = month, with January and February beeing the 13<sup>th</sup> and
14<sup>th</sup> months of the previous year.

y = year (4 digits)


Weekday = (d + n<sub>1</sub> + n<sub>2</sub> - n<sub>3</sub> + n<sub>4</sub>)
mod 7

where
n<sub>1</sub> = Int(<sup>13</sup>&frasl;<sub>5</sub>&middot;(m + 1))  
n<sub>2</sub> = Int(<sup>5</sup>&frasl;<sub>4</sub>&middot;y)  
n<sub>3</sub> = Int(<sup>y</sup>&frasl;<sub>100</sub>)  
n<sub>4</sub> = Int(<sup>y</sup>&frasl;<sub>400</sub>)  
Int is "integer part of".

_Output is read as follows:_  
0 - Saturday  
1 - Sunday  
2 - Monday  
3 - Tuesday  
4 - Wednesday  
5 - Thursday  
6 - Friday  

_Example:_  
On what day was February 29, 1972?

_Answer:_  
Tuesday (d=29, m=2, y=1972)

LINE  | DATA  | OPERATIONS                    | DISPLAY       | REMARKS
----- | ----- | ----------------------------- | ------------- | -----------------------------------------------
1     | d     | `ENTER`                       |               | 
2     | m     | `ENTER`                       |               | 
3     | y     | ![\+>] `STO` `A` `R↓` `ENTER` |               | 
4     |       | `1/x` `0` `.` `5` `+`         |               | 
5     |       | ![\<+] `INTG` `6'IP`          | f             | f is 1 if January or February, otherwise 0
6     |       | ![\+>] `STO` `-` `A`          |               | January and February beeing the 13<sup>th</sup>
7     |       | `1` `2` `×` `+`               |               | and 14<sup>th</sup> months of the previous year
8     |       | `1` `+` `1` `3` `×`           |               | 
9     |       | `5` `÷`                       | E<sub>1</sub> | Let e<sub>1</sub>=integer part of E<sub>1</sub> 
10    |       | ![\<+] `INTG` `6'IP`          | e<sub>1</sub> |
11    |       | `+` ![\<+] `x≶` `A` `ENTER`   |               | 
12    |       | `ENTER` `ENTER` `5` `×` `4`   |               | 
13    |       | `÷`                           | E<sub>2</sub> | Let e<sub>2</sub>=integer part of E<sub>2</sub>
14    |       | ![\<+] `INTG` `6'IP`          | e<sub>2</sub> |
15    |       | `RCL` `A` `+`                 |               | For 20<sup>th</sup> century date,
&nbsp;|       |                               |               | go to 23
16    |       | ![\+>] `STO` `A` `R↓` `1`     |               | 
17    |       | `0` `0` `÷`                   | E<sub>3</sub> | Let e<sub>3</sub>=integer part of E<sub>3</sub>
18    |       | ![\<+] `INTG` `6'IP`          | e<sub>3</sub> |
19    |       | ![\+>] `STO` `-` `A` `R↓`     |               |
20    |       |  `4` `0` `0` `÷`              | E<sub>4</sub> | Let e<sub>4</sub>=integer part of E<sub>4</sub>
21    |       | ![\<+] `INTG` `6'IP`          | e<sub>4</sub> |
22    |       | `RCL` `A` `+`                 |               | Go to 24
&nbsp;|       |                               |               | 
23    |       | `6` `+`                       |               | 
24    |       | `7` `RMDR`                    | w             | Remainder part of the integer division by 7


[\<+]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/lsh.png
[\+>]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/rsh.png
