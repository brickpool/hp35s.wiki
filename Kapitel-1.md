<a name="1"></a>
Elementare Funktionen und Operationen
=====================================

- [1 Elementare Funktionen und Operationen](#1)
  - [1-1 Standardzeichen zur Anzeige bringen](#1-1)
  - [1-2 Positionierung](#1-2)
  - [1-3 Symbolbezeichnungen](#1-3)
  - [1-5 Benutzung von Alpha-Marken](#1-5)
  - [1-6 Fehlende bedingte Verzweigungen](#1-6)
  - [1-7 Letzte Ziffern bei 'SCI'-Darstellung sichtbar machen](#1-7)
  - [1-9 Totallöschunq](#1-9)
  - [1-10 Bytes](#1-10)
  - [1-20 Eintasten von Exponenten](#1-20)
  - [1-23 GAU](#1-23)
  - [1-25 SGN](#1-25)


>Quelle: Tricks, Tips und Routinen für Taschenrechenr der Serie HP-41,
Heldermann Verlag Berlin, ISBN 3-88538-801-4

---


<a name="1-1"></a>
1-1 Standardzeichen zur Anzeige bringen
---------------------------------------
Das setzen von Flag 10 ist erforderlich. Die gewünschte Zeichenkette wird per
`EQN` Befehl erzeugt. Zahlen, Klammern und Operatoren lassen sich direkt
auswählen. Für Alpha-Zeichen führen Sie zuerst den Befehl `RCL` aus und
anschließend drücken Sie eine Alpha-Taste (rote Beschriftung). Entnehmen Sie 
andere (Mathematische oder Sonder-)Zeichen, die sich erzeugen lassen, über
Funktionen oder Konstanten und bearbeiten Sie diese bei Bedarf mittels Pfeil-
und Rücktaste (![\BS]). Entnehmen Sie die Zeichen, die sich erzeugen
lassen, der [Zeichen-Tabelle].


<a name="1-2"></a>
1-2 Positionierung
------------------
Im Run- oder Prgm-Modus positioniert `GTO.` gefolgt von einer _globalen Marke_
(z.B. `A`) mit abgeschlossen `ENTER`, den Programmzeiger auf die zugehörige
`LBL`-Marke im Programmspeicher (der `.` ist im RUN-Modus nicht nötig).
`GTO.`, gefolgt von einem Buchstaben und einer 3-ziffrigen Zahl setzt den Zeiger
auf genau die angegebene Zeilen-Nummer in dem Programm, welche sich im
Rechner befinden muss. Programme können nicht mehr als 999 Zeilen haben.
Zeilen-Nummern ohne globale Marke (mit 4 Ziffern) können nicht angesteuert
werden.

### Verlust offener Rücksprünge
Sämtliche von `RTN`-Befehlen auszulösenden Rücksprünge gehen verloren, wenn ein
Unterprogramm von Hand über `XEQ` aufgerufen oder wenn ![\<+], `RTN` gedrückt
wird.

### Dezimalpunkte und Exponenten
Wenn (im Prgm-Modus) eine Zahl eingetastet werden soll, die mehr als 12 Zeichen
(inkl. Exponenten) enthält, signalisiert ein Pfeil, dass zusätzliche Zeichen
vorhanden sind. Beim HP-35s sind beleibig viele Zeichen möglich, solange noch
genügend Speicher vorhanden ist.

### 'R/S' verglichen mit 'STOP'
Ein laufendes Programm kann mit `R/S` angehalten werden. Wenn kein Programm
läuft, startet ein `R/S` das Programm auf der Zeile, auf die der Rechner
positioniert ist.

>Quelle: HP 35s Benutzeranleitung HP Artikel-Nr F2215AA-90002  
>Quelle: [Character code chart](https://github.com/brickpool/hp35s/wiki/Character-Set#character-code-chart)  
>Quelle: [HP 35s Calculator - Programming](https://support.hp.com/us-en/document/c01747644)


<a name="1-3"></a>
1-3 Symbolbezeichnungen
-----------------------
Die beim HP-41 typischen Symbole sind auf dem HP-35s nicht verfügbar.

```assembly
LBL A
  SF 10

  ; 'Graugans': ist als Zeichen nicht verfügbar, 
  ; folgend das Equivalant
  eqn ')-'

  ; 'verkehrte Graugans': ist als Zeichen nicht verfügbar, 
  ; folgend das Equivalant
  eqn '-('

  ; 'Text-T' oder hochgestelltes T:
  ; ist als Zeichen '\^T' vorhanden, aber am HP-35s nicht aufrufbar,
  ; folgend das Equivalant
  eqn '\^t'

  ; Text-Folge-Zeichen oder 'faules T': ist als Zeichen nicht verfügbar, 
  ; folgend das Equivalant
  eqn '[-'

  ; 'Vollzeichen':
  ; ist als Zeichen '\[]' vorhanden, aber am HP-35s nicht aufrufbar

  ; nützliche HP-35s Symbole
  ; 'Pfeil rechts':
  eqn '\->'

  ; 'STO-Zeichen':
  eqn '\|>'

  CF 10
RTN
```

<a name="1-5"></a>
1-5 Benutzung von Alpha-Marken
------------------------------
Programme oder Routinen sollten mit einer Beschriftung beginnen. Um eine
Programm-Marke aufzunehmen, ist der Befehl `LBL` mit einer Bezeichnung bestehend
aus einem Alpha-Zeichen zu versehen (Eine Programm-Marke nutzt 3 Bytes). Das
Alpha-Zeichen ist ein einzelner Buchstabe von A bis Z. Einer Prgramm-Marke kann
nicht mehr als einmal zugewiesen werden. Beim Versuch verursacht eine Meldung
`DUPLICAT.LBL`. Dardurch ist der HP-35s auf maximal 26 Marken beschränkt.

>Quelle: [Program boundaries](https://support.hp.com/us-en/document/c01747644#boundary)


<a name="1-6"></a>
1-6 Fehlende bedingte Verzweigungen
-----------------------------------
Im Gegensatz zum HP-41 stehen auf dem HP-35s die Befehle `x>=0?` bzw. `x>=y?`
und `x<=0?` bzw. `x<=y?` zur Verfügung. Für `x>=0?` kann man trotzdem `x!=0?`,
`x>0?` aufeinanderfolgend; und für `x>=y?` alternativ `x!=y?`, `x>y?` weiterhin
nutzen. Es werden aber jeweils 3 Bytes mehr benötigt.


<a name="1-7"></a>
1-7 Letzte Ziffern bei 'SCI'-Darstellung sichtbar machen
--------------------------------------------------------
Um die maximale Anzahl Ziffern sichtbar zu machen ist SCI 11 zu wählen. Mit den
Pfeiltasten kann auch eine mehrstellige Exponenten angezeigt werden.


<a name="1-9"></a>
1-9 Totallöschung
-----------------
Um den gesamten Speicher zu löschen, halten Sie die Taste Löschen/Abbrechen
(![\CC]) gedrückt, anschließend halten Sie die `R/S`-Taste gedrückt und
betätigen sie zusätzlich ![\im]. Wenn Sie anschliessend alle drei Tasten
loslassen, erscheint die Meldung `MEMORY CLEAR`, wenn die Oprtation erfolgreich
war.

>Quelle: HP 35s Benutzeranleitung HP Artikel-Nr F2215AA-90002


<a name="1-10"></a>
1-10 Bytes
----------
Die HP-35s Befehle benötigen jeweils nur 3 Bytes, während Zahlen (z.B. `0`) und
Gleichungen (`EQN`) mindestens 38 Bytes (35 + 3 für den Befehl) verbrauchen.
Sind in einem Programm gleiche Zahlen (oder Gleichungen bzw. Texte) enthalten,
erspart man sich jeweils 33 Bytes, wenn man dies über ein Unterprogramm aufruft.
Bei dieser Betrachtung ist vorausgesetzt, dass das Unterprogramm aus einer Zeile
mit einem abschliessden `RTN` besteht.


<a name="1-20"></a>
1-20 Eintasten von Exponenten
-----------------------------
Es ist überflüssig, im Anschluss an `E` mehr als die notwendigen Anzahl von
Ziffer einzugeben.

>Quelle: Bill Kolb (265).


<a name="1-23"></a>
1-23 GAU
--------
Sofern Tasten funktionsunfähig sind, wirkt dies für den Nutzer wie ein GAU
(größter anzunehmende Unfall). Bevor der Rechner zurückgesetzt wird, sollte
geprüft werden, ob nur eine bzw. wenige Taste gestorben sind, da der HP-35s nur
über Tastatur programmierbar ist.

Es gibt Erfolge (zumindest ist es ein Versuch wert) beim "Reparieren" einer
Taste mit einer Spülung Alkohol (reines Isopropanol). Hierzu wird die
Flüssigkeit einige Male mit einer Spritze zwischen Kappe und Frontplatte
gebracht, anchliessend den überschüssige Alkohol abschütteln und trocknen
lassen.

Wenn dies kein Erfolg hat und die einzige Alternative darin besteht, einen neue
Rechner zu kaufen, ist der folgende Reperaturversuch möglicherweise die letzte
Rettung für den Rechner. Die Beschreibung für die lautet wie folgt:

1. Entfernen Sie die Gummistopfen in den vier Ecken des Batteriefachs, ziehen
  Sie dann den Gummistreifen an der Unterseite des Rechners ab und entfernen Sie
  die sechs Schrauben. Die vordere und hintere Gehäusehälfte werden ebenfalls
  von fünf Kunststoffverschlüssen zusammengehalten, zwei mittig an der
  Oberkante, einer in der Mitte auf jeder Seite und einer in der Nähe des Bodens
  auf jeder Seite.
2. Ein leichtes Ziehen an den Gehäusehälften und vorsichtiges Aushebeln trennt
  die Vorder- und Rückseite. Entfernen Sie die 25 kleinen Schrauben, die die
  Leiterplatte festhalten. Jedoch ist diese dadurch noch nicht freigegeben. Bei
  genauem Hinsehen erkennt man, dass die Leiterplatte von den Pfosten festhalten
  werden, in die die Schrauben eingeschraubt wurden. Schneiden Sie die Pfosten
  bündig mit der Leiterplatte ab, und mit ein wenig vorsichtigem Aufhebeln wird
  die Leiterplatte freigegeben. Sobald die Platine herausgenommen wurde, kommt
  als nächstes eine dünne Gummimembran zu Vorschein und dann die Tasten selbst.
  Die Tasten sind in zwei Gruppen mit einem Kunststoffrahmen verbunden sind,
  wobei die vier Pfeiltasten an einer separaten Gummimembran befestigt sind.
3. Die Vorderseite der Hauptplatine ist mit einer dünnen Folie aus weißem
  Kunststoff bedeckt. Durch den Kunststoff sind kleine Unebenheiten sichtbar,
  die als Kontakte erscheinen. Die weiße Plastikfolie klebt flächig an der
  Leiterplatte und die Metallkuppeln kleben zwischen der Folie und der
  Leiterplatte. Die Folie muss abgezogen werden, damit störende Unebenheiten auf
  Leiterplatte gereinigt werdenkönnen. Der Zusammenbau erfolgt in umgekehrter
  Reihenfolge. Die Plastikfolie muss hierzu wieder aufgeklebt sein.

>Quelle [MoHPC - (HP-35s) Are bad keys fixable?](https://www.hpmuseum.org/forum/thread-6722.html)


<a name="1-25"></a>
1-25 SGN
--------
Die Funktion `SGN` ist beim HP-35 im Gegensatz zum HP-41 funktionell. Für das
Argument 0 liefert es den korrekten Wert 0 (nicht 1, wie beim HP-41), für
negative Zahlen den Wert -1 und für positive Zahlen den Wert 1.

>Quelle: HP 35s Benutzeranleitung HP Artikel-Nr F2215AA-90002

[\im]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/iscr.png
[\BS]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/bksp.png
[\<+]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/lsh.png
[\CC]: https://github.com/brickpool/hp35s/blob/master/extras/doc-images/cancel.png
[Zeichen-Tabelle]: https://github.com/brickpool/hp35s/wiki/Character-Set#equation-character
