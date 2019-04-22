## Symbols
A symbol in programming is a primitive data type whose instances have a unique human-readable form. Symbols can be used as identifiers. 

The Assembler provides a number of symbols that you can use in your programs. These symbols can have different values at different places in your source file, and are similar to equated symbols you define using the EQU directive. When the Assembler encounters one of these symbols in your source file, it replaces it with the current value of that predefined symbol.

### Stack symbols
You can predefined the registers with the **REGX**, **REGY**, **REGZ** or **REGT** symbols. These symbols define the different register `X`, `Y`, `Z` and `T` of the stack, as shown in the following example:
```assembler
SEGMENT STACK
  REGX SET 1
  REGT SET 3.14
ENDS
```
The syntax of the value field for each based on the capability of the register.

### Defining labels
The **:** operator defines a code label, and has the syntax:

```assembler
name:
```

where _name_ is a symbol that you haven't previously defined in the source file. You can place a near code label on a line by itself or at the start of a line before an instruction. You usually would use a code label as the destination of a `GOTO` or `XEQ` instruction.

### TIME
The **TIME** symbol defines a text equate that represents the current time. The exact format of the time string is determined by the operating system and the country code.

### DATE
The **DATE** symbol defines a text equate that represents today's date. The exact format of the date string is determined by the operating system and the country code
