# Assembler 

## Assembler Instructions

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


## Assembler Trigraphs

Assembler Trigraphs for plaintext output

Display   | Trigraph  | Description
--------- | --------- | ---------------
`⇦`       | `\BS`     | BackSpace \*
`🄲`       | `\CC`     | Cancel Char \*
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
`𝒾`       | `\im`     | Mathematical i
`˟`       | `\^x`     | sup-x \*
`x̂`      | `\x^`     | x-hat
`ŷ`       | `\y^`     | y-hat
`ȳ`       | `\y-`     | y-bar
>\* non EQN trigraph sequences
