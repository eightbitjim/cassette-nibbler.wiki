If you just want to get started and recover some data, here's how...

# system requirements
cassette-nibber is a Java program, so you need to have a recent version of Java installed, at least Java 1.8. You may already have it installed. Check by typing:

`java -version`

and see what version of the Java runtime environment you have installed.

To build cassette-nibbler you need to have Maven installed. If you don't know how to do this, see [[https://maven.apache.org/index.html]].

# download and build
Clone the cassette-nibbler repository, and navigate to the top level directory with `pom.xml` in it. Build the tool with:

`mvn package`

After a while, it should complete and have put a file in the `target` subdirectory called `cassette-nibber-xxx.jar`, where `xxx` is the version number.

# run
Run cassette-nibber by executing the jar file using java (in this example, the version number is 0.5):

`java -jar target/cassette-nibbler-0.5.jar`

If all went well, it should give you a long list of command line options.

# what cassette-nibbler does
cassette-nibbler takes one or more audio WAV files as input, and outputs any 8-bit computer files that it finds. By default, it output files to the current directory. You can specify a different output directory with the command line argument `-output-directory=`, although the directory must already exist.

By default, cassette-nibbler will try to extract most of the supported 8-bit computer files. Some file formats take longer to extract, so you need to specify them explicitly using the `-platform=` argument. You can see which file formats are included by default by running cassette-nibbler without any command line arguments.

If there are errors in the 8-bit computer file (e.g. invalid checksums or incomplete files), by default cassette-nibbler will try to recover the files. This may lead to numerous copies of some files with slightly varying data.

For each file that it extracts, several files are output. For example, for a Commodore 64 Basic program file called "helloworld", it will output the following:

1. helloworld.prg.718.ROMloader.324345.commodore.PRG
2. helloworld.prg.718.ROMloader.324345.commodore.bin
3. helloworld.prg.718.ROMloader.324345.commodore.txt

For a detailed breakdown of the filename for each supported format, see that format's wiki page. 

* File 1 is a file that is compatible with an emulator (in this case, a PRG file for a Commodore 64 emulator). It may or may not load depending on whether there were any errors in the file.
* File 2 contains the raw binary data from the file. It won't contain any header information or other metadata from the file... just the main content.
* File 3 is an attempt at rendering the file contents as text. If a Basic program was detected, then this will be a Basic program listing. Otherwise, it might be an approximate ASCII rendering of the file contents. See the format-specific wiki pages for more details.

# important note on filters
By default, cassette-nibbler will apply a default high and low pass filter to the audio signal. I found that this helped with poor quality cassettes. However, for good quality recordings played back on a decent tape deck, I recommend you use the `-nofilters` option as this seems to work much better if you have decent quality audio.

# some examples
Display command line arguments:

`java -jar cassette-nibbler-0.1.jar`

Extract any files found in any computer format (except excluded platforms, e.g. ZX81) from recording.wav. Output all files to current directory.

`java -jar cassette-nibbler-0.1.jar recording.wav`

Extract any ZX81 files found in either recording1.wav and recording2.wav (with no digital filters applied), and output to the "results" directory, which must already exist:

`java -jar cassette-nibbler-0.1.jar -output-directory=results -platform=zx81 -nofilters recording1.wav recording2.wav`

Extract any ZX81 files found in recording.wav. It tries lots of different volume settings (note: this takes a long time):

`java -jar cassette-nibbler-0.1.jar -platform=zx81 recording.wav`

Other useful options if you are having trouble getting any data out:

`-invert` : inverts the input signal before processing. Sometimes this helps.

`-differentiate` : processes the input signal to represent the difference between two adjacent samples. Sometimes this helps, particularly with the Oric for some reason

# more advanced data recovery
There are options to do some more advanced things, like apply filters and attempt to automatically recover data from formats that the toolkit doesn't directly support. See the [[advanced data recovery|advanced-recovery]] page.