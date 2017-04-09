If the input signal is noisy, you probably need to apply filters.

# High pass
A high pass filter only lets the high frequencies through. Use this if the signal isn't centred on the zero-line, or if it slowly meanders up and down. The filter value is given in Hz. Try 200 or 300.

`-highpass=200`

By default, most tape formats have a high pass filter of 200 Hz applied, unless you specify `-nofilters`.

# Low pass
A low pass filter only lets the low frequencies through. Use this if it is a particularly noisy signal. This is usually only really a problem if the noise on the signal crosses the zero-line. The filter value is given in Hz. The maximum frequency you want to let through will vary depending on the tape file format. Try 2400 or 4800, or even 9600.

`-lowpass=2400`

By default, most tape formats have a low pass filter of 2400 or 4800 Hz applied, unless you specify `-nofilters`.

# Band pass
A band pass filter is a combination of a high and low pass filter, so it only lets through frequencies between the two values. Specify a band pass filter by combining a high pass and low pass filter.

`-highpass=200 -lowpass=2400`

# Inversion
This may sound strange, but occasionally the signal is upside down. This makes a difference in tape formats that measure the time interval between high-to-low transitions or low-to-high transitions. I have at least one home-recorded ZX Spectrum cassette where the signal is upside down. I suspect that the lead was home-made.

Flip the signal the other way up using

`-invert`

# Differentiation
This filter takes the input signal and outputs a signal whose value is the difference between the last two samples. It's effectively differentiating the signal, causing a phase shift. Occasionally this makes a dodgy tape work properly, sometimes combined with `-invert`. Try:

`-differentiate`
 