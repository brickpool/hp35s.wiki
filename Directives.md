## Directives

A directive is a language construct that controls how the assembler processes
its input. Directives are interpreted during assembly and are not emitted as
calculator instructions.

The assembler uses a syntax inspired by Borland TASM IDEAL mode where this maps
naturally to the HP calculator programming model. A source file selects the
syntax mode, target language, and memory model before declaring its stack,
data, and code sections:

    IDEAL
    P35S
    MODEL TINY

    STACK
        ; SET assignments

    DATASEG
        ; EQU definitions

    CODESEG
        ; calculator instructions

    END

`STACK`, `DATASEG`, and `CODESEG` are section selectors. A new section
directive implicitly ends the preceding section. The sections organize source
constructs but do not represent separate HP-35s address spaces.

`SET` assignments are accepted only in `STACK`, `EQU` definitions only in
`DATASEG`, and executable calculator statements only in `CODESEG`.

Explicit `SEGMENT ... ENDS` syntax is not supported.


### %TITLE

The **%TITLE** directive sets the title in the listing file. The syntax is:

    %TITLE "text"

The title text appears at the top of each listing page after the source file
name.

**%TITLE** is optional and, when present, must appear before **IDEAL**. It may
be used only once per source file.

Example:

    %TITLE "Connect Four for the HP-35s"
    IDEAL
    P35S
    MODEL TINY

    CODESEG
    start:
        RTN

    END start


### IDEAL

The **IDEAL** directive selects the assembler syntax mode.

    IDEAL

Only IDEAL mode is supported. IDEAL mode is enabled by default for a new
parser instance, so an explicit **IDEAL** directive is optional.

When present, **IDEAL** selects the same mode that is already active initially.
Macro definitions may therefore appear before an explicit **IDEAL** directive.

The target language and memory model still have to be selected as required
before the first section.

The target language directive must follow **IDEAL**.

Example:

    IDEAL
    P35S
    MODEL TINY


### language directives

Language directives select the calculator instruction set accepted by the
assembler.

The assembler currently supports:

Directive | Meaning
--------- | -------
P35S | Selects the HP 35s calculator instruction set.

The language directive is required after **IDEAL** and before **MODEL**.

Example:

    IDEAL
    P35S
    MODEL TINY

The language directive selects the target calculator language. It is separate
from the memory model selected by **MODEL**.


### MODEL

The **MODEL** directive selects the memory model used by the assembler.

The syntax is:

    MODEL TINY

Only the **TINY** model is supported.

The directive is required and must follow the language directive:

    IDEAL
    P35S
    MODEL TINY

For the HP-35s target, **MODEL TINY** represents the common target memory
model. The **STACK**, **DATASEG**, and **CODESEG** directives organize the
source into parsing contexts; they do not introduce independent target address
spaces.

The former syntax

    MODEL P35S

is not supported. **P35S** selects the target language, while **MODEL TINY**
selects the memory model.


### STACK

The **STACK** directive selects the section containing register **SET**
assignments.

The syntax is:

    STACK

Unlike the TASM `STACK size` form, **STACK** takes no size argument in this
assembler. Stack storage is described by the **SET** assignments in the
section.

Example:

    STACK
        REGX SET 4
        REGY SET 10

The section continues until another **STACK**, **DATASEG**, or **CODESEG**
directive, or **END**, is encountered.

**SET** assignments are accepted only while **STACK** is active.

Repeated **STACK** sections are permitted. Assignments to the same register
are combined, with a later assignment replacing the earlier value.


### DATASEG

The **DATASEG** directive selects the data section.

The syntax is:

    DATASEG

The section contains **EQU** definitions used by the target program.

Example:

    DATASEG
        FORMULA EQU 'A+B'
        MAXCOL  EQU 7

The section continues until another **STACK**, **DATASEG**, or **CODESEG**
directive, or **END**, is encountered.

**EQU** definitions are accepted only while **DATASEG** is active.

Repeated **DATASEG** sections are permitted and their definitions are combined
in source order.


### CODESEG

The **CODESEG** directive selects the executable code section.

The syntax is:

    CODESEG

Labels, calculator instructions, calculator literals, macro definitions, and
macro calls are accepted in this section.

Example:

    CODESEG

    start:
        LBL A
        RPN
        RTN

    END start

The section continues until another **STACK**, **DATASEG**, or **CODESEG**
directive, or **END**, is encountered.

**EQU** definitions and **SET** assignments are not accepted in **CODESEG**.
They belong to **DATASEG** and **STACK**, respectively.

Repeated **CODESEG** sections are permitted and their statements are combined
in source order.


### DISPLAY

The **DISPLAY** directive writes a quoted message to standard error (STDERR)
during assembly. It can be used to report assembly progress without adding
text to the generated listing on standard output (STDOUT).

The syntax is:

    DISPLAY "text"

_text_ may use single or double quotes. Each message is followed by a newline,
and messages are written in source order.

**DISPLAY** may appear after **MODEL**, between sections, or inside a
**CODESEG** section. It does not emit a calculator instruction or change label
addresses.

The unquoted **%OUT** directive is not supported.


### END

The **END** directive marks the end of the source file.

The syntax is:

    END [startaddress]

_startaddress_ is optional. When present, it must identify a previously
defined code label and specifies the program entry point.

Example:

    IDEAL
    P35S
    MODEL TINY

    CODESEG

    start:
        LBL A
        RPN
        RTN

    END start

Input following **END** is ignored.

**END** also implicitly terminates the currently active section. No **ENDS**
directive is required or supported.


### EQU

The **EQU** directive defines a numeric value or quoted string.

The syntax is:

    name EQU expression

_name_ must be a new symbol name.

Examples:

    DATASEG

        MAXCOL  EQU 7
        FORMULA EQU 'A+B'

**EQU** definitions are accepted only in **DATASEG**. They represent data used
by the target program rather than assembler-only constants detached from the
target memory model.

A numeric _expression_ is interpreted using the currently selected
**RADIX**, unless the literal has an explicit radix suffix.

### LOCAL

Use **LOCAL** at the beginning of a macro body to declare one or more labels
that are private to each macro expansion.

The syntax is:

    LOCAL label [, label ...]

Multiple **LOCAL** directives are allowed, but all of them must appear before
the first macro source line. A **LOCAL** directive encountered later in the
macro body is an error.

Example:

    MACRO LOOP
      LOCAL again, done

    again:
      GTO done

    done:
      RTN
    ENDM

Each declared name receives a unique internal **??dddd** identity for each
macro expansion. Definitions and matching **GTO**/**XEQ** references within
the same expansion use the same generated identity. Repeated calls of the
same macro receive different identities.

A declared **LOCAL** name is separate from source-level local labels controlled
by **LOCALS** and **NOLOCALS**. In particular, a name such as **@@retry**
declared with:

    LOCAL @@retry

is macro-local and is handled by the macro-local mechanism rather than the
normal **@@** local-label mechanism.

A macro may also reference ordinary labels supplied by or visible to the
calling source.

### LOCALS

Local code labels normally begin with the fixed prefix `@@` and are enabled
automatically.

The **LOCALS** directive explicitly enables local-label handling, for example
after **NOLOCALS**. It takes no parameters.

    LOCALS

Each nonlocal code label starts a local scope. A local label may be reused in
another scope, but not defined twice in the same scope. Definitions and
references are case-insensitive and belong to the current scope. A reference
does not search earlier scopes.

Local labels are resolved internally to generated **@@dddd** identities.
The generated identity is shared by the declaration and its matching
**GTO**/**XEQ** references within that scope.

Labels before the first nonlocal label belong to an initial scope.

Example:

    IDEAL
    P35S
    MODEL TINY

    CODESEG

    start:
        LBL A
        GTO @@loop

    @@loop:
        RPN
        GTO @@loop

    next:
        GTO @@loop

    @@loop:
        RTN

    END start

The two `@@loop` labels above are distinct.

Section boundaries do not start or end a local scope. 

The local-label scope is semantic parser state and is not encoded by prefixing
the global label name to an **@@** label.

**LOCALS** and **NOLOCALS** may appear after **MODEL**, between sections, or
inside **STACK**, **DATASEG**, or **CODESEG**. Neither directive emits
instructions or changes label addresses.

Their setting and the current scope persist on the same parser instance.
Switching local-label handling does not itself create a scope.

**PROC** and **ENDP** are not supported, so there are no procedure scopes.

### NOLOCALS

The **NOLOCALS** directive disables special handling of `@@` names.

It takes no parameters:

    NOLOCALS

Local handling is enabled by default for a new parser instance.

While local handling is disabled, `@@` labels and references are ordinary
global names. A new nonlocal label therefore does not allow the same `@@` name
to be redefined.

They are therefore not rewritten to generated **@@dddd** identities while
**NOLOCALS** is active.

Existing scoped labels remain distinct from these global names.

Use **LOCALS** to enable local-label handling again.


### MACRO and ENDM

Use **MACRO** and **ENDM** to define a multiline macro.

The syntax is:

    MACRO name [parameter [, parameter]...]
        ; macro body
    ENDM

_name_ is the macro identifier. It must not conflict with an existing or
reserved assembler symbol.

Formal parameters are case-insensitive identifiers. Their actual values are
source fragments and are substituted before the expanded macro body is parsed
as normal calculator source.

Example:

    MACRO PUSH value
      value
      STO(I)
      DSE I
    ENDM

    PUSH 9.1

The expansion is parsed as if the resulting source had appeared at the call
site.

Actual arguments are separated by commas at the top level. Commas inside
quoted strings or balanced parentheses, brackets, or braces belong to the
argument. For example:

    TEST 9.1,x<>?,"1, 2",[1,2]

passes four arguments:

    9.1
    x<>?
    "1, 2"
    [1,2]

Quoted text in the macro body is not changed by formal-parameter substitution.
Replacement text is substituted once and is not scanned again for another
formal parameter.

Macro calls may appear inside another macro expansion. Recursive expansion is
limited to prevent unbounded recursion.

A macro must be defined before it is called. A macro name occupies the normal
assembler symbol namespace and cannot be redefined as another symbol kind.

**ENDM** must terminate the macro definition on its physical source line.
Source following **ENDM** on the same line is an error.

### RADIX

The **RADIX** directive selects the default base for subsequent integer
literals without a suffix. It does not change the calculator's decimal
separator.

Use the TASM IDEAL-mode spelling **RADIX**, not **.RADIX**.

The syntax is:

    RADIX base

_base_ must be the decimal integer `2`, `8`, `10`, or `16`:

Value | Meaning
----- | -------
2 | binary
8 | octal
10 | decimal
16 | hexadecimal

The operand of **RADIX** itself is always interpreted as decimal, regardless of
the currently selected base.

Each new parser instance starts with radix 10.

**RADIX** may appear after **MODEL**, between sections, or inside **STACK**,
**DATASEG**, or **CODESEG**. Its setting is assembler-wide and persists across
section boundaries until another **RADIX** directive changes it.

The directive does not emit a calculator instruction or change label
addresses.

Do not confuse **RADIX** with the calculator instructions **RADIX.** and
**RADIX,**. Those instructions select the calculator's decimal-point or
decimal-comma display mode and emit code statements. They do not change the
assembler's numeric base.

Explicit suffixes override the current default radix:

Suffix | Meaning
------ | -------
`b` | binary
`o` | octal
`d` | decimal
`h` | hexadecimal

Suffixes and hexadecimal digits are case-insensitive.

For example, under **RADIX 16**:

    100      ; hexadecimal 100h, decimal 256
    129D     ; decimal 129
    101B     ; binary 101, decimal 5

Use:

    129Dh
    101Bh

when the final `D` or `B` is intended as a hexadecimal digit.

Unsuffixed integers must start with a digit. Hexadecimal values starting with
a letter require an `h` suffix.

Example:

    IDEAL
    P35S
    MODEL TINY

    CODESEG

        RADIX 16
        100         ; hexadecimal 100h, decimal 256

        RADIX 10
        100         ; decimal 100

        RADIX 2
        100         ; binary 100b, decimal 4

    END

The selected base applies to code literals, numeric instruction operands,
numeric **EQU** definitions, and **SET** assignments.

Unsuffixed non-decimal code literals retain their effective base so the
frontend can generate the corresponding calculator keystrokes. Numeric
instruction operands, **EQU** definitions, and **SET** assignments are
converted to numeric values; instruction operand ranges still apply after
conversion.

Numbers containing a decimal point or a negative exponent remain decimal, as
do vector and complex components.

Under **RADIX 16**, `1E7` is hexadecimal `1E7h`. Use an explicitly decimal
form when decimal interpretation is required.


### SET

The **SET** directive assigns a numeric value to a stack register.

The syntax is:

    register SET expression

**SET** assignments are accepted only while **STACK** is active.

Example:

    STACK

        REGX SET 4
        REGY SET 10

_expression_ is interpreted using the active **RADIX**.

The register must be one of the registers accepted by the target language. The
same register may be assigned more than once. A later assignment replaces the
earlier value.

**SET** describes stack-register state and does not define **DATASEG** data.


### Section summary

The three simplified section directives have distinct purposes:

Directive | Accepted source constructs
--------- | --------------------------
`STACK`   | register `SET` assignments
`DATASEG` | `EQU` definitions
`CODESEG` | labels, instructions, literals, and macro definitions/calls

A section ends implicitly when another section directive or **END** is
encountered.

The assembler does not support explicit:

    SEGMENT ...
    ENDS

syntax.


### Complete example

    %TITLE "Example"
    IDEAL
    P35S
    MODEL TINY

    STACK
        REGX SET 4

    DATASEG
        FORMULA EQU 'A+B'

    CODESEG

    start:
        LBL A
        0
        EQN FORMULA
        GTO start
        RTN

    END start

### Generated labels

The assembler reserves two internal label forms:

* **@@dddd** for scoped labels created by **LOCALS** handling
* **??dddd** for labels created from macro **LOCAL** declarations

Here, _dddd_ is exactly four decimal digits.

These forms are generated by the assembler and are not valid user-defined
label names. Other names beginning with **@@** or **??** are not affected
unless they match the reserved four-digit form.
