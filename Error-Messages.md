# Error messages

Error messages cause the parser to immediately stop assembling your file. 

## Can't use this outside macro

You have used a directive outside a macro definition that can only be used inside a macro definition. This includes directives like **ENDM** and **LOCAL**. For example,

  DATASEG
  ENDM            ; error, not inside macro

## Code or data emission to undeclared segment

A statement that generates code or data appears outside the section selected by one of the simplified section directives. For example:

  IDEAL
  P35S
  MODEL TINY

  LBL A           ; error, code without CODESEG

  END

## Declaration needs name

You have used a directive that needs a symbol name, but none has been supplied. For example:

  DATASEG
    EQU '123'     ; error, EQU needs a name

## Duplicate dummy argument: _

A macro defined with the **MACRO** directive has more than one dummy parameter with the same name. For example,

  MACRO XYZ v, v  ; error, duplicate dummy name
    v
    STO(I)
    ...
  ENDM

Each dummy parameter in a macro definition must have a different name.

## Expecting SEGMENT keyword

The parser expected one of the supported section directives **STACK**, **DATASEG**, or **CODESEG**. The error text retains the TASM-style term SEGMENT even though explicit **SEGMENT ... ENDS** syntax is not supported.

## Expecting segment or group quantity

A statement inside a section does not use the declaration form required for that section. For example:

  DATASEG
    AA EQU 0
    BB FOO 1      ; error, FOO is not EQU

For stack assignments, **SET** is required in a **STACK** section.

## Extra characters on line

A valid expression was encountered, but there are still characters left on the line. For example,

  MACRO a b       ; missing ',' between a and b

This error often happens in conjunction with another error that caused the expression parser to lose track of what you intended to do.

## Labels can't start with numeric characters

You have entered a symbol that is neither a valid number nor a valid symbol name, such as _123XYZ_.

## Missing end quote

A string or character constant did not end with a quote character. For example,

  %TITLE 'X       ; missing ' after X
  DISPLAY "abc    ; missing " at end of ABC

You should always end a character or string constant with a quote character matching the one that started it.

## Missing macro ID

A macro defined with the **MACRO** directive has not been given a name. For example,

  MACRO           ; error, no name
    RTN
  ENDM

Macros must always be given a name when they are defined.

## Missing or illegal language ID

You have entered something other than one of the allowed language identifiers after the required **IDEAL** directive. The supported header uses the following order:

  IDEAL
  P35S
  MODEL TINY

## Model must be specified first

You used one of the simplified section directives without first specifying a memory model. For example:

  IDEAL
  P35S
  CODESEG         ; error, no MODEL first

You must specify the memory model using **MODEL TINY** before using **STACK**, **DATASEG**, or **CODESEG**.

## Need expression

An expression has an operator that is missing an operand. For example,

  STACK
    REGT SET      ; missing expression

or:

  DATASEG
    BB EQU        ; missing expression

## Need quoted string

You have entered something other than a string of characters between quotes where it is required. Several directives require their argument to be a quoted string. For example,

  DISPLAY "ALL DONE"

## Illegal instruction

A source line starts with a symbol that is neither one of the known directives nor a valid instruction mnemonic.

  CODESEG
    RET           ; should be "RTN"

## Illegal local argument

The **LOCAL** directive inside a macro definition has an argument that is not a valid symbol name. For example,

  MACRO x
    LOCAL 123     ; not a symbol
  ENDM

## Illegal macro argument

A macro definition has a dummy argument that is not a valid symbol name, or a macro invocation supplies the wrong number of arguments. For example,

  MACRO X 123
  ENDM

  MACRO XYZ first, second
    ...
  ENDM
  XYZ value       ; error, second argument is missing

## Illegal number

A number contains one or more characters that are not valid for that type of number. For example,

  0ABCGh

Here, G is not a valid letter in a hexadecimal number.

## Illegal origin address

You have entered an invalid address or label operand for an instruction that expects an origin address, such as **GTO** or **XEQ**.

## Illegal radix

The number supplied to the **RADIX** directive that sets the default number radix is invalid. For example,

  RADIX 7         ; no good

The radix can only be set to one of 2, 8, 10, or 16. The number is interpreted as decimal no matter what the current default radix is.

## Illegal segment address

This error appears if an label specified as a constant segment address; for example:

  CODESEG
  A001:           ; error, label looks like an address
    LBL A

## Labels can't start with numeric characters

You have entered a symbol that is neither a valid number nor a valid symbol name, such as **123ABC**.

## Need expression

An statement is missing the expression after the type specifier. For example:

  DATASEG
    AA EQU 'a'
    BB EQU        ; error, BB has no expression after EQU

## Open segment

A new section directive or **END** was encountered while the current section parser was still expecting a valid statement. Sections are selected by **STACK**, **DATASEG**, and **CODESEG** and end implicitly at the next section selector or **END**. Explicit **ENDS** syntax is not supported.

## Symbol already defined

The indicated symbol has previously been declared with the same type. For example:

  DATASEG
    AA EQU 1
    AA EQU 2      ; error, AA already defined

## Symbol already different kind

The indicated symbol has already been declared before with a different type. For example:

  DATASEG
    ret EQU 1

  CODESEG
  ret:            ; error, ret already defined
    RTN

## Unknown character

The current **EQU** string contains a character that is not part of the supported HP calculator character set. For example:

  DATASEG
    AA EQU 'A?'   ; error if '?' is not a supported character

## Unexpected end of file (no END directive)

The source file does not have an **END** directive as its terminating statement. All source files must have an **END** statement.

## Unmatched ENDS

This error message is retained for reference, but explicit **ENDS** syntax is no longer supported by the assembler. Sections selected with **STACK**, **DATASEG**, and **CODESEG** end implicitly when the next section selector or **END** is encountered.
