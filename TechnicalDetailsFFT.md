# Fast Fourier Transform (FFT) processing in The Chordinator - Real Time Guitar Learning Assistant

## Overview

To process the input signals received when a chord is played, The Chordinator uses Fast Fourier Transforms.
The device analyzes the audio input to identify frequencies so that chords can be matched to their respective value.

**Core Libraries**

The FFTW3 (Fastest Fourier Transform in the West) library is used to perform a frequency analysis on the input signal from the guitar. The FFTW3 library ensures the algorithm can correctly identify the frequencies used in the signal, so that they can be mapped to a specified chord.

Standard C++ libraries are used for vector operations and I/O.

## FFT Processing Pipeline:

**1. Audio capture using audio input module**

**2. Signal buffering and windowing**

**3. FFT computation**

**4. Frequency peak detection**

**5. Note recognition and chord detection**

**6. Real-time feedback via WebSocket**

## Class: GuitarFFTProcessor

_TEXT TO BE ADDED_

## Signal Processing

### Hann Window Application

_TEXT TO BE ADDED_

### Frame Processing

_TEXT TO BE ADDED_

## Peak Detection - Algorithm and Implementation

_TEXT TO BE ADDED_

## Conversion from Signal -> Musical Note

_TEXT TO BE ADDED_


