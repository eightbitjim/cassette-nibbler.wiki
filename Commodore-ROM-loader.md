# description
The files saved by Commodore computers using the standard LOAD and SAVE routines, or sequential files (OPEN "xxx", PRINT#1,"hello"). They were saved using a common format, although the Commodore 16 and plus4 used different frequencies.

Note, if you are having problems with this format and seem to have good quality input files, try using the `-invert` option.

# platform details
* `-platform=c64` : Commodore 64, 128, Vic 20 and PET
* `-platform=c16` : Commodore 16 and plus4

For example, load Commodore 64/128/Vic20/Pet and/or C16/plus4 files from sound.wav, recovering from damaged files:

`java -jar PATHTOJAR -platform=c64 -platform=c16 sound.wav`

# output format
Output filename is:

`<filename>.<type>.<machine>.<hash>.commodore.<extension>`

where

* `<filename>` is the filename from the file, or `unnamed` if empty
* `<type>` is the file type from the tape file (see below)
* '<machine>' is the machine, deduced from the load address of a Basic program. If this is not a basic program, it will be `ROMloader` as the general Commodore ROM-based loader
* `<hash>` is a hash of the file contents, to differentiate between files of the same name but different content
* `<extension>` is either an emulator file `PRG`, or the raw binary contents `bin`, or a text rendition `txt`

`<type>` is either:

* `prg`: relocatable (Basic) program
* `nrp.<load-address>`: non-relocatable (Machine code) program, and <load-address> is the position in memory that the file would load into
* `seq`: sequential (ASCII data) file
* `unknown`: file type not available, probably due to data corruption
* `orphan_data_block`: a data block with no header, so type is not known
* `orphan_seq_block`: some data from a sequential file, but there was no file header

For example:

`helloworld.prg.c64.d5ff1245.commodore.PRG`: a Commodore 64 Basic program called helloworld, in a file suitable for an emulator

`helloworld.prg.c64.d5ff1245.commodore.txt`: the same file but the Basic program listing is saved as ASCII

# maturity: medium

### input coverage: medium
* relocatable programs
* non-relocatable programs
* sequential files
* will be changed to "high" once enough test data confirms that these program types work consistently

### output coverage: medium
* emulator file output: PRG files
* ASCII file output: Decodes relocatable programs as Commodore Basic v2 ASCII. Sequential files and other file formats converted from PETSCII to ASCII.

### test data: medium
* my own cassettes from the Commodore 64 and 128. 
* various C64 commercial cassettes
* one C16/plus4 game
* Cascade Cassette 50s for C64 and Vic 20
* Victape computing magazine, issue 3
* Various Vic20 games

### reliability: medium
* seems to open files pretty reliably, at least with the test data that I have

### error recovery: medium
* attempts to recover byte frames with invalid parity bit. 
* attempts to re-align with byte-frames after an error based on timing. 
* recovers partial files, e.g. with missing header or data blocks.
* will change to "high" once enough test data confirms that this error recovery is consistent
