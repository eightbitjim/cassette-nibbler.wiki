The support that cassette-nibbler provides for different platforms varies in maturity by platform. Here is how we are defining maturity in this context:

# levels
The overall maturity of the platform and the various different parameters that we take into consideration are graded with the following levels of maturity:

1. High
2. Medium
3. Low
4. Experimental

The overall maturity of the platform is equal to the *lowest level of maturity* of any of its parameters.

# parameters
The following aspects of platform support (which we are calling parameters here) are each given a level of maturity, explained below. It's not hugely scientific, but it gives some basic criteria to compare the different platforms.

## input coverage
*Input coverage* is the proportion of different file formats and variations that are supported, compared to what the platform can produce. A format is *supported* if it has successfully decoded at least one file of this format.

> For example, the Commodore 64 ROM-based loading system can handle relocatable (Basic programs), non-relocatable (machine code) programs and sequential (ASCII) files. cassette-nibber has the ability to deal with all of these types, so would have *high* maturity input coverage*.

Maturity levels as follows:
1. **High:** all possible formats supported
2. **Medium:** more than one possible format supported
3. **Low:** only one possible format supported
4. **Experimental:** no formats supported yet

## output coverage
*Output coverage* is the range of data conversions that could reasonably be expected to make the recovered data useful. Includes converting Basic programs to ASCII, and emulator file output.
1. **High:** emulator file output covers all input file formats. Any standard built-in programming language (e.g. Basic) is converted to ASCII. Damaged but recovered files are converted into formats that can load into emulators.
2. **Medium:** emulator file output covers the most common input formats (e.g. Basic and machine code programs). Any standard built-in programming language (e.g. Basic) is converted to ASCII. Damaged but recovered files may not be loaded into emulators, and may need manual editing to make them useful. 
3. **Low:** emulator file output and/or programming language conversion to ASCII not yet implemented but possible. Basic complete binary file output for all supported input types, and may require manual editing to make it useful.
4. **Experimental:** very basic binary file output, incomplete or only correctly handles some input formats. File output will always need manual editing to make it useful or readable.

## test data
*Test data* is the amount and variety of real test data that the platform has been tested against. While a platform may count a file format as *supported* if it has only decoded one test file, *test data* measures how much test data the platform has seen overall.

1. **High:** at least 10 different cassettes tested, covering all supported file formats
2. **Medium:** at least 5 different cassettes tested, covering all supported file formats
3. **Low:** more than one cassette tested successfully, but may not cover all supported file formats
4. **Experimental:** only one commercial cassette (e.g. a game) tested with

## reliability
*Reliability* is how well data from a range of different tapes is automatically supported, without needing manual intervention, e.g. extra filters. This is difficult to measure as it depends on a lot of factors, so the following fairly subjective system will be used:

1. **High:** it can be expected to work in all situations when it could reasonably be expected to recover some data.
2. **Medium:** it usually works, but occasionally a file will present it with problems and it will need manual intervention. This is usual though.
3. **Low:** it often works, but frequently needs manual intervention even when it might reasonably be expected to have worked.
4. **Experimental:** it works sometimes, but just as often as not it doesn't work. It's difficult to predict when it will work and when it wont.

## error recovery
*Error recovery* is the ability to deal will different kinds of data errors and recover useful data. Aside from *testing* and *reliability*, this measures what explicit support has been coded into the platform to deal will different data error conditions:

1. **High:** reliable error detection, and can almost always recover useful data where it is possible to do so. Uses multiple strategies to code with errors and maximises amount of data recovered.
2. **Medium:** reliable error detection, and is often able to recover some useful data. Can recover from the error and decode subsequent correct files, but cannot always recover part-way through the file.
3. **Low:** some basic error detection, but not always reliable. Gives up or loses ability to decode the data quickly if erroneous data is encountered. May have difficulty recovering.
4. **Experimental:** no specific error detection or recovery. No indication of whether data was correctly received or not.
