# Chord Detection
Chord detection is not a new task and has been implemented in various ways. Most methods are broken down into two steps:
1. Determine the notes being played.
2. Figure out the chord based on the notes.

## Determining Notes
One common way notes have been detected for guitar chord detection is by observing the player's hand. A camera can be used to look at the player's hand on the guitar neck and then AI can analyse this footage in real time to determine the finger positions on the fretboard. Then, by knowing the frets being played along with the guitar's tuning, the played notes can be determined. This method while quite effective was deemed unsuitable for our purposes as it would require extra setup for the user, it was difficult to implement as AI can be complex to train and requires a lot of data, and finally image processing AI applications can be CPU intensive which could be a problem since the raspberry pi 3 is not very powerful. Another method seen implemented was training AI models to interpret the sound waves coming in from the guitar. Applying an FFT to the raw sound from the guitar would give a spectrum of the frequencies present in the sound. AI could be trained on these frequencies to understand which chords come from which frequency profiles. This method was not desireable again due to AI needing a lot of training data and being difficult to setup, but was held as a reserve in case an analytical approach couldn't be found.

To get an understanding of if an analytical approach could be used on the frequency spectrum of the electric guitar, the guitar was attached to an oscilloscope to take an FFT of its sound output.
![image](https://github.com/user-attachments/assets/413e487d-6033-49c3-9bc7-6cbe2df2a795)
As can be seen, the FFT had very clean and distinct peaks at the frequencies of the notes in the chord played. From this point it was decided to determine the notes in the chord by running a peak detection algorithm on the FFT data as this would run much faster than an AI model.

### Peak Detection
![image](https://github.com/user-attachments/assets/740ace5d-1c4a-4352-994c-890c3993abdf)
