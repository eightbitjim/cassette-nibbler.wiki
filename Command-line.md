# running
Run cassette-nibbler from the command line using Java:

`java -jar PATHTOJAR`, where `PATHTOJAR` is a relative path to the cassette-nibbler-x.x.jar

For example, having just built cassette-nibbler v1.0 using Maven, run it with no arguments to display the help text: `java -jar target/cassette-nibbler-0.1.jar`

# format
`java -jar PATHTOJAR [options] [input files]`

## input files
`[input files]` are audio input files. Each will be processed in turn. If your shell supports wildcards, then multiple files can be specified with a wildcard. e.g.

`java -jar PATHTOJAR fileone.wav` process one file

`java -jar PATHTOJAR fileone.wav filetwo.wav` process two files

`java -jar PATHTOJAR *.wav` process all wav files. Only works if the shell supports wildcards (i.e. Linux / Unix, not Windows)

Zero input files may be specified only if the `-stdin` option is specified.

## options
With no options specified, by default all file format decoders are enabled except for those specifically excluded (zx81, automatic, c64turboload). Error recovery is enabled.

`[options]` is zero or more of the following options.

`-help` displays the help text

`-stdin` use input from standard in instead of file input

`-nofilters` disable the default high and low pass filters for all platforms. Does not disable any filters that you choose to add.

`-destination=<type>` selects what to output. One of:

* `directory` output files to the current directory, or specify using -output-directory
* `listing` list filenames to standard out
* `stdout` output file contents to standard out

`-output=<type>` chooses format of output files. One of (defaults to all):

* `binary` binary file content
* `text` text, e.g. ASCII or Basic listing
* `emulator` file suitable to load into an emulator

`-output-directory=<dir>` if `-destination=directory`, this specifies the output directory

`-platform=<platform>` selects a platform. One of the following:

* `any` all the platforms listed below (default). Or,
* `commodore` Commodore 64, 128, VIC20, PET
* `commodore16+4` Commodore 16, Commodore +4
* `c64-turbotape` Commodore 64 Turbo Tape loader
* `acorn300` Acorn BBC Micro A, B and Master Series, Acorn Electron at 300 baud (slow)
* `acorn1200` Acorn BBC Micro A, B and Master Series, Acorn Electron at 1200 baud (fast)
* `zx81` (will not be included by '-platform=any') Sinclair ZX81, 1K and 16K
* `spectrum` Sinclair ZX Spectrum, all varieties
* `oric1` Tangerine Computer Systems Oric 1
* `oricatmos` Tangerine Computer Systems Oric Atmos
* `msx2400` MSX compatible computer 2400 baud
* `msx1200` MSX compatible computer 1200 baud
* `trs80` TRS-80 (experimental)
* `dragon32` Dragon 32 (experimental)
* `apple2` Apple II computer
* `amstrad` Amstrad CPC 464
* `automatic` (will not be included by '-platform=any') Analysis of pulses to automatically determine loading format
* `c64turboload` (will not be included by '-platform=any') Analysis of pulses to automatically determine loading format, based on the assumption that it is a C64 turbo loader

`-linein` (experimental) ignores any input files and instead takes continuous input from the default audio input device. This will continue until you interrupt it using Ctrl+C.

`-config=<settings>` provide optional configuration settings to the chosen platform

`-invert` invert the incoming waveform before processing

`-differentiate` differentiate the input signal before processing

`-lowpass=<freq>` pass signal through a low pass filter before processing, cutoff specified in hz

`-highass=<freq>` pass signal through a high pass filter before processing, cutoff specified in hz

`-volume=<1.0, etc>` amount to multiply incoming signal by

`-intact-files-only` only recover files that appear complete and with no errors

`-sound-output=<filename>` output sample data after filters to WAV audio file

`-input=pulses` read a pulse file as input rather than an audio file

`-scrape` any enabled platforms that support byte scraping will create an output file called `scape.platformname.bin` containing any bytes that they recover. This is unstructured data, and will likely has a lot of false positives... so it's best to just enable the platform you want to scrape. Currently the only platforms that support byte scraping are `commodore`, `acorn300` and `acorn1200`.

`-logging=<logging mode>`, the amount of logging to send to stderr. We recommend redirecting stderr to a file for verbose logging. One of:

* `none` no logging (default)
* `minimal` errors only and major pieces of information
* `verbose` lots of detail (very long)
* `parsing` probably the most useful option. Outputs a stream of pulses to standard error channel, which can be edited and then re-parsed using the -input=pulses option. Make sure you choose a single platform with `-platform=` otherwise multiple platforms will overlap their output making it unintelligible. Send the output to a file by redirecting standard error (on UNIX/Mac, use `2>filename`)

# examples
Replace `PATHTOJAR` with a path to the jar file that was built, e.g. `target/cassette-nibbler-1.2.jar`

Display command line arguments:
```
java -jar PATHTOJAR
```

Extract any files found in most [[supported formats]] from recording.wav. Output all files to current directory.
```
java -jar PATHTOJAR recording.wav
```

Extract any ZX spectrum files found in either recording1.wav and recording2.wav, and output to the "results" directory, which must already exist:
```
java -jar PATHTOJAR -output-directory=results -platform=spectrum recording1.wav recording2.wav
```

Extract any ZX81 files found in recording.wav. It tries lots of different volume settings (note: this takes a long time):
```
java -jar PATHTOJAR -platform=zx81 recording.wav
```

If you are able to run the tools but are not getting good results, see the [[advanced recovery|advanced recovery]] page.
