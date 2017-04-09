# description
Files saved in the Commodore 64 "Turbo Tape" format, which was a popular alternative to the built-in ROM-based loading system.

# platform details
* `-platform=c64turbotape`

For example, load Turbo Tape files from sound file sound.wav:

`java -jar PATHTOJAR -platform=c64turbotape sound.wav`

# output format
Output filename is:

`unnamed.turboTape64.<hash>.commodore.<extension>`

where

* `unnamed` is the filename, as there isn't a way to store a filename in the format
* `<hash>` is a hash of the file contents, to differentiate between files of the same name but different content
* `<extension>` is either an emulator file `PRG`, or the raw binary contents `bin`, or a text rendition `txt`

For example:

`unnamed.turboTape64.d5ff1245.commodore.PRG`: a Commodore 64 turbo tape file

`unnamed.turboTape64.d5ff1245.commodore.txt`: the same file but rendered as ASCII -- attempts to render as a Basic program

# maturity: experimental

### input coverage: medium
* only one file format I know about: a binary file, but this could contain machine code, a Basic program, etc. All should be supported as input
* maturity will be changed to "high" once enough test data confirms that these program types work consistently
* I am not sure whether I can get the load address consistently from the preceding ROM-loader machine code stub. So currently no load address available; just assumes that this is a Basic program at loads at 0x0801.

### output coverage: low
* emulator file output: PRG files, but assumes a load address of 0x0801
* binary file output: complete file contents output, starting immediately after the synchronisation sequence
* ASCII file output: Decodes all files as Commodore Basic v2 ASCII. If the data was not a Basic program, it will still be interpreted as such
* will change maturity to "medium" if I can reliably detect the load address and include it in PRG files, and to inform whether to interpret the data as a Basic program

### test data: experimental
* Cascade Cassette 50 for the C64 contains 50 instances of Turbo Tape files
* need more turbo tape examples, ideally not Basic programs

### reliability: medium
* seems to open files pretty reliably, at least with the test data that I have

### error recovery: medium
* turbo tape has no error detection in the format (e.g. no checksums or parity bits)
* variable time length encoding for 1 and 0 bits makes error recovery difficult
* will change maturity to "high" if I can implement a strategy to reliably recover from one missed byte
