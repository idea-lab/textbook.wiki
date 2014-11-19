Understanding the processing behind storing audio in a digital format is a crucial first step to becoming a digital musician or sound designer.  
[You can find a video summarizing majority of the following lesson here](https://www.youtube.com/watch?v=W2-FP7twy8s)

## How Audio is Stored
In real life, sound is a continuous wave. This wave cannot be perfectly stored in the form of a digital file because computers store information in binary form (0s and 1s). In order to store a playable audio file on the computer, the sound wave is converted into a set of data points called samples.  
![Digital Wave](https://upload.wikimedia.org/wikipedia/commons/2/21/4-bit-linear-PCM.svg)

## Pulse-Code Modulation (PCM)
PCM is the most raw and uncompressed form a digital audio, and all audio files are converted into PCM when they are processed or played back. PCM is measured in sampling rate, bit depth, and bit rate

### Sampling Rate
Sampling rate is the number of samples taken per second in a PCM track. This is measured in hertz (Hz), which stands for repetitions per second. Theoretically, a higher sampling rate allows for a greater amount of detail to be stored. However, the difference between audio with an average sampling rate and audio with a very high sampling rate is negligible, as everyday audio files have a high enough sampling rate to accurately reproduce audio on a practical level. Common sampling rates are 44,100 Hz, 48,000 Hz, and very rarely 96,000 Hz and 192,000 Hz.  
![Sampling Rate] (http://www.jazzpoparkisto.net/audio/webpictures/samplingrate.jpg)

### Bit Depth
Bit depth is the number of bits stored in each sample in a PCM track, which represents the state of the sound wave at the point where the sample was taken. Because digital samples can only be represented in set values, a higher bit depth increases the resolution and dynamic range of an audio track. Common bit depths include 16 bit, 24 bit, and 32 bit.  
![Bit Depth](https://documentation.apple.com/en/finalcutpro/usermanual/Art/L01/L0108_BitGraph.png)

### Bit Rate
Bit rate is the average amount of data per second in a file. This can apply to any file format that contains a continuous stream of information, however this is very important to audio specifically. Because sampling rate and bit depth are both standard in common audio files and change the overall quality of a sound file very little, bit rate is the measurement most commonly used to determine the quality of an audio file. Bit rate is usually represented in kilobits per second (kbps).

## Common Audio File Formats
PCM is raw, uncompressed audio. Because of this, audio is almost never stored in this format, but is instead encoded into other file types. These files types are decoded back into PCM during playback or processing. There a two types of encoded audio files: lossless and lossy.

### Lossless
Lossless audio files are files that encode audio in a way includes all of the data from the original source. With lossless audio, no data is lost. This means that lossless audio files are of higher quality, but are also much bigger. Lossless audio is also not as well supported as lossy, as most files are in a lossy format for practicality reasons. Depending on the level of compression, lossless files can range in bit rate from under 700 kbps to over 2,000 kbps (keep in mind these boundaries are for the most part extreme cases). Because of the nature of lossless audio, a higher bit rate does not mean higher quality audio.

#### Free Lossless Audio Codec (FLAC)
FlAC is a compressed, lossless audio format. This means that FLAC files are compressed in order to save space, but retain all of the information of the source. FLAC is the fastest and most widely used and supported lossless audio codec today, and tends to be smaller in size compared to other lossless formats.

#### Waveform Audio File Format (WAV)
WAV is a lossless audio most commonly used in Windows applications that store audio in a lossless format, especially basic recording software. WAV is often uncompressed, meaning it takes up a significantly larger amount of space than FLAC does.

### Lossy
Out of the two major types of audio formats, lossy is much more widely used and supported. Lossy audio formats are able to store audio in a much smaller amount of space than lossless formats, but sacrifice audio quality in order to do so. This is done by storing only part of the original data, and estimating the missing information during decoding. Lossy files are commonly found with bit rates of 128 kbps, 192 kbps, 256 kbps, and 320 kbps. Because lossy files only store a certain amount of information from the source, a higher bit rate usually means higher quality audio.

#### Mpeg-1 or Mpeg-2 Audio Layer 3 (MP3)
MP3 is currently the most widely used and supported digital audio format available. It is a standard lossy audio format which can have a bit rate of up to 320 kbps.

#### Advanced Audio Coding (AAC/M4a)
Commonly known M4a, AAC is more modern version of MP3, and is the standard file format used in iTunes. M4a can support a bit rate of up to 256 kbps, and usually sounds better than an MP3 file of the same bitrate. It is currently well supported, but not as well as MP3 is. The reason AAC files are usually labeled as m4a is because AAC is actually just the audio part of MP4, which normally supports video.

#### Ogg Vorbis
Ogg is a relatively new and obscure open source format. It supposed has a higher audio quality than both MP3 and M4a at the same bit rate, but it is not well known or supported.