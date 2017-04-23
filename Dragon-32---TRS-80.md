# description
The files saved by the Dragon 32 or TRS-80. Both are very similar, the main difference being the tokenisation of Basic programs. In order to support both Basic encoding schemes, two separate platforms are provided. This will lead to two copies of each file being made available if you enable all platforms: one for the Dragon 32 and one for the TRS-80.

# platform details
* `-platform=dragon32 -platform=trs-80`

For example, to load a Dragon 32 basic file:

`java -jar PATHTOJAR -platform=dragon32 inputfile.wav`

If you specify both platforms then you will receive two copies of each file, the only difference being the scheme used to convert Basic programs into text.

# maturity: experimental

### input coverage: low
* ASCII files, including ASCII-encoded Basic (not yet tested-- will increase maturity to "medium" once tested)
* tokenised ("encrypted") Basic program -- some issues currently with some of my test data where tokens in the file don't seem to match what I'm expecting
* binary data

### output coverage: low
* converts tokenised basic to ASCII text
* binary files output unmodified
* ASCII files output unmodified (in the "bin" file output), or stripped of non-printable characters (in the "txt" file output)
* emulator CAS file output, currently untested in an emulator

### test data: experimental
* only one commercial game (for the Dragon 32) currently successfully tested
* other commercial programs currently being tested, but running into problems decoding tokenised Basic programs. Under investigation.
* no TRS-80 test data yet

### reliability: low
* not yet enough test data to confirm reliability
* loads in the files from the Dragon 32 cassette that I have

### error recovery: low
* checks block checksums, with option to ignore
* if a header block is missing, it will attempt to fill in with dummy data and continue
* will output partially complete files if necessary
* with more test data may be able to increase maturity to medium

# reference sources
1. TRS-80 Service Manual
