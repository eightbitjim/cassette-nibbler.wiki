# description
The files saved by MSX compatible systems.

# platform details
* `-platform=msx1200` : MSX compatible computer files saved at 1200 baud (Slow mode currently untested)
* `-platform=msx2400` : MSX compatible computer files saved at 2400 baud (Fast mode, currently tested with only two games)

For example, load MSX fast-mode files, recovering from damaged files where possible:

`java -jar PATHTOJAR -platform=msx2400 inputfile.wav`

# maturity: experimental

### input coverage: low
* binary (machine code) and ASCII files
* 1200 and 2400 baud supported in theory, but so far only 2400 baud tested, hence Low maturity not High

### output coverage: experimental
* binary (machine code)
* ASCII files (not yet Basic programs saved as ASCII)
* currently, tokenised Basic files will be treated as binary and not decoded to ASCII
* no emulator file output yet

### test data: experimental
* Formula 1 simulator (2400 baud)
* Chiller (2400 baud)
* no test tiles at 1200 yet to try with so may not work, hence experimental

### reliability: experimental
* not enough data to determine reliability, but both tapes tested with so far work without problems
* the ZX Spectrum platform often incorrectly tries to decode MSX files and this results in a headless Spectrum file with nonsense data. This is a problem with the Spectrum decoder rather than the MSX decoder.

### error recovery: medium
* attempts to recover partially complete files
* can tolerate incorrect byte frames
* makes an attempt to recover files that are missing headers
* could be improved to recover from incorrect bytes by locking onto the next byte based on timing information
