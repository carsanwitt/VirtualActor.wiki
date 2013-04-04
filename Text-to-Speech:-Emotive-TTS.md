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

As described [here](http://www.ai.mit.edu/projects/sociable/expressive-speech.html) (and [here](http://www.acoustics.org/press/162nd/Patel_5aSCb.html)) and illustrated below, basic emotions can be mapped to certain prosody properties, like pitch, rate, and range. These three are explicitly supported by SSML `prosody` properties, meaning they could be easily mapped to default values for specific emotional states like joy, anger, or sadness.

![emotions](http://www.ai.mit.edu/projects/sociable/images/vocal-affect-table-web.gif)

## Natural Speech

The difficulty of producing natural speech with TTS systems makes creating a virtual actor a very difficult task. But getting rid of the artificial sounds of such synthesized voices is not the only way to produce natural sounding speech. By using the `contour` property of `prosody` elements in SSML, one can add great variety to the synthesized speech, though only through pitch variation.

Full texts can be formatted explicitly to obtain a desired reading style, but also by defining a few default contour shapes one could automatically add variation into dynamically generated speech. Determining the right contour shape for each sentence is not a trivial problem though.

An example of an explicitly formatted text can be found in  [here](https://github.com/sinlab-semester-2013/VirtualActor/blob/master/maryxml-input/donquixotewindmills1.xml) and the audio output can be downloaded from [here](https://docs.google.com/file/d/0B6yjxGplNXSzY3phTXh3Z2s3ZHc/edit?usp=sharing).