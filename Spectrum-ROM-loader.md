# description
The files saved by ZX Spectrum computers using the standard LOAD and SAVE routines. Currently sequential files (variables) are not supported. 

# platform details
* `-platform=spectrum` : ZX Spectrum, all versions

For example, load ZX spectrum basic files, recovering from damaged files where possible:

`java -jar PATHTOJAR -platform=spectrum inputfile.wav`

# output format
Output filename is:

`<filename>.<type>.<hash>.zxspectrum.<extension>`

where

* `<filename>` is the filename from the original file, or `unnamed` if the filename was empty. If the file is incomplete (e.g. missing data at the start or end) then the filename additionally has `.incomplete`
* `<type>` is the file type of the original file, see below
* `<hash>` is a hash of the file contents, to differentiate between files of the same name but different content
* `<extension>` is either an emulator file `TAP`, or the raw binary contents `bin`, or a text rendition `txt`

where `<type>` is:

* `program`: a Basic program
* `bytes`: machine code or other memory data
* `characters`: string files (currently not supported as a decoding format for `txt` file output)
* `numbers`: Basic number variables (currently not supported as a decoding format for `txt` file output)
* `unknown`: not possible to determine the file type, probably due to missing data at the start of the file

For example:

`wall.program.d5ff1245.zxspectrum.TAP`: a file called "wall" saved as an emulator TAP file

`wall.program.d5ff1245.zxspectrum.TAP`: the same file but rendered as ASCII -- attempts to render as a Basic program

# maturity: low

### input coverage: medium
* basic programs (`program:`)
* machine code bytes (`bytes:`)
* saved number variables (`numbers:`) - untested
* saved strings (`characters:`) - untested

### output coverage: medium
* emulator file output: Spectrum TAP file. Only tested on Basic files currently.
* binary file output: binary file contents, minus the header information
* ASCII file output: Sinclair Basic file decoded and output as ASCII. Currently no support for `numbers` or `characters` files.
* will increase maturity level once `numbers` and `characters` files supported, and tested PRG files across complete set of file types.

### test data: low
* some old cassettes with Basic programs from my family members. Tape quality varies greatly. 
* various commercial cassettes
* Sinclair Horizons cassette
* Cascade Cassette 50
* files generated on my ZX Spectrum and saved as part of the JUnit tests for cassette-nibbler, including deliberately damaged files
* need test data for `numbers` and `characters` files

### reliability: medium
* seems to work consistently, and for quite poor quality files
* if error recovery is enabled, occasionally misidentifies MSX and Oric files as damaged Spectrum files without a header

### error recovery: medium
* attempts to recover partially complete files, e.g. files with no ending
* recovers files with no header (i.e. only the second data block present)
* tolerates files with incorrect checksums.
* cannot recover from missed bits as bit encoding length varies
* will increase maturity if I can reliably recover from missed bits

# Format notes
## General

## Pulse format
Pulse lengths are measured in "T-states", where one T-state is 1/3500000 seconds. Five pulse lengths:

* Pilot tone: 2168 T-states
* Sync pulse 1: 667 T-states
* Sync pulse 2: 735 T-states
* Zero bit: 855 T-states
* One bit: 1710 T-states

## Bit encoding
Zero and one bits encoded as single pulses of length 855 and 1710 T-states.

## Byte encoding
Most significant bit first. No padding between bytes.
