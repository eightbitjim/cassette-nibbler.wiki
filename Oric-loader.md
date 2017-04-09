# description
The files saved by the Oric 1 and Oric Atmos.

# platform details
* `-platform=oric1 -platform=oricatmos` : Oric Basic and machine code files.

The formats of both the Oric 1 and Atmos are the same, except there is a small difference in the Basic file encoding between the two computers. Therefore the platform support is identical, except on occasion you need to choose the correct Oric platform when viewing the ASCII contents of a Basic file.

Both formats are enabled by default, so decoding an Oric file typically results in one set of files for the Oric 1 and another (usually identical) set of files for the Oric Atmos.

For example, to load Oric 1 only basic files:

`java -jar PATHTOJAR -platform=oric1 inputfile.wav`

If you are having trouble decoding files reliably, try the `-differentiate` command line option.

# maturity: low

### input coverage: medium
* Basic programs
* machine code programs

### output coverage: medium
* binary file output
* emulator file: Oric TAP file
* ASCII file output: all files are decoded as Oric 1 or Oric Atmos Basic ASCII (depending which platform was selected)

### test data: low
* Oric 1 and Oric Atmos Cascade Cassette 50 (Oric 1 cassette needed `-differentiate` command line option)
* Oric Ultima Zone
* Oric Land of Illusion

### reliability: low
* successfully decoded the limited files I have tried so far
* however, required the `-differentiate` command line option for the Oric 1 Cascade Cassette 50 as the signal appeared to be out of phase. Not sure if this is normal, or a problem with the particular test data.
* when more test data has been successfully loaded then I may increase this to medium

### error recovery: low
* attempts to recover partially complete files
* attempts to recover files with incorrect parity bits
* no file checksums so cannot tell whether file was loaded correctly, beyond the indication from each byte's parity bit

