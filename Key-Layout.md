# Key-Layout and -Mapping

## Equations

### Equation Function

Operation | Equation Function
--------- | -----------------
`x²`      | `SQ`
`√x`      | `SQRT`
`e˟`      | `EXP`
`10˟`     | `ALOG`
`1/x`     | `INV`
`x√y`     | `XROOT`
`y˟`      | `^`
`INT÷`    | `IDIV`
`R/S`     | `STOP`
`ʃ`       | `ʃFN d`

### Display Function

Operation               | Display Function
----------------------- | -----------------
Decimal point `.`       | `RADIX.`
Decimal point `,`       | `RADIX,`
Thousand separator `,`  | `1,000`
No thousand separator   | `1000`


## Translations

### Display or Key Translation
Display   | RPL       | Unicode       | HTML              | LaTeX
--------- | --------- | ------------- | ----------------- | ---------------------
`<`       |           | `&#x003C;`    | `&lt;`            | `<`
`>`       |           | `&#x003E;`    | `&gt;`            | `>`
`^`       | `^`       | `&#x005E;`    | `&circ;`          | `\^`
` `       | ` `       | `&#x00A0;`    | `&nbsp;`          | `\ `
`h̄`      |           | `h&#x00AF;`   | `h&macr;`         | `\=h`
`x̄`      | `\x-`     | `x&#x00AF;`   | `x&macr;`         | `\=x`
`ȳ`       |           | `y&#x00AF;`   | `y&macr;`         | `\=y`
`°`       | `\^o`     | `&#x00B0;`    | `&deg;`           | `^\circ`
`x²`      | `x\178`   | `x&#x00B2;`   | `x&sup2;`         | `x^2`
`×`       | `\.x`     | `&#x00D7;`    | `&times;`         | `\times`
`÷`       | `\:-`     | `&#x00F7;`    | `&divide;`        | `\div`
`ŷ`       |           | `&#x0177;`    | `&ycirc;`         | `\^y`
`10˟`     |           | `10&#x02E3;`  | `10<sup>x<\sup>`  | `10^{x}`
`e˟`      |           | `e&#x02E3;`   | `e<sup>x<\sup>`   | `e^{x}`
`y˟`      |           | `y&#x02E3;`   | `y<sup>x<\sup>`   | `y^{x}`
`x̂`      |           | `x&#x0302;`   |                   | `\^x`
`∑`       | `\GS`     | `&#x03A3;`    | `&Sigma;`         | `\Sigma`
`ϕ`       | `\O/`     | `&#x03A6;`    | `&Phi;`           | `\Phi`
`α`       | `\Ga`     | `&#x03B1;`    | `&alpha;`         | `\alpha`
`γ`       | `\Gg`     | `&#x03B3;`    | `&gamma;`         | `\gamma`
`ε`       | `\Ge`     | `&#x03B5;`    | `&epsilon;`       | `\epsilon`
`θ`       | `\Gh`     | `&#x03B8;`    | `&theta;`         | `\theta`
`λ`       | `\Gl`     | `&#x03BB;`    | `&lambda;`        | `\lambda`
`µ`       | `\Gm`     | `&#x03BC;`    | `&micro;`         | `\mu`
`π`       | `\pi`     | `&#x03C0;`    | `&pi;`            | `\pi`
`σ`       | `\Gs`     | `&#x03C3;`    | `&sigma;`         | `\sigma`
`←`       | `\<-`     | `&#x2190;`    | `&larr;`          | `\leftarrow`
`↑`       | `\∣^`     | `&#x2191;`    | `&uarr;`          | `\uparrow`
`→`       | `\->`     | `&#x2192;`    | `&rarr;`          | `\rightarrow`
`↓`       | `\∣v`     | `&#x2193;`    | `&darr;`          | `\downarrow`
`⮢`       |           | `&#x21B0;`    | `&lsh;`           | `\Lsh`
`⮣`       |           | `&#x21B1;`    | `&rsh;`           | `\Rsh`
`⇦`       |           | `&#x21E6;`    |                   |
`∞`       | `\oo`     | `&#x221E;`    | `&infin;`         | `\infty`
`∧`       |           | `&#x2227;`    | `&wedge;`         | `\wedge`
`∨`       |           | `&#x2228;`    | `&vee;`           | `\vee`
`≠`       | `\=/`     | `&#x2260;`    | `&ne;`            | `\neq`
`≤`       | `\<=`     | `&#x2264;`    | `&le;`            | `\leq`
`≥`       | `\>=`     | `&#x2265;`    | `&ge;`            | `\geq`
`√x`      | `\v/x`    | `&#x221A;x`   | `&radic;x`        | `\sqrt{x}`
`x√y`     | `x\v/y`   | `x&#x221A;y`  | `x&radic;y`       | `\sqrt[x]{y}`
`ʃ`       | `\.S`     | `&#x222B;`    | `&int;`           | `\int`
`▶`       | `\∣>`     | `&#x25B6;`    |                   | `\blacktriangleright`
`𝐂`       | `C`       | `&#x1D402;`   |                   | `\mathsf{C}`
`𝒾`       | `i`       | `&#x1D4BE;`   | `&iscr;`          | `\imath`


## Emulatior Key-Mapping
Generally Yellow Keys are Right-shifted (`Ctrl`) and Blue Keys are Left-shifted (`Shift`).

### White Key-Mapping

Operation       | Win-Keyboard (DE-Layout)
--------------- | ------------------------
`R/S`           | `a`
`GTO`           | `b`
`XEQ`           | `c`
`MODE`          | `d`
`DEG`           | `d` `1`
`RAD`           | `d` `2`
`GRD` `GRAD`    | `d` `3`
`ALG`           | `d` `4`
`RPN`           | `d` `5`
`RCL`           | `ö`
`RCL+`          | `ö` `NumLock` `+`
`RCL-`          | `ö` `NumLock` `+`
`RCL×`          | `ö` `NumLock` `*`
`RCL÷`          | `ö` `NumLock` `/`
`R↓`            | `e`
`x<>y`          | `f`
`𝒾`             | `g`
`SIN`           | `h`
`COS`           | `i`
`TAN`           | `j`
`√x` `SQRT`     | `k`
`y˟` `^`        | `l`
`1/x`           | `m`
`ENTER`         | `Enter`
`+/-`           | `n`
`ENG`           | `o`
`()`            | `p`
`⇦`             | `BackSpace`
`EQN`           | `q`
`7`..`9`        | `7`..`9`
`÷`             | `NumLock` `/`
`⮢`             | `Shift`
`4`..`6`        | `4`..`6`
`×`             | `NumLock` `*`
`⮣`             | `Ctrl`
`1`..`3`        | `1`..`3`
`-`             | `NumLock` `-`
`𝐂`             | `Delete`
`0`             | `0`
`.`             | `.`
`∑+`            | `F2`
`+`             | `NumLock` `+`
`A`..`Z`        | `a`..`z`

Cursor  | Keyboard
------- | ------------
`∧`     | `↑`, `Up`
`<`     | `←`, `Left`
`>`     | `→`, `Right`
`∨`     | `↓`, `Down`


### Yellow Key-Mapping

Operation         | Win-Keyboard (DE-Layout)
----------------- | -------------------------
`FN=`             | `A`
`ISG`             | `B`
`RTN`             | `C`
`x?y`             | `D`
`x≠y?`            | `Shift` `d` `1`
`x≤y?`            | `Shift` `d` `2`
`x<y?`            | `Shift` `d` `3`
`x>y?`            | `Shift` `d` `4`
`x≥y?`            | `Shift` `d` `5`
`x=y?`            | `Shift` `d` `6`
`x<>`             | `Ö`
`VIEW`            | `E`
`INPUT`           | `F`
`ARG`             | `G`
`HYP`             | `H`
`π`               | `I`
`INTG`            | `J`
`SGN`             | `Shift` `j` `1`
`INT÷` `IDIV`     | `Shift` `j` `2`
`Rmdr` `RMDR`     | `Shift` `j` `3`
`INTG`            | `Shift` `j` `4`
`FP`              | `Shift` `j` `5`
`IP`              | `Shift` `j` `6`
`x√y` `XROOT`     | `K`
`LOG`             | `L`
`10˟` `ALOG`      | `M`
`=`               | `N`
`←ENG`            | `O`
`ENG→`            | `P`
`UNDO`            | `Shift` `BackSpace`
`ʃ` `ʃFN d`       | `Q`
`→°F`             | `R`
`HMS→`            | `S`
`→RAD`            | `T`
`%CHG`            | `NumLock` `Shift` `/`
`→lb` `→LB`       | `U`
`→MILE`           | `V`
`→in` `→IN`       | `W`
`nCr`             | `NumLock` `Shift` `*`
`LOGIC`           | `Shift` `x`
`1AND` `AND`      | `Shift` `x` `1`
`2XOR` `XOR`      | `Shift` `x` `2`
`3OR` `OR`        | `Shift` `x` `3`
`4NOT` `NOT`      | `Shift` `x` `4`
`5NAND` `NAND`    | `Shift` `x` `5`
`6NOR` `NOR`      | `Shift` `x` `6`
`→gal` `→GAL`     | `Y`
`SEED`            | `Z`
`L.R.`            | `NumLock` `Shift` `-`
`x̂`              | `NumLock` `Shift` `-` `1`
`ŷ`               | `NumLock` `Shift` `-` `2`
`r`               | `NumLock` `Shift` `-` `3`
`m`               | `NumLock` `Shift` `-` `4`
`b`               | `NumLock` `Shift` `-` `5`
`,`               | `;`
`/c`              | `:`
`∑-`              | `Shift` `F2`
`x̄,ȳ`            | `NumLock` `Shift` `+`
`x̄`              | `NumLock` `Shift` `+` `1`
`ȳ`               | `NumLock` `Shift` `+` `2`
`x̄w`             | `NumLock` `Shift` `+` `3`

Operation         | Win-Keyboard
----------------- | -----------------------
`FLAGS`           | `Shift` `↑`
`SF`              | `Shift` `↑` `1`
`SF 0`            | `Shift` `↑` `1` `0`
`SF 1`            | `Shift` `↑` `1` `1`
`SF 2`            | `Shift` `↑` `1` `2`
`SF 3`            | `Shift` `↑` `1` `3`
`SF 4`            | `Shift` `↑` `1` `4`
`SF 5`            | `Shift` `↑` `1` `5`
`SF 6`            | `Shift` `↑` `1` `6`
`SF 7`            | `Shift` `↑` `1` `7`
`SF 8`            | `Shift` `↑` `1` `8`
`SF 9`            | `Shift` `↑` `1` `9`
`SF 10`           | `Shift` `↑` `1` `.` `0`
`SF 11`           | `Shift` `↑` `1` `.` `1`
`CF`              | `Shift` `↑` `2`
`CF 0`            | `Shift` `↑` `2` `0`
`CF 1`            | `Shift` `↑` `2` `1`
`CF 2`            | `Shift` `↑` `2` `2`
`CF 3`            | `Shift` `↑` `2` `3`
`CF 4`            | `Shift` `↑` `2` `4`
`CF 5`            | `Shift` `↑` `2` `5`
`CF 6`            | `Shift` `↑` `2` `6`
`CF 7`            | `Shift` `↑` `2` `7`
`CF 8`            | `Shift` `↑` `2` `8`
`CF 9`            | `Shift` `↑` `2` `9`
`CF 10`           | `Shift` `↑` `2` `.` `0`
`CF 11`           | `Shift` `↑` `2` `.` `1`
`FS?`             | `Shift` `↑` `3`
`FS? 0`           | `Shift` `↑` `3` `0`
`FS? 1`           | `Shift` `↑` `3` `1`
`FS? 2`           | `Shift` `↑` `3` `2`
`FS? 3`           | `Shift` `↑` `3` `3`
`FS? 4`           | `Shift` `↑` `3` `4`
`FS? 5`           | `Shift` `↑` `3` `5`
`FS? 6`           | `Shift` `↑` `3` `6`
`FS? 7`           | `Shift` `↑` `3` `7`
`FS? 8`           | `Shift` `↑` `3` `8`
`FS? 9`           | `Shift` `↑` `3` `9`
`FS? 10`          | `Shift` `↑` `3` `.` `0`
`FS? 11`          | `Shift` `↑` `3` `.` `1`
`DISPLAY`         | `Shift` `←`
`1FIX` `FIX`      | `Shift` `←` `1`
`2SCI` `SCI`      | `Shift` `←` `2`
`3ENG` `ENG`      | `Shift` `←` `3`
`4ALL` `ALL`      | `Shift` `←` `4`
`5.` `RADIX.`     | `Shift` `←` `5`
`6,` `RADIX,`     | `Shift` `←` `6`
`71,000` `1,000`  | `Shift` `←` `7`
`81000` `1000`    | `Shift` `←` `8`
`9x𝒾y` `x𝒾y`      | `Shift` `←` `9`
`10rθa` `rθa`     | `Shift` `←` `←` `Enter`
`CONST`           | `Shift` `→`
`MEM`             | `Shift` `↓`
`1VAR`            | `Shift` `↓` `1`
`2PGM`            | `Shift` `↓` `2`


### Blue Key-Mapping

Operation         | Win-Keyboard (DE-Layout)
----------------- | ------------------------
`PRGM`            | `Ctrl` `a`
`DSE`             | `Ctrl` `b`
`LBL`             | `Ctrl` `c`
`x?0`             | `Ctrl` `d`
`x≠0?`            | `Ctrl` `d` `1`
`x≤0?`            | `Ctrl` `d` `2`
`x<0?`            | `Ctrl` `d` `3`
`x>0?`            | `Ctrl` `d` `4`
`x≥0?`            | `Ctrl` `d` `5`
`x=0?`            | `Ctrl` `d` `6`
`STO`             | `Ctrl` `ö`
`R↑`              | `Ctrl` `e`
`PSE`             | `Ctrl` `f`
`θ`               | `Ctrl` `g`
`ASIN`            | `Ctrl` `h`
`ACOS`            | `Ctrl` `i`
`ATAN`            | `Ctrl` `j`
`x²` `SQ`         | `Ctrl` `k`
`LASTx`           | `Ctrl` `Enter`
`ABS`             | `Ctrl` `n`
`RND`             | `Ctrl` `o`
`[]`              | `Ctrl` `p`
`CLEAR`           | `Ctrl` `BackSpace`
`1X` `CLx`        | `Ctrl` `BackSpace` `1`
`2VARS` `CLVARS`  | `Ctrl` `BackSpace` `2`
`3ALL`            | `Ctrl` `BackSpace` `3`
`4∑` `CL∑`        | `Ctrl` `BackSpace` `4`
`5STK` `CLSTK`    | `Ctrl` `BackSpace` `5`
`6CLVARx`         | `Ctrl` `BackSpace` `6`
`SOLVE`           | `Ctrl` `q`
`→°C`             | `Ctrl` `r`
`→HMS`            | `Ctrl` `s`
`→DEG`            | `Ctrl` `t`
`%`               | `NumLock` `Ctrl` `/`
`→kg` `→KG`       | `Ctrl` `u`
`→KM`             | `Ctrl` `v`
`→cm` `→CM`       | `Ctrl` `w`
`nPr`             | `NumLock` `Ctrl` `*`
`BASE`            | `Ctrl` `x`
`DEC`             | `Ctrl` `x` `1`
`HEX`             | `Ctrl` `x` `2`
`OCT`             | `Ctrl` `x` `3`
`BIN`             | `Ctrl` `x` `4`
`d`               | `Ctrl` `x` `5`
`h`               | `Ctrl` `x` `6`
`o`               | `Ctrl` `x` `7`
`b`               | `Ctrl` `x` `8`
`→l` `→L`         | `Ctrl` `y`
`RAND`            | `Ctrl` `z`
`SUMS`            | `NumLock` `Ctrl` `-`
`n`               | `NumLock` `Ctrl` `-` `1`
`∑x`              | `NumLock` `Ctrl` `-` `2`
`∑y`              | `NumLock` `Ctrl` `-` `3`
`∑x²`             | `NumLock` `Ctrl` `-` `4`
`∑y²`             | `NumLock` `Ctrl` `-` `5`
`∑xy`             | `NumLock` `Ctrl` `-` `6`
`SPACE`           | `NumLock` `Ctrl` `,`
`FDISP`           | `Ctrl` `:`
`!`               | `Ctrl` `F2`
`S,σ`             | `NumLock` `Ctrl` `+`
`sx`              | `NumLock` `Ctrl` `+` `1`
`sy`              | `NumLock` `Ctrl` `+` `2`
`σx`              | `NumLock` `Ctrl` `+` `3`
`σy`              | `NumLock` `Ctrl` `+` `4`


## Assembler 

### Operation Translations
Operation | Instruction | Description
--------- | ----------- | -------------------------------------------
`×`       | `*`         | Multiplication
`÷`       | `/`         | Division
`10˟`     | `10^x`      | Common exponential
`π`       | `pi`        | Greek _pi_
`∑+`      | `Z+`        | Accumulates (y,x) into statistics registers
`∑-`      | `Z-`        | Removes (y,x) from statistics registers
`∑x`      | `Zx`        | Sum of x–values
`∑x²`     | `Zx^2`      | Sum of square x–values
`∑xy`     | `Zxy`       | Sum of products of x and y
`∑y`      | `Zy`        | Sum of y–values
`∑y²`     | `Zy^2`      | Sum of square y–values
`σx`      | `zx`        | standard deviation of x–values
`σy`      | `zy`        | standard deviation of y–values
`ʃFN d`   | `$FN_d`     | Integrates the program selected by FN=
`θ`       | `t`         | Used for entering complex numbers
`→°C`     | `->°C`      | Converts °F to °C
`CL∑`     | `CLZ`       | Clears statistics registers
`→CM`     | `->CM`      | Converts inches to centimeters
`→DEG`    | `->DEG`     | Radians to degrees
`←ENG`    | `<-ENG`     | Causes the exponent in multiple of +3
`ENG→`    | `ENG->`     | Causes the exponent in multiple of -3
`e˟`      | `e^x`       | Natural exponential
`→°F`     | `->°F`      | Converts °C to °F
`→GAL`    | `->GAL`     | Converts liters to gallons
`→HMS`    | `->HMS`     | Converts x to hours–minutes–seconds
`HMS→`    | `HMS->`     | Converts hours–minutes–seconds to x
`𝒾`       | `i`         | Used for entering complex numbers
`→IN`     | `->IN`      | Converts centimeters to inches
`INT÷`    | `INT/`      | Integer division
`→KG`     | `->KG`      | Converts pounds to kilograms
`→KM`     | `->KM`      | Converts miles to kilometers
`→L`      | `->L`       | Converts gallons to liters
`→LB`     | `->LB`      | Converts kilograms to pounds
`→MILE`   | `->MILE`    | Converts kilometers to miles
`rθa`     | `rta`       | Changes the display of complex numbers
`→RAD`    | `->RAD`     | Degrees to radians
`RCL×`    | `RCL*`      | Returns x × _variable_
`RCL÷`    | `RCL/`      | Returns x ÷ _variable_
`R↓`      | `Rv`        | Roll down
`R↑`      | `R^`        | Roll up
`STO×`    | `STO*`      | Stores variable × x into _variable_
`STO÷`    | `STO/`      | Stores variable ÷ x into _variable_
`x²`      | `x^2`       | Square of x
`√x`      | `sqrt`      | Square root of x
`x√y`     | `xroot`     | The x-th root of y
`x̄`      | `\x-`       | Returns the mean of x
`x̂`      | `\x^`       | Returns the x–estimate
`x̄w`     | `\x-w`      | Returns weighted mean of x
`x≠y?`    | `x!=y?`     | If x not equal y, executes next line
`x≤y?`    | `x<=y?`     | If x less equal y, executes next line
`x≥y?`    | `x>=y?`     | If x greater equal y, executes next line
`x≠0?`    | `x!=0?`     | If x not 0, executes next line
`x≤0?`    | `x<=0?`     | If x less equal 0, executes next line
`x≥0?`    | `x>=0?`     | If x greater equal 0, executes next line
`x𝒾y`     | `xiy`       | Changes display of complex numbers
`x+y𝒾`    | `x+yi`      | Changes display of complex numbers
`ȳ`       | `\y-`       | Returns the mean of y
`ŷ`       | `\y^`       | returns the y–estimate
`y˟`      | `y^x`       | Returns y raised to the x-th power


### Assembler Trigraphs

Assembler Trigraphs for ASCII output

Display   | Trigraph  | Description
--------- | --------- | ---------------
`⇦`       | `\BS`     | BackSpace \*
`𝐂`       | `\CC`     | Cancel Char \*
`\`       | `\\`      | Backslash
`x̄`      | `\x-`     | x-bar
`√`       | `\v/`     | Square Root
`ʃ`       | `\.S`     | Integration
`∑`       | `\GS`     | Sigma
`▶`       | `\∣>`     | Solid Triangle
`π`       | `\pi`     | pi
`≤`       | `\<=`     | Less Equal
`≥`       | `\>=`     | Greater Equal
`≠`       | `\=/`     | Not Equal
`α`       | `\Ga`     | alpha
`→`       | `\->`     | Right Arrow
`←`       | `\<-`     | Left Arrow
`↓`       | `\∣v`     | Down Arrow
`↑`       | `\∣^`     | Up Arrow
`γ`       | `\Gg`     | gamma
`ε`       | `\Ge`     | epsilon
`θ`       | `\Gh`     | theta
`λ`       | `\Gl`     | lambda
`σ`       | `\Gs`     | sigma
`∞`       | `\oo`     | infinity
`°`       | `\^o`     | Degree
`µ`       | `\Gm`     | micro
`²`       | `\^2`     | square \*
`×`       | `\.x`     | Multiplication
`ϕ`       | `\O/`     | Phi
`÷`       | `\:-`     | Division
`>`       | `\.>`     | Cursor Right \*
`<`       | `\.<`     | Cursor Left \*
`∨`       | `\.v`     | Cursor Down \*
`∧`       | `\.^`     | Cursor Up \*
`⮢`       | `\<+`     | Shift Right \*
`⮣`       | `\+>`     | Shift Left \*
`h̄`      | `\h-`     | h-bar \*
`𝒾`       | `\Mi`     | Mathematical i \*
`˟`       | `\^x`     | sup-x \*
`x̂`      | `\x^`     | x-circ \*
`ŷ`       | `\y^`     | y-circ \*
`ȳ`       | `\y-`     | y-bar \*
>\* non official HP trigraph sequence


## Character Set

      | \_0     | \_1     | \_2     | \_3     | \_4     | \_5     | \_6     | \_7     | \_8     | \_9     | \_A     | \_B     | \_C     | \_D     | \_E     | \_F
----- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- | ------- 
0\_   | ` `     | `ᵇ`     | `ᶜ`     | `ᵉ`     | `ᵍ`     | `ʰ`     | `ᵐ`     | `ⁿ`     | `ᵖ`     | `ʳ`     | `ᵗ`     | `ᵛ`     | `ʷ`     | `ˣ`     | `ʸ`     | `ᴬ`
      | `00A0`  | `1D47`  | `1D9C`  | `1D49`  | `1D4D`  | `02B0`  | `1D50`  | `207F`  | `1D56`  | `02B3`  | `1D57`  | `1D5B`  | `02B7`  | `02E3`  | `02B8`  |
0     |         | `\^b`\* | `\^c`\* | `\^e`\* | `\^g`\* | `\^h`\* | `\^m`\* | `\^n`\* | `\^p`\* | `\^r`\* | `\^t`\* | `\^v`\* | `\^w`\* | `\^x`\* | `\^y`\* |
>\* non official HP trigraph sequence


Char    | Unicode      | Code (hex)
------- | ------------ | ----------
` `     | ` `          | `00`
`\^b`   |              | `01`
`\^c`   |              | `02`
`\^e`   |              | `03`
`\^g`   |              | `04`
`\^h`   |              | `05`
`\^m`   |              | `06`
`\^n`   |              | `07`
`\^p`   |              | `08`
`\^r`   |              | `09`
`\^t`   |              | `0a`
`\^v`   |              | `0b`
`\^w`   |              | `0c`
`\^x`   |              | `0d`
`\^y`   |              | `0e`
`\^_A`  |              | `0f`
`\^c`   |              | `10`
`\^F`   |              | `11`
`\^G`   |              | `12`
`\^k`   |              | `13`
`\^R`   |              | `14`
`\^_o`  |              | `15`
`\^d`   |              | `16`
`\^h-`  |              | `17`
`\^T`   | \thick{^t}   | `18`
`\Ga`   |              | `19`
`\Gl`   |              | `1a`
`\O/`   |              | `1b`
`\Gg`   |              | `1c`
`\^GS`  |              | `1d`
`\oo`   |              | `1e`
`\Ge`   |              | `1f`
` `     | ` `          | `20`
`!`     | `!`          | `21`
`"`     | `"`          | `22`
`\GH`   |              | `23`
`e`     | `e`          | `24`
`%`     | `%`          | `25`
`\^-`   |              | `26`
`'`     | `'`          | `27`
`(`     | `(`          | `28`
`*`     | `*`          | `2a`
`+`     | `+`          | `2b`
`,`     | `,`          | `2c`
`-`     | `-`          | `2d`
`.`     | `.`          | `2e`
`/`     | `/`          | `2f`
`0..9`  | `0..9`       | `30..39`
`:`     | `:`          | `3a`
`\[]`   |              | `3b`
`<`     | `<`          | `3c`
`=`     | `=`          | `3d`
`>`     | `>`          | `3e`
`?`     | `?`          | `3f`
`;`     | `;`          | `40` \*
`A..Z`  | `A..Z`       | `41..5a`
`[`     | `[`          | `5b`
`b`     | `\roman{b}`  | `5c`
`]`     | `]`          | `5d`
`^`     | `^`          | `5e`
`_`     | `_`          | `5f`
`o`     | `o`          | `60`
`a..z`  | `a..z`       | `61..7a`
`\_b`   |              | `7b`
`\<-`   | `&#x2190;`   | `7c`
`s`     | `s`          | `7d`
`\^'-'` |              | `7e`
`?`     | `\small{?}`  | `7f`
`n`     | `n`          | `80`
`\:-`   | `&#x00F7;`   | `81`
`\.x`   | `&#x00D7;`   | `82`
`\v/`   | `&#x221A;`   | `83`
`\.S`   | `&#x222B;`   | `84`
`\GS`   | `&#x03A3;`   | `85`
`\/>`   | `&#x25B8;`   | `86`
`\pi`   | `&#x03C0;`   | `87`
`\[]`   |              | `88`
`\<=`   | `&#x2264;`   | `89`
`\>=`   | `&#x2265;`   | `8a`
`\=/`   | `&#x2260;`   | `8b`
`\_y`   |              | `8c`
`\->`   | `&#x2192;`   | `8d`
`\_x`   |              | `8e`
`\Gm`   |              | `8f`
`\_10`  |              | `90`
`\^^2`  | `&#x00B2;`   | `91`
`\^-1`  |              | `92`
`\^x`   |              | `93`
`\^^o`  | `&#x00B0;`   | `94`
`"`     |  `”`         | `95`
`d`     |  `d`         | `96`
`\...`  |              | `97`
`\_!`   |              | `98`
`b/c`   |              | `99`
`d/c`   |              | `9a`
`\^x`   |              | `9b`
`S`     |              | `9c`
`\Gs`   |              | `9d`
`\Gh`   | `&#x03B8;`   | `9e`
`^\x-`  | `^bar{x}`    | `9f`
`^\y-`  | `^bar{y}`    | `a0`
`^\=/`  | `^{\=/}`     | `a1`
`^\<=`  | `^{\<=}`     | `a2`
`\^<`   |              | `a3`
`\^>`   |              | `a4`
`^\>=`  | `^{\>=}`     | `a5`
`~`     |              | `a6`
`\^a`   |              | `a7`
`\^=`   |              | `a8`
`\__x`  |              | `a9`
`\Gd`   |              | `aa`
`r`     | `r`          | `ab`
`d/d`   |              | `ac`
`\.(`   |              | `ad`
`\Gs`   | `&#x03C3;`   | `ae`
`\x-`   | `x&#x00AF;`  | `af`
`\y-`   | `y&#x00AF;`  | `b0`
`\x^`   | `x&#x0302;`  | `b1`
`\y^`   | `&#x0177;`   | `b2`
`m`     | `m`          | `b3`
`^\^3`  |              | `b4`
`._.`   |              | `b5`
`/!`    |              | `b6`
`\^O`   |              | `b7`
`\^1`   |              | `b8`
`\^2`   |              | `b9`
`\^3`   |              | `ba`
`\^4`   |              | `bb`
`\^5`   |              | `bc`
`\^6`   |              | `bd`
`\^7`   |              | `be`
`\^8`   |              | `bf`
`\^9`   |              | `c0`
`\_w`   |              | `c1`
`c`     | `c`          | `c2`
`a`     | `a`          | `c3`
`\^A`   |              | `c4`
`\^B`   |              | `c5`
`\^C`   |              | `c6`
`\^D`   |              | `c7`
`\^E`   |              | `c8`
`\^F`   |              | `c9`
`\^G`   |              | `ca`
`\^H`   |              | `cb`
`\^I`   |              | `cc`
`\^J`   |              | `cd`
`\^K`   |              | `ce`
`\^L`   |              | `cf`
`\^M`   |              | `d0`
`\^N`   |              | `d1`
`\^O`   |              | `d2`
`Z`     | `\roman{Z}`  | `d3`
`n`     | `\roman{n}`  | `d4`
`T`     | `\roman{T}`  | `d5`
`P`     | `\roman{P}`  | `d6`
`\^m`   |              | `d7`
`\^a`   |              | `d8`
`z`     | `z`          | `d9`
`\_p`   |              | `da`
`*`     | `*`          | `db`
`\∣^`   | `&#x2191;`   | `dc`
`\∣v`   | `&#x2193;`   | `dd`
`'`     |              | `de`
`\).`   |              | `df`
`'`     |              | `e0`
`\Y_`   |              | `e1`
`\^.`   |              | `e2`
`\^u`   |              | `e3`
`\((`   | \thick{(}    | `e4`
`\))`   | \thick{)}    | `e5`
`\^^b`  |              | `e6`
`\^_E`  |              | `e7`
`\^x^`  |              | `e8`
`\^y^`  |              | `e9`
`\^?`   |              | `ea`
`h`     | `\roman{h}`  | `eb`
`i`     | `&#x1D4BE;`  | `ec`
`\^P`   |              | `ed`
`\^Q`   |              | `ee`
`\^R`   |              | `ef`
`\^S`   |              | `f0`
`\^T`   |              | `f1`
`\^U`   |              | `f2`
`\^V`   |              | `f3`
`\^W`   |              | `f4`
`\^X`   |              | `f5`
`\^Y`   |              | `f6`
`\^Z`   |              | `f7`
`\^+`   |              | `f8`
`\^i`   |              | `f9`
`\^Gh`  |              | `fa`
`\^o`   |              | `fb`
`d`     | `\roman{d}   | `fc`
`,`     | `\thick{,}`  | `fd`
`.`     | `\thick{.}`  | `fe`
`\∣>`   | `&#x25B6;`   | `ff`


Specials | Unicode      | Code (hex)
-------- | ------------ | ----------
`c`      |              | `10`
`g`      |              | `04`
`G`      |              | `12`
`Vm`     |              | `f3 06`
`NA`     |              | `d1 0f`
`R\oo`   |              | `ef 1e`
`eV`     |              | `03 f3`
`me`     |              | `06 03`
`mp`     |              | `06 08`
`mn`     |              | `06 07`
`m\Gm`   |              | `06 8f`
`k`      |              | `13`
`h`      |              | `05`
`\h-`    |              | `17`
`\O/0`   |              | `1b 15`
`a0`     |              | `d8 15`
`\Ge0`   |              | `1f 15`
`R`      |              | `14`
`F`      |              | `11`
`u`      |              | `e3`
`\Gm0`   |              | `8f 15`
`\GmB`   |              | `8f c5`
`\GmN`   |              | `8f d1`
`\Gmp`   |              | `8f 08`
`\Gme`   |              | `8f 03`
`\Gmn`   |              | `8f 07`
`\Gm\Gm` |              | `8f 8f`
`re`     |              | `09 03`
`Z0`     |              | `f7 15`
`\Glc`   |              | `1a 02`
`\Glcn`  |              | `1a 02 07`
`\Glcp`  |              | `1a 02 08`
`\Ga`    |              | `19`
`\Gs`    |              | `9d`
`t`      |              | `18`
`atm`    |              | `a7 0a 06`
`\Ggp`   |              | `1c 08`
`C1`     |              | `c6 b8`
`C2`     |              | `c6 b9`
`G0`     |              | `ca 15`
`e`      |              | `03`
`^`      | `&#x005E;`   | `5e`
` `      |              | `20`
`\x-`    | `x&#x00AF;`  | `af`
`\y-`    | `y&#x00AF;`  | `b0`
`\^o`    | `&#x00B0;`   | `94`
`\^2`    | `&#x00B2;`   | `91`
`\.x`    | `&#x00D7;`   | `82`
`\:-`    | `&#x00F7;`   | `81`
`\y^`    | `&#x0177;`   | `b2`
`n`      |              | `80`
`r`      |              | `ab`
`m`      |              | `b3`
`b`      |              | `7b`
`d`      |              | `FC`
`h`      |              | `eb`
`o`      |              | `60`
`b`      |              | `5c`
`\x^`    | `x&#x0302;`  | `b1`
`\GS`    | `&#x03A3;`   | `85`
`\Gh`    | `&#x03B8;`   | `9e`
`\pi`    | `&#x03C0;`   | `87`
`\Gs`    | `&#x03C3;`   | `ae`
`\->`    | `&#x2192;`   | `8d`
`\!>`    | `&#x25B6;`   | `ff`
`i`      | `&#x1D4BE;`  | `ec`
`sx`     |              | `7d 8e`
`sy`     |              | `7d 8c`


## Links (Wikipedia)
- [Mathematical operators and symbols in Unicode](https://en.wikipedia.org/wiki/Mathematical_operators_and_symbols_in_Unicode)
- [RPL character set](https://en.wikipedia.org/wiki/RPL_character_set)
- [List of XML and HTML character entity references](https://en.wikipedia.org/wiki/List_of_XML_and_HTML_character_entity_references)
- [Help:Displaying a formula](https://en.wikipedia.org/wiki/Help:Displaying_a_formula) with Tex
- [Physical constant](https://en.wikipedia.org/wiki/Physical_constant)