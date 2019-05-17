# Emulation File Format

## Some details

## Software
- The 35S has a limitation of 26 labels
- Variables and numbers are stored with a size of 35 bytes
- It looks like the format is little endian
- One command has a length of 3 bytes
- If the memory has been cleared, 30192 bytes are available for variables and program
- Programs are at the end of the memory
- The program commands are stored in descending order
- Used Memory: `shift` `MEM` / ChkSum `shift` `MEM` `ctrl` `SHOW`
- The Checksum algorithm is a variant of CRC-16-CCITT.

### Hardware
- The pictures inside shows the processor and a memory chip (epoxy 'blobs')
- The chip is most likely mounted using COB (Chip On Board)
- The sizes of the low-power SRAM is 256 Kbit (32 KB)
- The microcontroller based on a 6502 core with masked ROM
- The chip which is used is a SPLB31A (SunPlus) or GPLB31A (GeneralPlus)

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

Offset | Data Type | Size  | Name     | Content
------ | --------- | ----- | -------- | -------
1272   | Byte      | 1     | bStartId | Start: 47h
1273   | unknown   | 1920  | -        | binary
3193   | Byte      | 1     | bEndId   | End: 47h

## Index

Offset | Data Type | Size | Name      | Content
------ | --------- | ---- | --------- | -------------------------------------------
3194   | unknown   | 255  | -         | binary
3449   | Byte      | 1    | bLbl01    | FF=not used, 01=A, 02=B, ...
3450   | Word      | 2    | wPrgOfs01 | 0000=not used, Data Offset started at 17592
3452   | Byte      | 1    | bLbl02    | FF=not used, 01=A, 02=B, ...
3453   | Word      | 2    | wPrgOfs02 | 0000=not used, Data Offset started at 17592
...    | ...       | ...  | ...       |
3605   | Byte      | 1    | bLbl26    | FF=not used, 01=A, 02=B, ...
3606   | Word      | 2    | wPrgOfs26 | 0000=not used, Data Offset started at 17592

## Data

Offset | Data Type | Size   | Name      | Content
------ | --------- | ------ | --------- | ------------------------------------------------------------
17592  | Word      | 2      | wStartId  | 003Ah
17594  | unknown   | 2572   | -         | binary
20166  | ByteArray | 30192  | rgbMemory | Memory for variables and program
50358  | Word      | 2      | wEndId    | 3A00h

## Links
- [HP33S Checksum](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv016.cgi?read=93972)
- [HP-33s keystroke encoding and checksums](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv016.cgi?read=94346)
- [Internal view of the HP 35s](http://www.finetune.jp/~lyuka/interests/calc/hp35s/)
- [HP35S assembly methods](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv017.cgi?read=124908)
- [35s Modification](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv019.cgi?read=166055#166055)
- [HP 35s - No Firmware Update](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv021.cgi?read=218334)
- [HP 35s not very impressive](https://www.hpmuseum.org/cgi-sys/cgiwrap/hpmuseum/archv021.cgi?read=230075)
- [SunPlus 8502](http://forum.6502.org/viewtopic.php?f=3&t=2230)
- [SunPlus Functional desciption](http://forum.6502.org/download/file.php?id=4638&mode=view)
- [Datasheet GPLB31A](http://www.generalplus.com/doc/ds/GPLB31AV14_ds.pdf)
- [Generalplus FortisIDE](http://www.generalplus.com/1LVlangLNxxSVyySNservice_n_support_d)
- [Hungarian notation](https://en.wikipedia.org/wiki/Hungarian_notation)
