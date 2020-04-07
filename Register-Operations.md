Register Operations
===================

In the following eighteen routines, x, y, z, t and r<sub>k</sub> denote the
contents of registers X, Y, Z, T and R<sub>k</sub>, respectively. (k = A, B,
&hellip;, Z)

1 Clear stack; retain all storage registers
-------------------------------------------

_xyzt &rarr; 0000_

```
    _.----> lost
t -'_|  .-> T
z -'_|  |-> Z
y -' /  /-> Y
x --'  /--> X
0 ----'
```

LINE  | DATA  | OPERATIONS          | DISPLAY | REMARKS
----- | ----- | ------------------- | ------- | -------
1     |       | `⮣` `CLEAR` `5'STK` |         | 


2 Delete x
----------

(Lower the stack.)

_xyzt &rarr; YZTT_

```
t ------.-> T
z ---._ '-> Z
y --._ '--> Y
x -._ '---> X
     '----> lost
```

LINE  | DATA  | OPERATIONS            | DISPLAY | REMARKS
----- | ----- | --------------------- | ------- | -------
1     |       | `⮣` `CLEAR` `1'X` `+` |         | 


3 Delete y
----------

(Lower that part of the stack above X.)

_xyzt &rarr; XZTT_

```
t ------.-> T
z ---._ '-> Z
y --._ '--> Y
x ----)---> X
      '---> lost
```

LINE  | DATA  | OPERATIONS                    | DISPLAY | REMARKS
----- | ----- | ----------------------------- | ------- | -------
1     |       | `x<>y` `⮣` `CLEAR` `1'X` `+`  |         | 


4 Reverse the stack
-------------------

_xyzt &rarr; TZYX_

```
t --.  .--> T
z --.\/.--> Z
y --'/\'--> Y
x --'  '--> X
```

LINE  | DATA  | OPERATIONS              | DISPLAY | REMARKS
----- | ----- | ----------------------- | ------- | -------
1     |       | `x<>y` `R↓` `R↓` `x<>y` |         | 


5 Fetch t or roll up
--------------------

(Bring t to X, keeping the other operands in the same order).

_xyzt &rarr; TXYZ_

```
t -.   .---> T
z --\-' .--> Z
y ---\-' .-> Y
x ----\-'
       '---> X
```

LINE  | DATA  | OPERATIONS  | DISPLAY | REMARKS
----- | ----- | ----------- | ------- | -------
1     |       | `⮣` `R↑`    |         | 


6 Fetch t to Y
--------------

(Bring t to Y, keeping the other operands in the same order).

_xyzt &rarr; XZTY_

```
t -.   .--> T
z --\-' .-> Z
y ---\-'
      '---> Y
x --------> X
```

LINE  | DATA  | OPERATIONS      | DISPLAY | REMARKS
----- | ----- | --------------- | ------- | -------
1     |       | `⮣` `R↑` `x<>y` |         | 


7 Fetch z
---------

(Bring z to X, keeping the other operands in the same order).

_xyzt &rarr; YZXT_

```
t --------> T
z -.   .--> Z
y --\-' .-> Y
x ---\-'
      '---> X
```

LINE  | DATA  | OPERATIONS            | DISPLAY | REMARKS
----- | ----- | --------------------- | ------- | -------
1     |       | `R↓` `R↓` `x<>y` `R↓` |         | 


8 Copy x into Z and T
---------------------

_xyzt &rarr; XYXX_

```
    __.---> lost
t -' /  .-> T
z --'  /--> Z
y ----/---> Y
x ---'
```

LINE  | DATA  | OPERATIONS                | DISPLAY | REMARKS
----- | ----- | ------------------------- | ------- | -------
1     |       | `ENTER` `ENTER` `R↓` `R↓` |         | 


9 Copy y into Z
---------------

(T is cleared).

_xyzt &rarr; XYY0_

```
0 ----.
    _.-\--> lost
t -' |  '-> T
z --'  .--> Z
y ----'---> Y
x --------> X
```

LINE  | DATA  | OPERATIONS                | DISPLAY | REMARKS
----- | ----- | ------------------------- | ------- | -------
1     |       | `ENTER` `ENTER` `-` `R↓`  |         | 


10 Copy y into Z and T
---------------------

_xyzt &rarr; XYYY_

```
    __.---> lost
t -' /  .-> T
z --'  /--> Z
y ----'---> Y
x --------> X
```

LINE  | DATA  | OPERATIONS                      | DISPLAY | REMARKS
----- | ----- | ------------------------------- | ------- | -------
1     |       | `x<>y` `ENTER` `ENTER` `⮣` `R↑` |         | 


11 Copy y and x into Z and T, respectively
------------------------------------------

(Copy x and y in the reverse stack order, but this is the shortest way to save x
and y in the stack).

_xyzt &rarr; XYYX_

```
    __.---> lost
t -' / .--> T
z --' / .-> Z
y ---/-'--> Y
x --'-----> X
```

LINE  | DATA  | OPERATIONS                        | DISPLAY | REMARKS
----- | ----- | --------------------------------- | ------- | -------
1     |       | `ENTER` `ENTER` `⮣` `CLEAR` `1'X` |         | 
2     |       | `+` `R↓`                          |         | 


12 Copy y and x into T and Z, respectively
------------------------------------------

(Copy x and y in the same stack order to Z and T).

_xyzt &rarr; XYXY_

```
    __.---> lost
t -' / .--> T
z --' / .-> Z
y ---'-/--> Y
x ----'---> X
```

LINE  | DATA  | OPERATIONS                        | DISPLAY | REMARKS
----- | ----- | --------------------------------- | ------- | -------
1     |       | `ENTER` `ENTER` `⮣` `R↑` `ENTER`  |         | 
2     |       | `R↓` `x<>y`                       |         | 


13a Swap x and r<sub>k</sub> (z into T)
---------------------------------------

(Exchange x and r<sub>k</sub>, t is lost), where k = A, B, &hellip;, Z.

_xyzt &rarr; RYZZ_

```
     _.---> lost
t --'  .--> T
z ----'---> Z
y --------> Y
x ---._.--> X
rk --' '--> Rk
```

LINE  | DATA  | OPERATIONS            | DISPLAY | REMARKS
----- | ----- | --------------------- | ------- | -----------------
1     |       | `RCL`                 |         | k is an alpha and
2     | k     | `x<>y` `⮣` `STO`      |         | A &le; k &le; Z
3     | k     | `⮣` `CLEAR` `1'X` `+` |         | 


13b Swap x and r<sub>k</sub>
----------------------------

(Exchange x and r<sub>k</sub>, t is retained), where k = A, B, &hellip;, Z.

_xyzt &rarr; RYZT_

```
t --------> T
z --------> Z
y --------> Y
x ---._.--> X
rk --' '--> Rk
```

LINE  | DATA  | OPERATIONS  | DISPLAY | REMARKS
----- | ----- | ----------- | ------- | -----------------
1     |       | `⮢` `x≶`    |         | k is an alpha and
2     | k     |             |         | A &le; k &le; Z


14 Swap y and z
---------------

_xyzt &rarr; XZYT_

```
t --------> T
z ---._.--> Z
y ---' '--> Y
x --------> X
```

LINE  | DATA  | OPERATIONS            | DISPLAY | REMARKS
----- | ----- | --------------------- | ------- | -------
1     |       | `R↓` `x<>y` `⮣` `R↑`  |         | 


15 Swap z and t
---------------

_xyzt &rarr; XYTZ_

```
t ---._.--> T
z ---' '--> Z
y --------> Y
x --------> X
```

LINE  | DATA  | OPERATIONS                  | DISPLAY | REMARKS
----- | ----- | --------------------------- | ------- | -------
1     |       | `R↓` `R↓` `x<>y` `R↓` `R↓`  |         | 


16 Swap x and t
---------------

_xyzt &rarr; TYZX_

```
t --.   .--> T
z ---\-/---> Z
y ---/-\---> Y
x --'   '--> X
```

LINE  | DATA  | OPERATIONS                  | DISPLAY | REMARKS
----- | ----- | --------------------------- | ------- | -------
1     |       | `R↓` `R↓` `x<>y` `R↓` `R↓`  |         | 


17 Swap x and z
---------------

(Reverse contents of X, Y, Z)

_xyzt &rarr; ZYXT_

```
t ---------> T
z --.   .--> Z
y --->-<---> Y
x --'   '--> X
```

LINE  | DATA  | OPERATIONS                    | DISPLAY | REMARKS
----- | ----- | ----------------------------- | ------- | -------
1     |       | `x<>y` `R↓` `R↓` `x<>y` `R↓`  |         | 


18 Swap y and t
---------------

(Reverse contents of Y, Z, T)

_xyzt &rarr; ZYXT_

```
t --.   .--> T
z --->-<---> Z
y --'   '--> Y
x ---------> X
```

LINE  | DATA  | OPERATIONS                    | DISPLAY | REMARKS
----- | ----- | ----------------------------- | ------- | -------
1     |       | `R↓` `x<>y` `R↓` `R↓` `x<>y`  |         | 

