<a name="7"></a>
Umgang mit dem Stapel
=====================

- [7 Umgang mit dem Stapel](#7)
  - [7-1 X operiert auf REGX](#7-1)
  - [7-2 Inhalt von X bei gelöschtem Flag mit/durch Konstante multiplizieren/dividieren](#7-2)
  - [7-3 REGX-REGY ins X-Register bei unverändertem Y-Register](#7-3)
  - [7-4 eqn REGX, REGY, REGZ oder REGT](#7-4)
  - [7-5 Den Inhalt von REGX in '1' ändern, ohne den Stapel zu beeinflussen](#7-5)
  - [7-6 REGX und REGY durch 10 dividieren](#7-6)
  - [7-7 Stapel-Analyse ("SA")](#7-7)
  - [7-8 Automatischer Blick in den Stapel ("ST")](#7-8)
  - [7-9 Stapel-Austausch, -Ablage und -Rückruf ("STX", "STS" & "STR")](#7-9)
  - [7-10 Indirektes Ablegen und Rückrufen des Stapelinhaltes ("SM" & "MS")](#7-10)
  - [7-11 Stapel-Umordnungen ("STACK")](#7-11)
  - [7-12 REGX*REGY oder REGX+REGY ohne Veränderung von REGX, REGZ, REGT](#7-12)

---


<a name="7-1"></a>
7-1 X operiert auf REGX
-----------------------

Alle folgenden Tipps nutzen die Variable `X` als Zwischenspeicher für das
X-Register REGX.

`STO+ X` (mit `STO X`, `x<> X`) verdoppelt den Inhalt von REGX. Es ist (auf dem
HP-35s) nicht schneller als `2`, `*`, verbraucht aber 32 Bytes weniger und lässt
den Rest des Stapels unberührt.

```assembly
STO X
STO+ X
x<> X
```

`STO- X` (mit `STO X`, `x<> X`) wirkt wie `CLx`, veranlasst aber die Anhebung
des Stapels bei der nächsten Eingabe; es verbraucht (auf dem HP-35s) jedoch 6
Bytes mehr.

```assembly
STO X
STO- X
x<> X
```

`STO* X` (mit `STO X`, `x<> X`) wirkt wie `eqn 'REGX^2'`, verbraucht (auf dem
HP-35s) 29 Bytes weniger, lässt aber Variable X nicht unberührt.

```assembly
STO X
STO* X
x<> X
```

`STO/ X` (mit `STO X`, `x<> X`) ersetzt den Inhalt von REGX durch `1` (solange
REGX <> 0 ist) und lässt den Rest des Stapels unversehrt, verbraucht (auf dem
HP-35s) 29 Bytes weniger, lässt aber Variable X nicht unberührt.

```assembly
STO X
STO/ X
x<> X
```


>Quelle: Valentin Albillo (4747).


<a name="7-2"></a>
7-2 Inhalt von X bei gelöschtem Flag mit/durch Konstante multiplizieren/dividieren
----------------------------------------------------------------------------------

gute Lösung:

```assembly
  FS? 0
    GTO @14
  5
  *             ; oder /
@14:
```

bessere Lösung:  
(für HP-41, jedoch nicht für HP-35s: braucht 3 Bytes mehr)

```assembly
5
FS? 0         ; FC? 00, *
  GTO @00
  *           ; oder /
  @00:
FS? 0
  Rv
```

beste Lösung:  
(letzte Lösung mit der Beschränkung auf positive Konstanten, denn beim
HP-41 liefert der Befehl 'SIGN' für das Argument 0 den Wert 1 statt 0).

```assembly
5
FS? 0
  SGN
*             ; oder /
```

>Quelle: Bill Kolb (265)


<a name="7-3"></a>
7-3 REGX-REGY ins X-Register bei unverändertem Y-Register
---------------------------------------------------------

a) `%CHG`, `%`; Rundungsfehler sind möglich.

```assembly
%CHG
%
```

b) `RCL Y`, `-`; der Inhalt von REGT geht verloren.  
(diese Variante braucht auf dem HP-35s 35 Bytes mehr als Variante a)

```assembly
eqn 'REGY'
-
```

>Quelle: Joseph Horn (1537) (PPC CJ, V7N4P13).



<a name="7-4"></a>
7-4 eqn REGX, REGY, REGZ oder REGT
----------------------------------

Alle 4 Funktionen belegen auf dem HP-35s jeweils 38 Bytes

`eqn 'REGX'` wirkt wie `ENTER` (XYZT => XXYZ), doch wird
beim nächsten Eintrag der Stapel angehoben.

```assembly
eqn 'REGX'
```

`eqn 'REGY'` wirkt ähnlich wie `x<>y` (XYZT => YXYZ) doch geht REGT verloren.

```assembly
eqn 'REGY'
```

`eqn 'REGZ'` (XYZT+ ZXYZ) beseitigt ebenfalls den Inhalt von REGT.

```assembly
eqn 'REGZ'
```

`eqn 'REGT'` wirkt wie `R^` (XYZT => TXYZ), ausser nach einem `ENTER` oder
`CLx`, wonach der Inhalt von REGX überschrieben wird. - Vgl. auch [7-11](#7-11).

```assembly
eqn 'REGT'
```


<a name="7-5"></a>
7-5 Den Inhalt von REGX in '1' ändern, ohne den Stapel zu beeinflussen
----------------------------------------------------------------------

`STO X`, `STO/ X`, `x<> X` bewirkt das Beabsichtigte für jede Zahl ausser für
`0`, ersetzt aber den Inhalt von der Variable X durch das Ergebnis von
`STO/ X`. - Vgl. auch [7-1](#7-1).

```assembly
STO X
STO/ X
x<> X
```

`SGN`, `ABS` ändert _jede_ Zahl (<> `0`) in `1`, braucht X nicht und und
benötigt (auf dem HP-35s) 3 Bytes weniger.

```assembly
SGN
ABS
```

`CLx`, `!` (Fakultät von 0 gleich 1) generiert die Zahl `1` im REGX, ohne den
Rest zu beeinflussen.

```assembly
CLx
!
```

>Quelle: PPC Melbourne Chapter.
>Ergänzung: J.Schneider


<a name="7-6"></a>
7-6 REGX und REGY durch 10 dividieren
-------------------------------------

ordinär:

```assembly
10
/
x<>y
LASTx
/
x<>y
```

elegant:  
(gilt nicht für den HP-35s, da es 9 Bytes mehr braucht und das Listung ist
länger)

```assembly
10
; STO/ Z
  STO Z
  Rv
  Rv
  RCL/ Z
  STO Z
  Rv
  Rv
/
```


<a name="7-7"></a>
7-7 Stapel-Analyse ("SA")
-------------------------
Die Routine "SA" kann dazu benutzt werden, die Wirkung einer anderen Routine auf
den Stapel sichtbar zu machen. Zunächst `XEQ A`, dann die zu testende Routine
(z.B. `LASTx`, `STO T`, `x<>y`) ausführen. Anschliessend Stapel betrachten (mit
`VIEW X, Y, Z, T`). "SA" (für den HP-35s) benutzt das Variablen `X`, `Y`, `Z`
und `T`. - Vgl. auch [7-11](#7-11).

```assembly
LBL A
  R^
  STO T
  R^
  STO Z
  R^
  STO Y
  R^
  STO X
RTN
```

>LN=30


<a name="7-8"></a>
7-8 Automatischer Blick in den Stapel ("ST")
--------------------------------------------
`XEQ T`, und zwar zu beliebigem Zeitpunkt, um den Inhalt des Stapels, zu
betrachten. "ST" benutzt (für den HP-35s) temporär Variablen.

```assembly
LBL T
  x<> X
  VIEW X
  PSE
  x<> X
  Rv
  x<> Y
  VIEW Y
  PSE
  x<> Y
  Rv
  x<> Z
  VIEW Z
  PSE
  x<> Z
  Rv
  x<> T
  VIEW T
  PSE
  x<> T
  Rv
RTN
```
>LN=66

>Quelle: Bruce Clark (5795).


<a name="7-9"></a>
7-9 Stapel-Austausch, -Ablage und -Rückruf ("STX", "STS" & "STR")
-----------------------------------------------------------------

"STX" (Aufruf `XEQ X`) vertauscht die Inhalte von REGX, REGY, REGZ und REGT mit
denen der Variablen (-24)..(-26), (-20).

```assembly
LBL X
  x<> X
  Rv
  x<> Y
  Rv
  x<> Z
  Rv
  x<> T
  Rv
RTN
```
>LN=30

"STS" (Aufruf `XEQ S`) legt die Inhalte von REGX bis REGT in (-24)..(-26), (-20)
ab.

```assembly
LBL S
  STO X
  Rv
  STO Y
  Rv
  STO Z
  Rv
  STO T
  Rv
RTN
```
>LN=30

"STR" (Aufruf `XEQ R`) bring die Inhalte der Variablen (-24)..(-26), (-20) nach
REGX bis REGT.

```assembly
LBL R
  RCL T
  RCL Z
  RCL Y
  RCL X
RTN
```
>LN=18

>Quelle: Bill Carter (2998) (PPC CJ, V7N7P15).


<a name="7-10"></a>
7-10 Indirektes Ablegen und Rückrufen des Stapelinhaltes ("SM" & "MS")
----------------------------------------------------------------------

"SM" (Aufruf `XEQ S`) legt den Inhalt des Stapels (X, Y, Z, und T) in den
4-Variablen-Block, der durch den Wert in (1)..(4) bestimmt wird. Der Inhalt des
Stapels geht jedoch verloren (kann aber mit dem folgenden "MS" wiedergewonnen
werden).

"MS" (Aufruf `XEQ M`) ruft den Inhalt des durch den Wert in (1)..(4) bestimmten
4-Variablen-Blocks in den Stapel zurück, und zwar in der Ordnung X, Y, Z und T.
"MS" kann insbesondere nach einem zuvor erfolgten "SM" aufgerufen werden. 

```assembly
LBL S
  STO I
  CLx
  1
  x<> I
  XEQ C001      ; REGX, STO (1)
  XEQ C001      ; REGY, STO (2)
  XEQ C001      ; REGZ, STO (3)
  XEQ C001      ; REGT, STO (4)
RTN
```
>LN=31

```assembly
LBL C
  STO (I)
  Rv
  1
  STO+ I
  Rv
RTN
```
>LN=22

```assembly
LBL M
  4
  STO I
  RCL (I)       ; RCL (4), REGT
  DSE I
  RCL (I)       ; RCL (3), REGZ
  DSE I
  RCL (I)       ; RCL (2), REGY
  DSE I
  RCL (I)       ; RCL (1), REGX
RTN
```
>LN=34

>Quelle: PPC CJ, V7N10P7 (PPC ROM).


<a name="7-11"></a>
7-11 Stapel-Umordnungen ("STACK")
---------------------------------

Diese Routine kann dazu benutzt werden, die Wirkung verschiedener Kombinationen
von Stapelfunktionen (`x<>y`, `ENTER`, `Rv` usw.) zu beobachten. `XEQ V` zeigt
**X-Y-Z-T** an und füllt die jeweiligen Stapelregister mit ihren Namen. Dann
werden die Stapel-Funktionen aufgerufen. Anschließend zeigt `R/S` ihre Wirkung
(z.B. **YXZT** nach einem `x<>y`). Mit `R/S` beginnt man von vorn.
>Quelle: John Dearing (2791). - Vgl. auch [7-7](#7-7).

_Spielart 1_: ist mit dem HP-35s nicht möglich

_Spielart 2_: Wenn Sie die Wirkung auf den Stapel einzelschrittweise verfolgen
wollen, ersetzen Sie Zeile 43 (`RTN`) durch `GTO V001`. Dann können Sie im
Anschluss an jeden einzelnen Befehl aus einer Folge von Stapelfunktionen die
neue Zusammensetzung mit `R/S` abrufen.

Die folgende Tabelle gibt Ihnen einige Möglichkeiten an die Hand, den Stapel
nach Wunsch umzuordnen. Die Funktionen, die zur Umordnung benutzt werden können,
sind: `R^`, `Rv`, `ENTER`, `x<>y`. In den meisten Fällen gibt es mehrere
gangbare Wege, eine bestimmte Neuordnung zu erreichen. Gewöhnlich wählt man den
_Tastenärmsten_ Weg, also z.B. `Rv`, `Rv` (2 Taste) statt `R^`, `R^` (4 Tasten).

```
--------------------------------
XYZT  (Ausgangsordnung)
YXZT  x<>y
ZYXT  x<>y, Rv, Rv, x<>y, Rv
TXYZ  R^
--------------------------------
XYTZ  Rv, Rv, x<>y, Rv, Rv
YXTZ  x<>y, Rv, Rv, x<>y, Rv, Rv
ZXTY  x<>y, Rv, x<>y
TXZY  Rv, x<>y, Rv, Rv
--------------------------------
XZYT  Rv, x<>y, R^
YZXT  R^, x<>y, Rv, Rv
ZXYT  Rv, Rv, x<>y, Rv
TYXZ  x<>y, R^
--------------------------------
XZTY  x<>y, Rv
YZTX  Rv
ZYTX  Rv, x<>y
TYZX  R^, x<>y, Rv
--------------------------------
XTYZ  R^, x<>y
YTXZ  Rv, x<>y, Rv
ZTXY  Rv, Rv
XTZY  x<>y, Rv, Rv, x<>y, R^
--------------------------------
TZXY  Rv, Rv, x<>y
YTZX  Rv, Rv, x<>y, R^
ZTYX  x<>y, Rv, Rv
TZYX  x<>y, Rv, Rv, x<>y
--------------------------------
```

```assembly
LBL V
  ; "X", ASTO X, "Y", ASTO Y, ..., ASTO T
  STO X
  Rv
  STO Y
  Rv
  STO Z
  Rv
  STO T
  Rv
  ; "X-Y-Z-T", PROMPT
  VIEW X
  PSE
  VIEW Y
  PSE
  VIEW Z
  PSE
  VIEW T
  PSE
  ; CLA
  -20
  -26
  -25
  -24
  STOP
  ; ARCL X, ..., AVIEW
  STO I
  VIEW (I)
  x<> (I)
  PSE
  Rv
  STO I
  VIEW (I)
  x<> (I)
  PSE
  Rv
  STO I
  VIEW (I)
  x<> (I)
  PSE
  Rv
  STO I
  VIEW (I)
  x<> (I)
  PSE
  Rv
RTN
```
>LN=141 (269 Bytes)


<a name="7-12"></a>
7-12 REGX*REGY oder REGX+REGY ohne Veränderung von REGX, REGZ, REGT
-------------------------------------------------------------------

`*` (bzw. `+`), `LASTx`, `Rv` multipliziert (bzw. addiert) die Inhalte von
REGX und REGY, ohne den Inhalt vom REGX, REGZ und REGT zu verändern. Im
Vergleich zum HP-41 bedingt nützlich, da der HP-35s kein L Regsiter besitzt ist,
welches beim HP-41 für Kontrollzahlen verwendet werden kann.
>Quelle: Kiyoshi Akima (3456).

```assembly
*             ; +
LASTx
Rv
```
