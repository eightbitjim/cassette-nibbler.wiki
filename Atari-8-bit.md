# description
The files saved by the Atari 400 / 800 / 600XL / 800XL / 130XE. Support for this format is still experimental as I only have a small amount of test data, and I have seen some issues with that data.

# important note
The Atari could save an audio track alongside the data track using stereo cassette recorders. If you merge both of these tracks together (which cassette-nibber will do by default if you give it a stereo input file) then it will be unlikely to recover the file. 

I will add an option to cassette-nibbler to handle stereo data better in future. In the meantime, please make sure you have only the data track (if necessary, the file may need to be edited in a audio editor program). 

# platform details
* `-platform=atari`

For example, to load Atari only basic files:

`java -jar PATHTOJAR -platform=atari inputfile.wav`

# maturity: experimental

### input coverage: low
* tokenised Atari basic program
* some issues seen decoding files from the welcome cassette

### output coverage: medium
* converts tokenised Atari basic to ASCII text
* if binary files does not appear to be a Basic program, will output ASCII rendition of binary file contents
* binary file contents output as ".bin" file
* emulator file output as a ".BAS" file whether basic or not. Contents are identical to the binary file.

### test data: experimental
* two commercial cassettes tested, but some minor issues with each

### reliability: low
* not yet enough test data to confirm reliability

### error recovery: low
* calculates and will tolerate invalid checksums on blocks
* attempts to recover if errors detected part way through a basic program
