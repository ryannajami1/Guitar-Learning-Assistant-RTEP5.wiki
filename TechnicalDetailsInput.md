Real-time audio input is a common task for many applications, with many different factors to consider to balance the quality of the input stream against the real-time latency requirements for a given system. The design decisions made in the input code of the Raspberry Riff are tailored to the requirements of the application of real-time chord detection, ensuring that there is sufficient data recorded to enable all chords to be detected, while minimising noticable latency to the user.


> Also check out our [article on Medium](https://medium.com/@team29gangstas/real-time-audio-input-for-chord-detection-using-alsa-bb125bf71ebd) for more information about this topic! 


# Audio Input

Audio input is handled through the ALSA library. This is a software framework in the Linux kernel that provides a common API for all sound card devices. Audio data can therefore be streamed from any soundcard attached to a computer using the same code, however different sound cards may have different limits on parameters such as sampling rate and audio sample format. The soundcard used in the Raspberry Riff if the [Raspberry Pi Codec Zero](https://www.raspberrypi.com/products/codec-zero/).

The ALSA API allows for blocking IO operations, where the function call blocks until a full period of data has been received from the sound card, and then returns that data into a buffer. The number of sample frames per period is configurable in software, and is a trade-off between a larger CPU load needed to process smaller frames more often, and the longer latency associated with processing longer buffers less often.

In the Raspberry Riff code, the library is configured with a sample rate of 8 kHz and returns a mono stream of signed 16-bit integers to represent the audio amplitude values. The audio is read in periods, which each consist of 128 individual sample frames. 
The audio stream is read in an infinite blocking loop, where the `snd_pcm_readi` function blocks until a full buffer of frames is received from the codec. This infinite input loop function is run in its own thread to allow for constant blocking IO on the input side, while other tasks such as signal processing and websockets can run concurrently.

Each sample read in from the buffer is filtered and then compared with a threshold value. If all samples are below this threshold, then the buffer is considered to only contain noise with no signal and is discarded.
If samples are found to exceed the threshold value, then a recording is started, and the current input period is added to a sample buffer. The next 63 input periods are added to this sample buffer, giving a total recorded buffer of 4096 samples, with the buffer taking approximately 0.5 s to fill at the 8 kHz sample rate. The buffer is then passed to a callback function to perform the fft and other processing to determine the chord being played.

## Sampling Rate

Sampling at a rate of 8 kHz means that the maximum frequency that can be sampled is 4 kHz, according to the Nyquist sampling theorum. The maximum root frequency of notes on a guitar fretboard is around 1 kHz [1]. The guitar also produces harmonics above this frequency, but they are not required for identification of the notes in the chord being played. Therefore, a sampling rate of 8 kHz is a good tradeoff in that it allows for a large enough range of frequencies to identify all chords that a guitar can play, while minimising the amount of data that needs to be buffered compared to a CD quality 44.1 kHz sampling rate. Since the audio is not played back or recorded, there is no value in the additional frequency data that would provide.

Recording a buffer of 4096 samples gives a frequency resolution in the fft of around 2 Hz, according to the formula `df = fs / N`, where `fs` is the sampling frequency and `N` is the number of samples in the buffer. The smallest frequency step between adjacent notes on a guitar fretboard is around 5 Hz [1], so a resolution of 2 Hz is sufficient to differentiate between all notes and chords a guitar can play. Using a larger buffer would give better resolution, but this would take up extra memory and not add any value for chord detection. Additionally, the smaller the buffer used, the shorter the length of time it takes to fill the buffer with samples and perform the fft calculations. The 0.5 second buffer therefore gives a good tradeoff of a good enough resolution to identify all notes, but a short enough latency to feel very responsive to the user.

# Filtering

When the guitar is plugged into the codec with a long unshielded audio cable, a lot of 50 Hz mains interference is picked up. The amplitude of this can be larger than the amplitude of the guitar input signals, and makes amplitude thresholding to determine when a chord is being played much more difficult.
In order to eliminate the 50 Hz interference, a biquad notch filter is used to eliminate signals over a very small bandwidth around 50 Hz, suppressing the interference while allowing all other input signals needed by the chord detection algorithms to be passed.

The biquad filter is a second order Infinite Impulse Response (IIR) filter, which uses the previous two input and output values. The biquad filtering is implemented in code using the following difference equation where `y[n]` is the output and `x[n]` is the input.

```y[n] = (a0 * x[n]) + (a1 * x[n-1]) + (a2 * x[n-2]) - (b1 * y[n-1]) - (b2 * y[n-2])```

This is an efficient form of filter as it only needs a small number of previous values to be stored, which reduces memory use and also reduces processing time, making it ideal for real-time use. Additionally, it can be designed with a very sharp notch to remove the 50 Hz interference, but still pass other signals that are important in determining the chord being played.

The Q value of the filter determines the bandwidth of the filter. The required Q can be calculated using `Q = f0 / BW` where `f0` is the desired cutoff frequency and `BW` the desired filter bandwidth. The higher the Q value, the smaller the bandwidth, and vice versa. The bandwidth is defined as the frequency difference between the -3 dB points of the frequency response of the filter. The effect of different Q values is shown below, with the filter bandwidth illustrated.

<img src="https://github.com/user-attachments/assets/ab516faa-6295-4ee0-8e83-aadb102d16cd" width=500 height=350>
<img src="https://github.com/user-attachments/assets/02533eae-7650-4941-966a-0dad695f5271" width=500 height=350>

A Q factor of 50 was chosen in this case which gives a bandwidth of 1 Hz around the 50 Hz cutoff frequency.
The coefficients for the notch filter are calculated when the `AudioInput` class is initialised with the required cutoff frequency and Q value, meaning that the filter can be easily adapted to test different cutoff frequencies and bandwiths.

## Updating filter for international use

For use in countries with 60 Hz mains frequency, the `f_0` of the filter can be changed to 60 to reject frequencies at 60 Hz instead. Updating the Q value to 60 will maintain the 1 Hz bandwidth.

[1] https://www.researchgate.net/figure/Guitar-Fretboard-frequencies_tbl1_311707611