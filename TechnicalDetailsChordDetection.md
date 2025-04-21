# Chord Detection
> For more detail, check out our medium article on chord detection [here](https://medium.com/@team29gangstas/chord-detection-methods-for-raspberry-pi-d51676151a0d)

Chord detection is not a new task and has been implemented in various ways. Most methods are broken down into two steps:
1. Determine the notes being played.
2. Figure out the chord based on the notes.

## Determining Notes
One common way notes have been detected for guitar chord detection is by observing the player's hand. A camera can be used to look at the player's hand on the guitar neck and then AI can analyse this footage in real time to determine the finger positions on the fretboard. Then, by knowing the frets being played along with the guitar's tuning, the played notes can be determined. This method while quite effective was deemed unsuitable for our purposes as it would require extra setup for the user, it was difficult to implement as AI can be complex to train and requires a lot of data, and finally image processing AI applications can be CPU intensive which could be a problem since the raspberry pi 3 is not very powerful. Another method seen implemented was training AI models to interpret the sound waves coming in from the guitar. Applying an FFT to the raw sound from the guitar would give a spectrum of the frequencies present in the sound. AI could be trained on these frequencies to understand which chords come from which frequency profiles. This method was not desireable again due to AI needing a lot of training data and being difficult to setup, but was held as a reserve in case an analytical approach couldn't be found.

To get an understanding of if an analytical approach could be used on the frequency spectrum of the electric guitar, the guitar was attached to an oscilloscope to take an FFT of its sound output. This is the FFT and sound wave produced from playing a G Chord

![image](https://github.com/user-attachments/assets/413e487d-6033-49c3-9bc7-6cbe2df2a795)

As can be seen, the FFT had very clean and distinct peaks at the frequencies of the notes in the chord played. From this point it was decided to determine the notes in the chord by running a peak detection algorithm on the FFT data as this would run much faster than an AI model.

### Peak Detection
The peak detection algorithm works by having a horizontal mask which gets pushed up and down as it moves along the signal. If it notices a part of the signal has poked out the bottom of the mask, it marks that as a trough and if it notices a part of the signal pokes out the top of the mask it marks that as a peak. The width of the mask allows adjusting for the algorithm's sensitivity, as a thinner mask will allow for smaller bumps to be detected. The threshold sets the overall limit for detecting peaks. If a peak has been detected but its magnitude is below the threshold, it is ignored.

_**Peak detection on a sine wave**_

![peakdetection1-ezgif com-optimize](https://github.com/user-attachments/assets/8c90908e-500c-4900-bcf9-810f980ac638)

**_Peak detection on FFT data_**

![peakdetection2-ezgif com-crop](https://github.com/user-attachments/assets/617e733c-1513-422f-946d-52de2fc78931)

The threshold was found through experimentation by first finding the average value of the FFT data, then adjusting it so that only the important frequencies in detecting the chord were included. The peak detection algorithm was first written in Python for its quicker development and easy visualisation packages and was later converted to C++ for the final version.

### Frequencies to Notes
To make the frequencies useable in chord detection, they had to be converted to a format that could represent musical notes. Notes are normally represented by a letter from A-G, an accident if needed (♯ or ♭) and an octave number. For example, 440Hz is generally considered the note A4. These strings while understandable by humans is not a very useful format for a chord lookup algorithm so a numerical system was used instead. A number was used to represent each note where the number was the number of half steps the note is from A4. For example, A♯4 would be 1 and A♭4 would be -1. This could be calculated using the following formula:

$$\text{Note Number} = \text{round}(\log_2(\frac{\text{frequency}}{440.0\text{Hz}}))$$

This is useful for two reasons:
1. Octave information can be stripped away by taking the modulus of the note number with respect to 12.
2. The interval between two notes could be found be finding the difference between them.

## Chord Lookup
Chord identification was split into two sections:
1. Chord type identification
2. Root note identification

They are split because they are concerned with two separate tasks - chord type detection cares about the distance between notes ie their relative pitch, while root note detection cares about the absolute pitch of the main frequency the chord is based around. Combining these two things gives the full chord name.

### Chord Type Identification
Now that the notes had been identified, the chords could be determined by getting the intervals between the notes and using a lookup table. Using the intervals between the notes let the chord type be identified ignoring the pitch of the chord. 

The following table gives an example of some of the chord types in the interval lookup table. Note the interval to the 8th (the root note an octave above) is also included.

|Chord Type|Intervals|Intervals (in half steps from each other)|
|-|-|-|
|Major|1st M3rd 5th|4,3,5|
|Minor|1st m3rd 5th|3,4,5|
|Major 7th|1st M3rd 5th M7th|4,3,4,1|
|Dominant 7th|1st M3rd 5th m7th|4,3,3,2|

This worked well for higher pitched chords however for lower pitched chords the harmonic frequencies (frequencies produced by the strings interferecing with each other) became more of a problem. However since these patterns of harmonics were very predictable and reproducable across different guitars, they could be added into the lookup table as edge cases. For example, the E Major chord was best detected when looking for the interval set (2,2,3,5) instead of (4,3,5) and the A Dominant 7th chord was best matched with (2,2,1,2,3,1,1) or (2,2,1,2,3,2) instead of (4,3,3,2). Because these harmonic patterns were very chord specific adding these extra entries to the lookup table did not create any false positives with other chords. Later the inversions were also added for Major and Minor chords as it was noticed as a lot of Major chords were picked up as inversions by accident due to harmonics which broke the lookup table.

### Root Note Identification
When playing a chord, the root note is normally the lowest note in the chord. This is the first thing the root detection algorithm tries. It chooses the root as the lowest note, then calculates the intervals accordingly and checks if there is a match. If there is no match, it assumed that the lowest note must of been a rouge lower harmonic so it removes that and chooses the second highest note as the root. If there is still no match, any notes that only appeared in one octave are removed before the final chord match attempt with the new lowest note being taken as the root. This final method came from noticing that the main frequencies of the chords tended to pop up multiple times in the FFT while the harmonics often only appeared once.