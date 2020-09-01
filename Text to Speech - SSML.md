# SSML

[The Speech Synthesis Markup Language](http://www.w3.org/TR/speech-synthesis/) is used to decorate text with information on how best to render them in synthetic speech. Most notably, it allows full control of [prosody](http://en.wikipedia.org/wiki/Prosody_(linguistics)) (volume, rate of speech, pitch, pitch range and specific pitch variations) as further detailed in the [W3C website](http://www.w3.org/TR/speech-synthesis/#S3.2.4).

SSML is not aimed at expressing emotion per se, but through prosody control, it can effectively simulate it. 

## Emotions and Prosody tags

### SSML Prosody

![prosody 1](https://raw.githubusercontent.com/wiki/carsanwitt/VirtualActor/images/prosody_sketch)

SSML `prosody` elements are better described in the [W3C documentation](http://www.w3.org/TR/speech-synthesis/#edef_prosody). Here we'll focus on a few properties:

* `pitch`: the base pitch of speech.
* `rate`: the base rate of speech, the speed.
* `range`: the variability of pitch, i.e. the size of the dynamic range of pitch variation.
* `contour`: the explicit variation of pitch through a speech segment. This is most important to us as it's the key variation to obtain a more believable voice. The specifics are explained in the [W3C documentation](http://www.w3.org/TR/speech-synthesis/#pitch_contour), but essentially `contour` is a list of `(time,rate)` targets.

### Modeling Emotions

As described [here](http://www.ai.mit.edu/projects/sociable/expressive-speech.html) (and [here](http://www.acoustics.org/press/162nd/Patel_5aSCb.html)) and illustrated below, basic emotions can be mapped to certain prosody properties, like pitch, rate, and range. These three are explicitly supported by SSML `prosody` properties, meaning they could be easily mapped to default values for specific emotional states like joy, anger, or sadness.

![prosody 2](https://raw.githubusercontent.com/wiki/carsanwitt/VirtualActor/images/prosody_theory)

## Natural Speech

The difficulty of producing natural speech with TTS systems makes creating a virtual actor a very difficult task. But getting rid of the artificial sounds of such synthesized voices is not the only way to produce natural sounding speech. By using the `contour` property of `prosody` elements in SSML, one can add great variety to the synthesized speech, though only through pitch variation.

Full texts can be formatted explicitly to obtain a desired reading style, but also by defining a few default contour shapes one could automatically add variation into dynamically generated speech. Determining the right contour shape for each sentence is not a trivial problem though.

An example of an explicitly formatted text can be found in  [here](https://github.com/carsanwitt/VirtualActor/blob/master/xml-input/maryxml_donquixotewindmills.xml) and the audio output can be downloaded from [here](https://docs.google.com/file/d/0B6yjxGplNXSzY3phTXh3Z2s3ZHc/edit?usp=sharing).