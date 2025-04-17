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

## Class GuitarFFTProcessor

A class for audio analysis (GuitarFFTProcessor) is used. The class features key parameters relating to the size of the FFT, audio sampling rate, and the number of audio frames to be collected from the input signal before processing occurs.
The FFT process is prepared using an initialization protocol that first allocates memory for input and output data. Input data is real and output data is complex. Before signal processing occurs, the protocol prepares a frame buffer.

## Signal Processing

A Fast Fourier Transform (FFT) is an implementation of signal processing that converts signals from the time-domain to the frequency domain (s -> Hz). For our real-time guitar learning assistant, The Chordinator, the FFT allows our product to obtain the specific frequencies of the guitar chord played by the user.

![1728036298773](https://github.com/user-attachments/assets/588be7c5-e032-47c2-8ea9-e8a0adab8442)


As mentioned previously, the input audio signal from the guitar comes in the form of real data, however FFT processing essentially works with complex data. 

The resolution of the frequency analysis is determined by the following formula:

$$\text{Resolution (Hz)} = \frac{\text{Sample Rate}}{FFT size}$$

Using the Nyquist Sampling Theorem, we are able to detect frequencies at up to half the sample rate.

### Hann Window Application

A common issue with FFT's is spectral leakage. This is the occurrence of unintentional frequency spreading to other areas of the spectrum. To minimize this spectral leakage, we implemented a Hann Window into our algorithm, and applied it to the input signal. The Hann Window essentially focuses the signal to reduce the instances of inconsistent frequency values that can occur at the boundaries of each frame passed. For signal analysis, especially for guitars, a Hann Window is beneficial as it can attenuate unnecessary signals present at the edge of each frame, which is most likely a common occurrence when playing multiple strings.

![Window_function_and_its_Fourier_transform_–_Hann_(n_=_0 N) svg](https://github.com/user-attachments/assets/f6fb95a2-dcd9-4e6e-92a4-7e4c1cfa9c83)

### Frame Processing

In the frame processing stage, audio data is converted from raw samples to frequency data. Raw audio samples are collected as frames from the input, and are then collected in a circular buffer until there is enough data to perform the FFT. A circular buffer ensures processing can commence continuously without stopping, which is an essential feature for the operation of the final Chordinator product. The audio samples are normalized to ensure consistent audio levels are being met without compromising the quality of the audio.

After applying the Hann Window, the FFT is performed on the windowed data using the FFTW3 library. For each frequency bin, the magnitude from the complex output is calculated by taking the absolute value of both the real and imaginary components:

$$\text{Magnitude} = \text{sqrt}(\text{Real}\^2 + \text{Imaginary}\^2)$$

This represents the amplitude at each frequency.

Each frequency bin is mapped to an actual frequency in Hz, of which the resolution depends on the sample rate and size of the FFT as explained previously. After this complete process, the full frequency range of the guitar chord played can be broken down into each strings frequency component. This spectrum then feeds into the chord detection algorithm to map the frequencies obtained into their respective chords, so that the final product will be able to recognize which chords have been played depending on the frequencies received.

For example, an open E chord played in standard tuning has these six frequency components (one for each string):

1. E string: 82.41Hz
2. A string: 110 Hz
3. D string: 146.83 Hz
4. G string: 196 Hz
5. B string: 246.94 Hz
6. e string: 329.63 Hz

When a user plays this chord, The Chordinator implements the FFT process outlined above after receiving the input signal, so that the audio signal can be broken down and the frequency value for each string can be obtained. This process ensures that the final product can correctly identify the frequency components of any chord, regardless of shape or tuning.
 


