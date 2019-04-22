# Emulation File Format

Little Endian

## Header

Offset | Data Type | Size | Name     | Content
------ | --------- | ---- | -------- | -----------------------------------------------------------
0      | C-String  | 28   | szFileId | ASCII-String Zero Terminated: "SPLB3X-SIMULATOR-STATE-FILE"
28     | unknown   | 352  | -        | binary
380    | C-String  | 8    | szProcId | ASCII-String Zero Terminated: "SPLB31A"
388    | reserved  | 388  | -        | default 0
636    | C-String  | 6    | szCoreId | ASCII-String Zero Terminated: "F6502"
642    | unknown   | 254  | -        | default 0
896    | reserved  | 376  | -        | binary

## Display

Offset | Data Type | Size  | Name      | Content
------ | --------- | ----- | --------- | -------
1272   | Byte      | 1     | byStartId | Start: 47h
1273   | unknown   | 1920  | -         | binary
3193   | Byte      | 1     | byEndId   | End: 47h

## Index

Offset | Data Type | Size | Name     | Content
------ | --------- | ---- | -------- | -------------------------------------------
3194   | unknown   | 255  | -        | binary
3195   | Byte      | 1    | byLbl1   | FF=not used, 01=A, 02=B, ...
3196   | Word      | 2    | wPrgOfs1 | 0000=not used, Data Offset started at 17592 


## Data

Offset | Data Type | Size  | Name     | Content
------ | --------- | ----- | -------- | ------------------------------------------------------------
17592  | Word      | 2     | wStartId | 003Ah
17594  | unknown   | 1782  | -        | binary
50358  | Word      | 2     | wEndId   | 3A00h
