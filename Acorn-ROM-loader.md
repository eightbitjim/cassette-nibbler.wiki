# description
The files saved by the BBC Micro and Acorn Electron

# platform details
* `-platform=acorn1200` : BBC Micro and Acorn Electron normal speed (1200 baud) -- most files are saved in this format
* `-platform=acorn300` : BBC Micro and Acorn Electron slow speed (300 baud)

For example, load BBC basic files, recovering from damaged files where possible:

`java -jar PATHTOJAR -platform=acorn1200 inputfile.wav`

# maturity: experimental

### input coverage: low
* multi block files containing either Basic programs or machine code programs
* will increase maturity once I learn whether there were other file formats (e.g. sequential files)

### output coverage: experimental
* no emulator output at present. Emulator file is just the same as the binary file
* binary file output: complete contents of file minus all headers, i.e. the data payloads of each block appended together
* ASCII file output: attempts to decode the file contents as a BBC Basic program. Some formatting issues still.

### test data: experimental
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
