> This feature is experimental. Results vary, and it's only really meant for advanced users.

# description
An attempt to decode files from 8-bit formats that are not currently supported.

# maturity
* Experimental

# platform details
Note that automatic file decoding is not enabled by default, as it is very slow. You need to explicitly enable it with:
* `-platform=automatic`

For example, attempt to load an unknown file format:
`java -jar PATHTOJAR -platform=automatic inputfile.wav`

# details
* **Tested with:** Commercial game cassettes for Amstrad CPC-464 (successful), Apple II (unsuccessful), MSX (unsuccessful), ZX Spectrum (successful), Commodore 64 ROM loader (successful), Commodore 64 turbo-loaders (some successful)
* **Error recovery:** Cannot detect errors as the structure of the file data is unknown. Outputs any bytes found.
* **Handles formats:** Attempts to decode anything, sometimes successfully
* **Emulator file output:** None. Binary file output only (`.bin`)
* **ASCII file output:** None.

# format notes
Automatic file decoding attempts to identify the encoding scheme for a given file, and use that to output the file's contents. It does this my making some assumptions about how the data is encoded on cassette.

Using this feature is currently a bit hit and miss. If you are going to try to use it, see the [[hints and tips|automatic-decoding-tips]].

# how it works

The basic approach is to make some assumptions about how the data is encoded on the cassette tape. These are:

1. Data is encoded as a series of pulses, each of which is a complete wave cycle
2. Up to 3 different wavelengths are used. These will be called short (s), medium (m) and optionally, long (l)
3. Each bit of data is encoded by one or more pulses in a simple 1-to-1 encoding scheme. So 0 and 1 bits are always encoded using the same pulse sequences.
4. Each byte is made up of 8 bits in a row.
5. Each byte might have a fixed number of "padding" pulses, which might mark the start and end of a frame, or contain parity information. This information isn't essential to decode the file, so will be ignored.

Each assumption leads to a number of variables whose values need to be determined. Some can be worked out by analysis, and others require more of a brute-force approach. 

Ultimately, the process will likely result in a number of attempts to decode the same file in different ways, and while the toolkit will discard obviously incorrect results, it will be up to a human being (you) to choose which was correct.

# decoding phases

Automatically decoding a file is done in 3 phases:

1. Identify pulse lengths
2. Try encoding schemes
3. Identify correct data

## Phase 1: Identify pulse lengths

The pulse lengths are identified by running the incoming sample stream through a frequency analysis object, which constructs a histogram of the wavelengths. Once it has a clear signal, it identifies up to 3 peaks in the histogram, and uses these as the pulse lengths.

After the frequency analysis object, the sample stream is run through a FIFO delay buffer before being passed on for phase 2. This allows enough time for frequency analysis to identify the pulse lengths before phase 2 attempts to use them to decode the file.

## Phase 2: Try encoding schemes

There are a number of variables that specify the encoding scheme:

1. **zero pulse encoding**: the sequence of pulses that represents a zero bit
2. **one pulse encoding**: the sequence of pulses that represents a one bit
3. **padding pulses**: the number of pulses padding between bytes, which should be ignored
4. **bit order**: whether the bits are received least significant first (a), or most significant first (b)
5. **short pulse length**: the length of a "short" (s) pulse
6. **medium pulse length**: the length of a "medium" (m) pulse
7. **long pulse length**: the length of a "long" (l) pulse

These are represented in the output filename as a string in the form:

`1-2-3-4-5-6-7`

where the numbers represent the list items above. An example encoding string would be:

`sm-ms-3-33-70-212`

The automatic decoding platform has identified what it thinks are the values for 5, 6 and 7 (the pulse lengths), but it doesn't know the other variables. Our solution is to use brute force and try all of them simultaneously, then rely on phase 3 to identify which was correct.

For each of the variables 1 to 4, the following values are tried:

1. Assume that only two pulse types will be used to encode bits. The third might have been used for a pilot tone or frame marker. So try every combination of 2 pulse lengths up to 4 pulses per bit. e.g. 'm', 's', 'ms', 'sm', 'ssm', etc
2. As for 1, but don't try an encoding scheme where variables 1 and 2 are the same
3. Try all values from 0 to 4
4. Try both least significant bit first (a) and most significant bit first (b)

If you specify the `-configuration=` parameter with an encoding string, then this and only this encoding scheme is used. For example:

`-platform=automatic -configuration=sm-ms-3-33-70-212`

## Phase 3: Identify correct data

Each of the encoding schemes in phase 2 outputs any files that it finds, whether the encoding scheme was valid or not. So most will output nonsense data. A library of data format recognisers it used to try to identify "good" data. Each assesses any files that are provided from phase 2, and gives the file a score based on how plausible the data appears. If the score is above a threshold, then the file is output as a candidate.

Currently the automatic format decoder only uses one identification library: ASCII text detection


