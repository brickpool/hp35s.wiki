## Directives
In programming, a directive is a language construct that specifies how the Assembler should process its input. Directives are not part of the grammar of a programming language.

The Assembler directives, also referred to as pseudo-operations, generally specify such information as the target plattform, mark separations between code sections, invoke macros, define reserved memory areas, and so on. Assemblers use a specific syntax to differentiate pseudo-operations from instructions, such as the pseudo-operations **END**, which might direct the assembler to stop assembling code.

### EQU
The **EQU** directive defines a string, or number. To use it, specify the following syntax,

```assembler
name EQU expression
```
where name is assigned the  _expression_. _name_ must be a new symbol name that you haven't previously defined in a different manner.

### SET
The Assembler provides the **SET** directives that let you assign a values to a registers. The **SET** directive defines only a numeric equate. To use it, specify

```assembler
name SET expression
```

Where _name_ is assigned the result of evaluating expression, which must evaluate a register within a stack segment. _name_ can either be a new symbol name, or a symbol that you previously defined with **SET**. 

### END
Use the **END** directive to mark the end of your source file. The syntax looks like this:

```assembler
END [ startaddress ]
```

_startaddress_ is an optional symbol or expression that specifies the address in your program where you want execution to begin. _startaddress_ can be an address within the current program; it can also be an external symbol defined in another program. The Assembler ignores any text after the **END** directive in the source file.

Example:
```assembler
MODEL HP35s
SEGMENT CODE
start:
; Body of program goes here
ENDS
END start   ; program entry point is 'start'
this line is ignored
```

### RADIX
You can use the **RADIX** directives to change the current default radix and the decimal seperator. Use the following syntax:
```assembler
RADIX expression
```
expression must have a value of either `2` (binary), `8` (octal), `10` (decimal), `16` (hexadecimal), `POINT` (dot) or `COMMA`. The Assembler assumes that the current default radix is decimal and the default decimal seperator is point as while it processes the **RADIX** directive.

### language directives
The Assembler provides directives and predefined symbols that let you use the instructions included for particular calculator language. The HP calculator family provides a variety of programming language for you to use. The assembler supports the following directives:

Directives | Meaning
---------- | ----------------------------------------------------------------------------------------------------------------------------------
P35S       | Enables assembly of the polish instructions and disables all infix instructions available only on the HP 35s calculator (RPN mode)
I35S       | Enables assembly of the infix instructions and disables all polish instructions available only on the HP 35s calculator (ALG mode)
>Table language directives

### MODEL
The **MODEL** directive lets you specify a language for the procedures in your program. Here's the syntax for the **MODEL** directive:

```assembler
MODEL language
```

_language_ specify the default procedure calling conventions/and the default syntax of your program code. You must specify the language otherwise the Assembler generate an error. You can additionally override the default language by using the language directive.

### SEGMENT
The **SEGMENT** directive opens a segment. All code or data following it will be included in the segment, until a corresponding **ENDS** directive closes the segment. The syntax for the **SEGMENT** directive is:

```assembler
SEGMENT [name] type
```

_name_ is the name of the segment. You should name segments according to their usages. The segment name is a string that helps you to identify your segments. 

_type_ tells the Assembler how to handle the segment. A program needs at least a code segment (type `CODE`). Data and stack are using an extra segment with is own type attribute. The following table lists the legal values of the segment type. The type attribute for the segment directive is mandatory. If you don't specify the type, the Assembler generate an error.

Type value | Meaning
---------- | ------------------------------------------------------------------
CODE       | Begins or continues the module's code segment. 
DATA       | Begins or continues the module's default initialized data segment.
STACK      | Begins or continues a module's stack segment.
> Table segment types

Note that you can generate more than one segment per module in this way.

### ENDS
You use the **ENDS** directive to close a segment. You must use the **ENDS** directive to close any segments opened with the **SEGMENT** directive. Here's the syntax of the ENDS directive:

```assembler
ENDS [name]
```

_name_ specifies the name of the segment to be closed. If the segment has no names, it is an unnamed segment. In this case, the type can optionally be specified. The Assembler will report an error message if name doesn't agree with the segment currently open. If you don't specify a name, the Assembler assumes the currently-open segment.

### %TITLE
The **%TITLE** directive sets the title in the listing file. **%TITLE** has the following syntax:

```assembler
%TITLE "text"
```

The title text appears at the top of each page, after the name of the source file and before any subtitle set with the **%SUBTTL** directive. You can use **%TITLE** as many times as you want.

### %SUBTTL
The **%SUBTTL** directive sets the subtitle in the listing file. **%SUBTTL** has the following syntax:

```assembler
%SUBTTL "text"
```

The subtitle appears at the top of eachpage, after the name of the source file, and after any title set with **%TITLE**. You can place as many **%SUBTTL** directives in your program as you wish. Each directive changes the subtitle that will appear at the top of the next listing page.

### DISPLAY
The Assembler provides the **DISPLAY** directives that let you display a string on the console during assembly. You can use these directive to report on the progress of an assembly, either to let you know how far the assembly has progressed, or to let you know that a certain part of the code has been reached. The syntax for **DISPLAY** is

```assembler
DISPLAY "text"
```

where _text_ is a quoted string, that display a message on screen.
