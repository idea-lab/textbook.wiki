**Understanding Digital Audio**
===============================
[You can find a video summarizing the following lesson here](https://www.youtube.com/watch?v=W2-FP7twy8s)
# How Audio is Stored
In real life, sound is a continuous wave. This wave cannot be perfectly stored in the form of a digital file, since computer store things in binary form (0s and 1s). In order to store a playable audio file on the computer, the sound wave is converted into a set of data points called samples.  
![Digital Wave](https://upload.wikimedia.org/wikipedia/commons/2/21/4-bit-linear-PCM.svg)
#Pulse-Code Modulation (PCM)
PCM is the most raw and uncompressed form a digital audio, and all audio files are converted into PCM when they are processed or played back.
## Sampling Rate
Sampling rate is the number of samples taken per second in a PCM track. This is measured in hertz (Hz). Theoretically, the higher the sampling rate, the more detail is stored. However, the difference between audio with an average sampling rate and audio with a very high sampling rate is negligible, as everyday audio files have a high enough sampling rate to accurately reproduce audio. Common sampling rates are 44,100 Hz, 48,000 Hz, and very rarely 96,00 Hz and 192,000 Hz.  
![Sampling Rate] (http://www.jazzpoparkisto.net/audio/webpictures/samplingrate.jpg)
## Bit Depth
Bit depth is the number of bits stored in each sample in a PCM track, which represents the state the the sound wave when the sample was taken. Because digital samples can only be represented in set values, a higher bit depth increases the resolution and dynamic range of an audio track. Common bit depths include 16 bit, 24 bit, and 32 bit.  
![Bit Depth](https://documentation.apple.com/en/finalcutpro/usermanual/Art/L01/L0108_BitGraph.png)
## Bit Rate
Bit rate is the average amount of data per second in a file. This can apply to any form file on a computer that streams a continuous amount of information, however this is very important to audio specifically. Because sampling rate and bit depth are both standard in audio files and change the overall quality of a sound file very little, bit rate is the measurement most commonly used to determine the quality of an audio file. Bit rate is usually represented in kilobits per second (kbps).
# Common Audio File Formats
PCM is raw, uncompressed audio. Because of this, audio is almost never stored in this format, but is instead encoded into other file types. These files types are decoded back into PCM during playback or processing. There a two types of encoded audio files: lossless and lossy.