# Audio Input
Audio input is handled through the ALSA library.
The library is configured with a sample rate of 8 kHz and returns a mono stream of signed 16-bit integers to represent the audio amplitude values.
The audio is read in periods, which are configured to consist of 128 individual samples.
The frames are read in an infinite blocking loop, where the `snd_pcm_readi` function blocks until a full buffer of frames is received from the codec.

Each sample from the buffer is filtered and then compared with a threshold value. If all samples are below this threshold, then the buffer is considered to only contain noie with no signal and is discarded.
If samples are found to exceed the threshold value, then a recording is started, and the input period is added to a sample buffer. The next 63 input periods are added to this sample buffer, giving a total recording of approximately 0.5 s in duration in the buffer.
The buffer is then passed to a callback function to perform the fft and other processing to determine the chord being played.

# Filtering
When the guitar is plugged into the codec with a long unshielded audio cable, a lot of 50 Hz mains interference is picked up. The amplitude of this can be larger than the amplitude of the guitar input signals, and makes thresholding to determine a chord being played much more difficult.
In order to eliminate the 50 Hz interference, a biquad notch filter is used to eliminate signals over a very small bandwidth around 50 Hz, suppressing the interference while allowing all other input signals needed by the chord detection algorithms to be passed.

The coefficients for the notch filter are calculated when the `AudioInput` class is initialised, meaning that the filter can be easily adapted to test different cutoff frequencies and bandwiths.

The Q value of the filter determines the bandwidth of the filter. The required Q can be calculated using `Q = f_0 / BW`. The higher the Q value, the smaller the bandwidth, and vice versa. The bandwidth is defined as the frequency difference between the -3 dB points of the frequency response of the filter. The effect of different Q values is shown below, with the filter bandwidth illustrated.

<img src="https://github.com/user-attachments/assets/ab516faa-6295-4ee0-8e83-aadb102d16cd" width=500 height=350>
<img src="https://github.com/user-attachments/assets/02533eae-7650-4941-966a-0dad695f5271" width=500 height=350>

A Q factor of 50 was chosen in this case which gives a bandwidth of 1 Hz around the 50 Hz cutoff frequency.

## Updating filter for international use
For use in countries with 60 Hz mains frequency, the `f_0` of the filter can be changed to 60 to reject frequencies at 60 Hz instead. Updating the Q value to 60 will maintain the 1 Hz bandwidth.