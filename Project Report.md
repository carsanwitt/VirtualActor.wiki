# Video report

[Video report available on YouTube](https://youtu.be/sKbcPvpnP6I)

# Project outcome

![conclusion](https://raw.githubusercontent.com/wiki/carsanwitt/VirtualActor/images/outcome.png)

## Technical details:

* User interface: Java + Processing
* Prosody representation: SSML
* Prosody properties: volume, rate, pitch, pitch range and pitch contour.
* Text-to-speech engine: MaryTTS
* Voice: cmu-slt-hsmm (female, US English)

## Remarks

Many very important characteristics of speech are not reproducible with this limited representation. Prosody is much more complex than this simple model:

Volume and rate can vary within a sentence, and breaks and emphasis can be placed at different, unexpected positions. Breathing can affect the sound of a voice, and whispering is done without vibrating the vocal chords. Nervousness can be perceived through a trembling voice and hesitations.

Some of this, like breaks and emphasis, can be represented through SSML, but the interpretation of such will be ultimately decided by the TTS engine.
In this case, MaryTTS, with the given voice, not only ignores the volume and pitch range properties of a prosody element, it also does not change the audio output given the existence of emphasis and/or break elements within a prosody element.

Ultimately, the voice itself, though more believable, remains clearly synthetic to the human ear. The obtained results shows that TTS technologies do not offer a very practical solution unless the desired effect is that of a robotic, unnatural voice.

Voice morphing technologies and the use of real actors remains thus a more flexible and reliable approach.