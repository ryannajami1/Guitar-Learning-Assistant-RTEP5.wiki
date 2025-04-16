To process the input signals received when a chord is played, The Chordinator uses Fast Fourier Transforms.
The device analyzes the audio input to identify frequencies so that chords can be matched to their respective value.

# **Overview**

The FFTW3 (Fastest Fourier Transform in the West) library is used to perform a frequency analysis on the input signal from the guitar. The FFTW3 library ensures the algorithm can correctly identify the frequencies used in the signal, so that they can be mapped to a specified chord.

FFT Processing Pipeline:

**1. Audio Capture and Initialization**
