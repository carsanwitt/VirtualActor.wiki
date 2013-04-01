## Which TTS system to use?

My first approach was to simply find a natural-enough sounding system from which to quickly retrieve an audio file/stream. Such systems exist in the likes of [AT&T Natural Voices](http://www2.research.att.com/~ttsweb/tts/demo.php) or [Google Translate's built in TTS system through simple HTTP requests](http://www.codeproject.com/Articles/69335/Fun-with-Google-Text-To-Speech-eBook-reader-using), but after discussion with Alex, it was the decided to focus on emotive TTS systems.

## Emotive TTS

I started looking for an existing TTS system that satisfies the needs of this project. As a starting point, I found [this presentation](http://emosamples.syntheticspeech.de/EmotionalTTS.pdf), which summarizes the reasoning behind why we might need and an emotive TTS system and how it would work. It also illustrate the complexity behind speech synthesis. Further reading led me to a few interesting standards which follow.

### EmotionML

The [EmotionML](http://www.w3.org/TR/emotionml) standard is defined as a markup language usable in many contexts to, for instance, generate "emotion-related system responses, which may involve [...] emotional prosody in synthetic speech".

### SSML

[The Speech Synthesis Markup Language](http://www.w3.org/TR/speech-synthesis/) is used to decorate text with information on how best to render them in synthetic speech.
SSML allows for [prosody](http://en.wikipedia.org/wiki/Prosody_(linguistics)) control (pitch, rate of speech, etc) as further detailed in the [W3C website](http://www.w3.org/TR/speech-synthesis/#S3.2.4).

What is the key difference between these two standards? I'm not quite sure, but they seem to complement each other, as suggested by an [interesting presentation by commercial TTS vendor Loquendo](http://www.w3.org/2010/10/emotionml/slides/w3c_emotionML_workshop_Loquendo.pdf) on how to implement an emtion-aware reactive agent using EmotionML. It mentions how EmotionML could be embedded within SSML before being interpreted by a TTS system.

SSML is not aimed at expressing emotion per se, but through prosody control, it can effectively simulate it. Thus the question of how to model emotions through simple prosody control arises.

## Emotions and Prosody tags

### SSML Prosody

SSML `prosody` elements are better described in the [W3C documentation](http://www.w3.org/TR/speech-synthesis/#edef_prosody). Here we'll focus on a few properties:

* `pitch`: the base pitch of speech.
* `rate`: the base rate of speech, the speed.
* `range`: the variability of pitch, i.e. the size of the dynamic range of pitch variation.
* `contour`: the explicit variation of pitch through a speech segment. This is most important to us as it's the key variation to obtain a more believable voice. The specifics are explained in the [W3C documentation](http://www.w3.org/TR/speech-synthesis/#pitch_contour), but essentially `contour` is a list of `(time,rate)` targets.

### Modeling Emotions

As described [here](http://www.ai.mit.edu/projects/sociable/expressive-speech.html) (and [here](http://www.acoustics.org/press/162nd/Patel_5aSCb.html)) and illustrated below, basic emotions can be mapped to certain prosody properties, like pitch, rate, and range.

![emotions](http://www.ai.mit.edu/projects/sociable/images/vocal-affect-table-web.gif)