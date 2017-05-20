# description
The files saved by the BBC Micro and Acorn Electron

# platform details
* `-platform=acorn1200` : BBC Micro and Acorn Electron normal speed (1200 baud) -- most files are saved in this format
* `-platform=acorn300` : BBC Micro and Acorn Electron slow speed (300 baud)

For example, load BBC basic files, recovering from damaged files where possible:

`java -jar PATHTOJAR -platform=acorn1200 inputfile.wav`

# output format
Output filename is:

`<filename>.<type>.[<load-address>.<execution-address>.]<hash>.acorn.<extension>`

where

* `<filename>` is the filename from the file, or `EMPTY` if empty
* `<type>` is the file type from the tape file, deduced from the execution address in the header (see below)
* `<load-address>` is the load address (decimal) in memory for machine code files. Omitted for all other file types
* `<execution-address>` is the execution address (decimal) in memory for machine code files. Omitted for all other file types
* `<hash>` is a hash of the file contents, to differentiate between files of the same name but different content
* `<extension>` is either an emulator file `PRG`, or the raw binary contents `bin`, or a text rendition `txt`

`<type>` is either:

* `basic`: Basic program
* `variables`: a Basic variables file, opened using OPENOUT Basic command
* `bytes`: a machine code program. It is deduced to be machine code if the execution address is not that used for either Basic programs or Basic variables files
* `unknown`: the file type could not be deduced. You should never see this, as it should default to `bytes`

For example:

`hello.basic.d5ff1245.acorn.txt`: a BBC Basic program called hello, saved as an ASCII rendition of the Basic program listing

`mc.bytes.1234.5678.346b1245.acorn.bin`: a machine code program called mc with a load address of 1234 (decimal) and an execution address of 5678 (decimal)

# maturity: experimental

### input coverage: low
* multi block files containing either Basic programs or machine code programs
* 1200 and 300 baud rate supported
* will increase maturity once I add other formats, specifically saved variables, and ASCII files

### output coverage: experimental
* no emulator output at present. Emulator file is just the same as the binary file
* binary file output: complete contents of file minus all headers, i.e. the data payloads of each block appended together
* ASCII file output: attempts to decode the file contents as a BBC Basic program.

### test data: low
* Cascade Cassette 50 for BBC Micro
* Elite (some unexpected behaviour, so not completely successful test. Need to investigate)
* 1200 and 300 baud Basic files generated from my BBC Micro

### reliability: experimental
* not enough test data to determine reliability
* however, Elite did not decode as I expected

### error recovery: medium
* attempts to recover partially complete files
* recovery files without a header block
* tolerates files with incorrect checksums

# reference sources
1. The BBC Micro Advanced Reference Guide, Bruce Smith, ISBN 0-00-383223-6
2. The New Advanced User Guide for BBC Master, Compact, B, B+ & Electron, Dickens & Holmes, ISBN 0-947929-05-3
3. The BBC Micro Compendium, Jeremy Ruston, ISBN 0-907563-333 (contains a ROM disassembly)

