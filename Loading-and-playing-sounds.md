> OpenAL (Open Audio Library) is a cross-platform audio API, used by the Gameplay.js library for playing sounds. Although it's low level functionality can be accessed directly in Gameplay.js, there are higher level abstractions found in the Gameplay.js library that can be used more easily.

### Loading the sound

A `SoundBuffer` object needs to be created to load PCM audio data into memory. In the following example, we are generating an array of samples containing a sine wave of audio data.

```javascript
let seconds = 2
let freq = 440
let rate = 22050

let samples = []
for (let i = 0; i < seconds * rate; i++) {
  samples[i] = 32760 * Math.sin((2 * Math.PI * freq) / rate * i)
}
```

After the samples has been generated, we create our `SoundBuffer` object. Besides providing the actual audio data when creating a `SoundBuffer` object, we also need to give it the sample rate and the format of the audio data (Mono8, Mono16, Stereo8 or Stereo16).

```javascript
const $ = require("gameplay/lib")

let buffer = new $.SoundBuffer($.SoundFormat.Mono16, new Uint16Array(samples), rate)
```

Often, you will want to load the sound from a file rather then directly from memory. Vorbis is an audio compression format which can be loaded using `SoundBuffer.createFromVorbisFile`.

```javascript
let buffer = $.SoundBuffer.createFromVorbisFile("path/to/file.ogg")
```

If the sound file you want to load is not in the vorbis format, you can use the [FFmpeg](https://www.ffmpeg.org) tool to convert it. For example, use the following command to convert a wav file 'input.wav' to a ogg vorbis file 'output.ogg':

```
$ ffmpeg -i input.wav -acodec libvorbis output.ogg
```

### Playing the sound

To be able to actually play the `SoundBuffer`, you need to create a `SoundSource`. You can create many `SoundSource` objects which plays the same `SoundBuffer`.

```javascript
let source = new $.SoundSource(buffer)
```

Start playing with `source.play()`. To further control the audio you can use `stop()` and `pause()`.