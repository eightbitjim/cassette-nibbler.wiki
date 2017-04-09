# introduction
One of the features that I find most useful about cassette-nibbler is the ability to output a partially-processed file and then edit it manually. With a bit of skill and guesswork you can fix minor errors, and then continue processing the file.

This feature isn't for beginners, so only proceed if you are really determined!

# when to use
If you are finding that crackles or pops in the original audio recording are causing data errors, but you think that the file is mostly intact, then it may be worth trying to manually fix it.

If the recording is generally poor quality or there are large missing sections, then this technique probably won't help you much.

# steps
Manually fixing a file involves three steps:

1. export pulses
2. edit pulses
3. re-load pulses

## export pulses
You have already tried to read the faulty audio file and encountered errors. Let's say for the sake of argument that you are working with a ZX Spectrum file called `myprog.wav`. Your command line would have looked something like this:

`java -jar target/cassette-nibbler-0.1.jar myprog.wav`

Before we go any further, you need to specify exactly one platform to work with. So, for a ZX Spectrum file in our example, check that you get the same result with:

`java -jar target/cassette-nibbler-0.1.jar myprog.wav -platform=spectrum`

Now, you can see how the file extraction class attempted to decode the file by specifying `-logging=parsing`. It's important to specify exactly one platform or otherwise you would end up with lots of overlapping data:

`java -jar target/cassette-nibbler-0.1.jar myprog.wav -platform=spectrum -logging=parsing`

Lots of data probably zoomed past very quickly. Redirect standard error to a file instead. For UNIX/Mac:

`java -jar target/cassette-nibbler-0.1.jar myprog.wav -platform=spectrum -logging=parsing 2>myprog.pulses`

You now have a long text file called `myprog.pulses`, which is what we are going to edit.

## edit pulses
Load `myprog.pulses` into a text editor. It will look quite messy, but there is a structure to it:

All log messages are in uppercase. These will be ignored when loading the pulse file back into cassette-nibbler, so you can put whatever you like in uppercase.

Pulses are in lowercase, and are generally as follows. The pulse lengths have a platform-specific meaning, as different platforms use pulses of different lengths and for different purposes.

* `s`: a short pulse
* `m`: a medium pulse
* `l`: a long pulse
* `*`: a pulse that was too long
* `'`: a pulse that was too short
* `?`: a period of silence

Each pulse that was received is listed in the file and annotated (in uppercase). Any characters that aren't pulses are ignored when reading the file back into cassette nibbler.

To find the problem and fix the file, scroll down past any initial noise at the start of the tape, and you should see the start of the file. Where cassette-nibbler notices errors it will annotate these.

You will need to understand something of the format of the cassette files that you are editing. But often you can correct errors by eye to make something good enough to load back in.

## re-load pulses
Having edited the pulse file, re-introduce it into cassette-nibbler and see if you have fixed the problem:

`java -jar target/cassette-nibbler-0.1.jar myprog.pulses -input=pulses -platform=spectrum`

If the problem still persists, then output another pulse file, and go back to step 2:

`java -jar target/cassette-nibbler-0.1.jar myprog.pulses -input=pulses -platform=spectrum -logging=parsing 2>myprog2.pulses`

