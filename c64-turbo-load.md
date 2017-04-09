# description
An attempt to decode files from Commodore 64 turbo loaders.

# maturity
* Experimental

# platform details
Note that automatic file decoding is not enabled by default, as it is very slow. You need to explicitly enable it with:
* `-platform=c64turboload`

For example, attempt to load an unknown file format:
`java -jar PATHTOJAR -platform=c64turboload inputfile.wav`

# details
* **Tested with:** Commercial Commodore 64 turbo-loaders (some successful, some not)
* **Error recovery:** Cannot detect errors as the structure of the file data is unknown. Outputs any bytes found.
* **Handles formats:** Attempts to decode anything, sometimes successfully
* **Emulator file output:** None. Binary file output only (`.bin`)
* **ASCII file output:** None.

# format notes

## what were turbo loaders?

The Commodore 64 made extensive use of custom "turbo loaders", which replaced the built in ROM-based loader system. These were faster mostly because they didn't include any redundancy in the file format. In particular, the following reasons made the ROM-based loader so slow:

* It encoded each bit using 2 pulses (2 complete waveforms). The turbo-loaders generally used only a single pulse (long or short for 0 or 1).
* It put each byte into a frame, with a start-of-frame marker and a parity check bit. This was good for error detection, but made the file longer.
* It repeated the whole file contents twice. When loading the file back in, if parity errors were detected during the first set of data, then it attempted to read read "good" copies of those same bytes using the second pass. However, only a small number of byte errors were tolerated.

Turbo loaders generally didn't bother with any of this, so were much faster at the expense of tolerance of errors.

However, there were lots of different kinds of turbo loader, and supporting all of them would be a massive task. If you have some data you want to recover from a turbo-loader file, there is a slightly round-about way to do it. This won't produce files ready for loading into an emulator, but with a bit of editing you may get your data back.

## level of support

**The support for turbo-loaders is currently experimental. Results will vary!**

I initially tried to decode a specific turbo-loader for some sample data I had. While this worked, it was very time consuming, and was only one format. So instead, I came up with this experimental feature.

If you specify the `c64turboload` platform, the toolkit will attempt to identify the encoding scheme for the turbo-loader and output one or more files. It will probably output several files, only one or two of which are what you are looking for. So be prepared to choose which is the correct file.

Also, the toolkit can't tell the difference between actual useful file data (e.g. your program) and metadata (e.g. filename, flags, etc). Often turbo-loaders didn't have any metadata, but sometimes they do. So you might have to manually edit the file afterwards to cut out the additional data.

## How to use

Specify the turbo-load platform using the `-platform=c64turboload` parameter. For example:

`java -jar target/cassette-nibbler-0.1.jar -platform=c64turboload intputfile.wav`

The toolkit will output snippets of data from files that it extracts, hopefully letting you judge which are correct. For example:

`(1) unnamed.2052915500.s-m-0-a-27-40-52.score5904.automatic: 19559 bytes`
`derfG press any key to continue 43k5jdds!!3 kr 3`

`(2) unnamed.1068934215.m-s-0-a-27-40-52.score144.automatic: 19559 bytes`
`43we e erg ergerwglkghmwrtlkhm`

You can see that file number 1 is probably the correct one. The filename is as follows:

`(<number>) unnamed.<hash>.<encoding-scheme>.<score>.automatic`

where:

* **number**: the file number of the extracted file. Increments from 1
* **unnamed**: all files are unnamed, as the turbo loader doesn't know how to extract a filename
* **hash**: a hash of the file contents
* **encoding-scheme**: a short description of the encoding scheme used to extract the file. See later. This can use used as a parameter to the turbo-loader platform
* **score**: a confidence level that this is the correct data. A higher score indicates more confidence
* **automatic**: indicates that this is a file extracted using the automatic encoding scheme platform

If you already know the encoding scheme that is used (perhaps from a previous run of the tool), you can specify it as a configuration parameter. For example, to use one of the encoding schemes identified above:

`java -jar target/cassette-nibbler-0.1.jar -platform=c64turboload -config=s-m-0-a-27-40-52 intputfile.wav`

## how it works
The Commodore 64 turbo-loader platform is a restricted version of the [[automatic decoder|automatic-decoding]] platform, which is limited to single pulse lengths to encode bits, and no padding between bytes. See the [[automatic decoder|automatic-decoding]] for more details.
