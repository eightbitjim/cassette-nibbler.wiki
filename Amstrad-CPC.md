# description
The files saved by the Amstrad CPC-464, in 2400 baud (currently 1200 baud is not supported). Support for this format is still work in progress.

Initial version had various problems, including:

* Broken BASIC token table
* Included file section checksums as part of the data, corrupting BASIC decoding
* Inability to detect the end of a BASIC string literal
* Spurious colon before ELSE in BASIC listings

An improved version is currently in a branch for testing. BASIC decoding is still incomplete as some tokens are not yet supported. Therefore, this is still a work-in-progress.

# platform details
* `-platform=amstrad`

For example, to load Amstrad only basic files:

`java -jar PATHTOJAR -platform=amstrad inputfile.wav`

# maturity: experimental

### input coverage: medium
* ASCII files, including ASCII Basic
* tokenised ("encrypted") Basic program
* binary data
* doesn't support custom loaders

### output coverage: low
* converts tokenised basic to ASCII text
* binary files output unmodified
* ASCII files output unmodified (in the "bin" file output), or stripped of non-printable characters (in the "txt" file output)
* no emulator file format yet supported; emulator file is identical to binary file

### test data: experimental
* two commercial games cassettes loaded with some errors; not currently clear if it could have been expected to load this data

### reliability: low
* not yet enough test data to confirm reliability
* loads in some files from the two cassettes that I have, but there are errors present

### error recovery: low
* currently ignores checksums, so will tolerate (and not notice) invalid checksums
* if a header or data block is missing, it will attempt to fill in with dummy data and continue
* will output partially complete files if necessary
* will interpret an invalid (too long) pulse as two 1 bits
* with more test data may be able to increase maturity to medium

# reference sources
1. The Amstrad CPC-464 Advanced User Guide, by Mark Harrison
2. Amstrad CPCs Advanced Users Guide Book 1, by Daniel Martin
