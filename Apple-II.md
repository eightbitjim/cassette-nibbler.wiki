# description
The files saved by the Apple II computer. Support for this format is still work in progress, as it does not output emulator files, and I only have been able to test it on one file so far. Applesoft Basic is the only supported file format at present.

# platform details
* `-platform=apple2`

For example, to load Apple only basic files:

`java -jar PATHTOJAR -platform=amstrad inputfile.wav`

# maturity: experimental

### input coverage: low
* tokenised Applesoft Basic program
* identifies Integer Basic programs but won't decode the Basic tokens yet
* no support at present for machine code programs (this has been added, but has been disabled for the present as it frequently incorrectly identifies ZX Spectrum files as Apple files)

### output coverage: low
* converts tokenised Applesoft basic to ASCII text
* binary file contents output as ".bin" file
* no emulator file format yet supported; emulator file is identical to binary file

### test data: experimental
* only one commercial cassette, but it had 50 tokenised Basic programs that decoded successfully.

### reliability: low
* not yet enough test data to confirm reliability

### error recovery: low
* calculates and will tolerate invalid checksums
* lack of information in file headers makes it difficult to identify errors, or even the file type
