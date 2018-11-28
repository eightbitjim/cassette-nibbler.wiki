# description
The files saved by the Micro professor MPF-I computer. Support for this format is still work in progress, as it does not output emulator files, and I only have been able to test it on two files that were kindly supplied by one of cassette-nibbler's users.

# platform details
* `-platform=mpfi`

For example:

`java -jar PATHTOJAR -platform=mpfi inputfile.wav`

# maturity: experimental

### input coverage: medium
* single MPF-I machine code files
* I am not aware of any other formats supported by the MPF-I at the moment

### output coverage: medium
* binary content of the header, followed by the binary content of the file itself
* binary content of the file, without the content of the header

### test data: experimental
* only two example files tested

### reliability: low
* not yet enough test data to confirm reliability

### error recovery: low
* ignores checksum in the header
* checks the start and stop bit for each byte frame
* if the wrong number of pulses are received for either a 0 or a 1, will assume that it was a 0 and continues. This may lead to misaligned bytes, indicated by mismatched start and stop bits. Use `-logging=parsing' to inspect the problem and correct.