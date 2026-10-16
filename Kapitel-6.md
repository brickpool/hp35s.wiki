<a name="6"></a>
Flags
=====

- [6 Flags](#6)
  - [6-1 Flagschaltungen "FT"](#6-1)
  - [6-2 Flag setzen oder löschen in Abhängigkeit vom Wert in X](#6-2)
  - [6-3 Massenlöschung von Flags ("CFX" & "CFA")](#6-3)
  - [6-5 Blick auf die Flags ("VF")](#6-5)
  - [6-7 Rücksetzen der Flags ("RF")](#6-7)
  - [6-8 Massensteuerung von Flags](#6-8)
  - [6-17 'Logisches Und' und 'logisches Oder' für bedingte Verzweigungen](#6-17)
  - [6-18 Flag-Abfragen, welche als HP-35s Befehl nicht zur Verfügung stehen](#6-18)


>Quelle: Tricks, Tips und Routinen für Taschenrechenr der Serie HP-41,
Heldermann Verlag Berlin, ISBN 3-88538-801-4

---


<a name="6-1"></a>
6-1 Flagschaltungen "FT"
------------------------

Die Befehlsfolge `FC?C <nm>, SF <nm>` setzt ein Flag, wenn es gelöscht war und
löscht es, wenn es gesetzt war. Sie kann auf einem HP-35s nicht gewinnbringend
eingesetzt werden.

Die Umsetzung erfolgt mit `GTO` (Methode 4) in Zusammenhang mit den
Flag-Befehlen `FS?`, `SF`, `CF`, bewahrt andere Flags, Stapel und Register,
benötigt 5 Schritte auf dem HP-35s.

```assembly
@IF:
  FS? 0       ; (FLAG0 .EQ. 0)
  GTO @ELSE
@THEN:
  SF 0
  GTO @END_IF
@ELSE:
  CF 0
@END_IF:
```

"FT" (Aufruf `XEQ T`) schaltet das Flag, dessen Nummer (0-4) in X Register
liegt, um: `LBL "FT", FC?C IND X, SF IND X, RTN`.

Eine _direkte_ Übersetzung ist nicht möglich, da die Flag-Befehle vom HP-35s
keine indirekte Adressierung unterstützen. Die "FT" Umsetzung nutzt den Stapel
(Methode 2), die Statistikregister (Kontrollzahl `n`), und die Variable `T` zur
Sicherung von Register T.

```assembly
FT:
LBL T
  R^
  STO T
  CLZ
@0:
  CLx
  x!=y?
    GTO @1
  FS? 0
    !
  SF 0
  x!=0?
    CF 0
@1:
  Z+
  x!=y?
    GTO @2
  FS? 1
    CLx
  SF 1
  x=0?
    CF 1
@2:
  Z+
  x!=y?
    GTO @3
  FS? 2
    CLx
  SF 2
  x=0?
    CF 2
@3:
  Z+
  x!=y?
    GTO @4
  FS? 3
    CLx
  SF 3
  x=0?
    CF 3
@4:
  Z+
  x!=y?
    GTO @5
  FS? 4
    CLx
  SF 4
  x=0?
    CF 4
@5:
  ; ...
  CLx
  CLZ
  x<> T
  Rv
RTN
```

> Quelle: Ron Knapp (618) (PPC J, V6N5T6) & Jake Schwartz (1820) (PPC J, V6N8P26).  
> Quelle: Thibault [96174](https://hpmuseum.org/forum/thread-10589-post-96174.html#pid96174)


<a name="6-2"></a>
6-2 Flag setzen oder löschen in Abhängigkeit vom Wert in X
----------------------------------------------------------

```assembly
SF 1
  x=0?
CF 1
```

>Quelle: Bill Kolb (265) (BP 67/97).


<a name="6-3"></a>
6-3 Massenlöschung von Flags ("CFX" & "CFA")
--------------------------------------------

"CFX" löscht den durch die im X Regsiter liegende Kontrollzahl 'abc.lmn'
bestimmten 'Block' von Flags, z.B. die Flags 1-3 durch `1.003`, `XEQ X`.  
"CFA" (Aufruf mit `XEQ A`) stellt 0.011 voran, um die Flags 0-11 zu löschen. Der
Inhalt von Variable `X` und Register T (sowie das Z Regsiter bei "CFA") gehen
verloren.

Eine einfache Übersetzung der HP-41 Befehlsfolge
`LBL "CFA", .025, LBL "CFX", CF IND X, ISG X, GTO "CFX", RDN, RTN` ist für den
HP-35s nicht möglich, der direkte Einsatz von `CF` ist oft effizienter (Vgl.
auch [6-7](6-7)).

```assembly
CFA:
LBL A
  0.011

CFX:
LBL X
  STO X

  ; CONTINUE
  @10:
    CLx
    RCL X
    IP
    ENTER

    CLx
    CLZ
    x=y?
      CF 0
    Z+
    x=y?
      CF 1
    Z+
    x=y?
      CF 2
    Z+
    x=y?
      CF 3
    Z+
    x=y?
      CF 4
    Z+
    x=y?
      CF 5
    Z+
    x=y?
      CF 6
    Z+
    x=y?
      CF 7
    Z+
    x=y?
      CF 8
    Z+
    x=y?
      CF 9
    Z+
    x=y?
      CF 10
    Z+
    x=y?
      CF 11

    Rv
    ISG X       ; X=X+1
  GTO @10       ; IF (X .LT. REGX) GOTO CONTINUE

  CLZ
  Rv
RTN
```
> LBL A, LN=11  
> LBL X, LN=84

>Quelle: William Cheeseman (4381) (PPC CJ, V7N5P7).


<a name="6-5"></a>
6-5 Blick auf die Flags ("VF")
------------------------------

`XEQ F` zeigt Ihnen, welche Flags gesetzt sind. Beim HP-35s sind die Flags 0
bis 4 im Display sichbar, daher werden nur die Flags 5-11 angezeigt.

```assembly
VF:
LBL F
  ; J = 5.011
  ; I = J
  5.011
  STO J
  STO I

  ; REGX = 0
  CLx

  ; CONTINUE
  @20:
    STO (I)     ; REG(I) = REGX
    ISG I       ; I=I+1
  GTO @20       ; IF (I < 11) GOTO CONTINUE

  ; REG(12) = -1
  NOT
  STO (I)

  ; I = J
  Rv
  RCL J
  STO I

  ; REGX = 1
  SGN           ; 1

  FS? 5
    STO (I)
  ISG I         ; I=I+1
  FS? 6
    STO (I)
  ISG I         ; I=I+1
  FS? 7
    STO (I)
  ISG I         ; I=I+1
  FS? 8
    STO (I)
  ISG I         ; I=I+1
  FS? 9
    STO (I)
  ISG I         ; I=I+1
  FS? 10
    STO (I)
  ISG I         ; I=I+1
  FS? 11
    STO (I)

  ; I = J
  Rv
  RCL J
  STO I

  ; CONTINUE
  @30:
    VIEW (I)    ; WRITE REG(I)
    PSE
    ISG I       ; I=I+1
  GTO @30       ; IF (I < 11) GOTO CONTINUE

  Rv
RTN
```

>LN=134 (164 Bytes)

>Quelle: Roger Hill (4940) (PPC ROM).


<a name="6-7"></a>
6-7 Rücksetzen der Flags ("RF")
-------------------------------

Diese Routine versetzt die Flags in den Zustand, den sie nach einer Löschung
(`MEMORY CLEAR`) hätten. Der Standardstatus aller 12 Flags ist beim HP-35s
gelöscht.
 
```assembly
RF:
CF 0
CF 1
CF 2
CF 3
CF 4
CF 5
CF 6
CF 7
CF 8
CF 9
CF 10
CF 11
```

>Quelle: Valentin Albillo (4747) & Carter Buck (4783) (PPC ROM).  
>Quelle: HP 35s Benutzeranleitung HP Artikel-Nr F2215AA-90002


<a name="6-8"></a>
6-8 Massensteuerung von Flags
-----------------------------

Eine wichtige Anwendung ist die Massensteuerung von Flags, so dass alle 12 Flags
auf einen Schlag in den gewünschten Zustand versetzt werden können. Die
zugrundeliegende Befehlsfolge lautet _"XXXXXXX"_, `XEQ E003`, worin _"XXXXXXX"_
die binäre Zeile zur Herstellung der Flags bedeuten soll. Diese Befehlsfolge
benutzt im Hauptprogramm 40 Bytes, also ebensoviele! wie für 1 Zahl und 1 Befehl
nötig sind; mithin werden Bytes eingespart, sobald die binäre Zahl _"XXXXXXX"_
im X-Register (3 Bytes) oder in einer Variablen (6 Bytes) vorliegt.

Um die den gewünschten Flagzustand herstellende binäre Zahl festzulegen,
schreibt man die Standorte aller 12 Flags als binäre 12-Bit-Zahl auf, mit Einsen
für gesetzte und Nullen für gelöschte Flags, und gruppiert dann die Bits in
Bytes zu je 8 Bits. Das folgende Beispiel setzt die Flags `1`, `2`, `3`, `10`
(Textzeile); alle anderen Flags werden gelöscht. Flag 12 ist das äusserste
linke, Flag `0` das äußerste rechte Bit.

```
0000 0100 | 0000 1110
  0    4  |   0    E
```

Die benötigte Zahl lautet also **040Eh**, das ist dezimal 1038.

### Hauptprogramm

```assembly
; ...
XEQ RCLFLAGS  ; XEQ E003
; ...
STOP
; ...
XEQ STOFLAGS  ; XEQ E061
; ...
```

### Unterprogramme "RCLFLAG" und "STOFLAG"

Man ruft einfach `XEQ RCLFLAG` auf, um den Zustand der Flags in Form einer
binären Zahl geliefert zu bekommen. Die Variable `M` wird für das Auslesen der
Flags und `Z` zur Sicherung von Register Z genutzt.

Mit `XEQ STOFLAG` können Sie den Zustand der Flags wiederherstellen. Die
Variable `M` wird für das Setzen der Flags und `Y`, `Z` und `T` zur Sicherung
der Register Y, Z und T genutzt.

```assembly
LBL E
STOP            ; Stop bei direktem Aufruf

RCLFLAGS:
  ;XYZT
  ENTER         ; LET Z = REGZ
  R^
  STO Z
  Rv
  
  CLx           ; LET M = 0
  STO M
  
  !             ; LET REGX = 1
  FS? 0
    STO+ M
  
  ENTER         ; LET REGX = 2
  +
  FS? 1
    STO+ M
  
  ENTER         ; LET REGX = 4
  +
  FS? 2
    STO+ M
  
  ENTER         ; LET REGX = 8
  +
  FS? 3
    STO+ M
  
  ENTER         ; LET REGX = 16
  +
  FS? 4
    STO+ M
  
  ENTER         ; LET REGX = 32
  +
  FS? 5
    STO+ M
  
  ENTER         ; LET REGX = 64
  +
  FS? 6
    STO+ M
  
  ENTER         ; LET REGX = 128
  +
  FS? 7
    STO+ M
  
  ENTER         ; LET REGX = 256
  +
  FS? 8
    STO+ M
  
  ENTER         ; LET REGX = 512
  +
  FS? 9
    STO+ M
  
  ENTER         ; LET REGX = 1024
  +
  FS? 10
    STO+ M
  
  ENTER         ; LET REGX = 2048
  +
  FS? 11
    STO+ M
  
  Rv            ; LET REGX = M
  RCL M
  
  RCL Z         ; LET REGT = Z
  Rv
  ;MXYZ
RTN

STOFLAGS:
  ;XYZT
  Rv
  STO Y         ; LET Y = REGY
  Rv
  STO Z         ; LET Z = REGZ
  Rv
  STO T         ; LET T = REGX
  Rv
  ENTER
  ENTER
  ENTER

  ;XXXX
  CLx           ; LET REGX = 1
  !
  STO M
  STO+ M        ; LET M = 2
  AND
  CF 0
  x!=0?
    SF 0
  Rv

  RCL M
  STO+ M        ; LET M = 4
  AND
  CF 1
  x!=0?
    SF 1
  Rv

  RCL M
  STO+ M        ; LET M = 8
  AND
  CF 2
  x!=0?
    SF 2

  Rv
  RCL M
  STO+ M        ; LET M = 16
  AND
  CF 3
  x!=0?
    SF 3

  Rv
  RCL M
  STO+ M        ; LET M = 32
  AND
  CF 4
  x!=0?
    SF 4
  Rv

  RCL M
  STO+ M        ; LET M = 64
  AND
  CF 5
  x!=0?
    SF 5
  Rv

  RCL M
  STO+ M        ; LET M = 128
  AND
  CF 6
  x!=0?
    SF 6
  Rv

  RCL M
  STO+ M        ; LET M = 256
  AND
  CF 7
  x!=0?
    SF 7
  Rv

  RCL M
  STO+ M        ; LET M = 512
  AND
  CF 8
  x!=0?
    SF 8
  Rv

  RCL M
  STO+ M        ; LET M = 1024
  AND
  CF 9
  x!=0?
    SF 9
  Rv

  RCL M
  STO+ M        ; LET M = 2048
  AND
  x!=0?
    SF 10
  Rv

  RCL M
  AND
  CF 11
  x!=0?
    SF 11
  Rv

  RCL T         ; LET REGT = T
  RCL Z         ; LET REGZ = Z
  RCL Y         ; LET REGZ = Y
  R^
  ;XYZT
RTN
```

>LBL E, LN=477  

>Quelle: William Wickes (3735). Vgl. auch 25-6.  
>Quelle: Erweiterte Funktionen des HP-41 - leicht gemacht von Keith Jarett, Bearb. Heinz Dalkowski


<a name="6-17"></a>
6-17 'Logisches Und' und 'logisches Oder' für bedingte Verzweigungen
--------------------------------------------------------------------

1. Sollen zwei Bedingungen, die durch logisches Und verbunden sind, abgefragt
werden, muss die zweite Abfrage invertiert werden. Beispiel: Soll "SUB" genau
dann ausgeführt werden, wenn `x=0?` gilt und _gleichzeitig_ Flag 0 gesetzt ist,
kann dies mit der Befehlsfolge

```assembly
;...
; x=0?
;   FC? 0       ; nicht unterstützt vom HP-35s
;     GTO @50
; XEQ SUB
; @50:
  x=0?
    GTO @40
      GTO @50
    @40:
    FS? 0
  XEQ SUB
  @50:
;...
```

oder mit der logisch gleichwertigen Befehlsfolge

```assembly
;...
FS? 0
  x!=0?
    GTO @60
XEQ SUB
@60:
;...
```

erreicht werden.

2. Sollen zwei Bedingungen, die durch logisches Oder (also
_nichtausschliessendes Oder_, nicht zu verwechseln mit dem umgangssprachlichen
_entweder-oder_, bei dem eine Bedingung die andere ausschliesst) verbunden sind,
abgefragt werden, muss die erste Abfrage invertiert werden. Beispiel: Soll "SUB"
genau dann ausgeführt werden, wenn _mindestens eine_ der beiden Bedingungen
`x=0?` oder _Flag 0 gesetzt_ ist erfüllt ist (logisches Oder), kann dies mit der
Befehlsfolge

```assembly
;...
x!=0?
  FS? 0
    XEQ SUB
;...
```

oder mit der logisch gleichwertigen Befehlsfolge (Vgl. auch 2-8)

```assembly
;...
; FC? 0         ; nicht unterstützt vom HP-35s
;   x=0?
;     XEQ SUB
  FS? 0
    XEQ SUB
  x=0?
    XEQ SUB
;...
```

erreicht werden.

>Quelle: HP Key Notes V5N2P12.


<a name="6-18"></a>
6-18 Flag-Abfragen, welche als HP-35s Befehl nicht zur Verfügung stehen
-----------------------------------------------------------------------

Die drei folgenden Flag-Funktion sind auf dem HP-35s nicht verfügbar, können
aber mit weiteren Befehlen nachgebildet werden. Diese Flag-Funktionen sind:

- `FC?` Flag prüfen, ob es gelöscht ist
- `FS?C` Flag prüfen, ob es gesetzt ist, und anschließend löschen.
- `FC?C` Flag prüfen, ob es gelöscht ist, und anschließend löschen.

Die beiden letzten Befehle `FS?C` und `FC?C` enthalten neben der Prüffunktion
noch eine zusätzliche Funktion. Diese löscht das bezeichnete Flag im Anschluss
an die Prüfung.

Beispiele:

```assembly
; FC? 1         ; nicht unterstützt vom HP-35s
;   WAHR
; FALSCH

FS? 1
  GTO @NOT_FC_1
  ; WAHR
@NOT_FC_1:
; FALSCH
```

```assembly
; FS?C 2        ; nicht unterstützt vom HP-35s
;   WAHR
; FALSCH

FS? 2
  GTO @FSC_2
  GTO @NOT_FSC_2
  @FSC_2:
  CF 2
  ; WAHR
@NOT_FSC_2:
; FALSCH
```

```assembly
; FC?C 3        ; nicht unterstützt vom HP-35s
;   WAHR
; FALSCH

FS? 3
  GTO @NOT_FCC_3
  ; WAHR
@NOT_FCC_3:
CF 3
; FALSCH
```

>Quelle: Anwenderhandbuch HP-41 C/CV von Karl-Heinz Gosmann
