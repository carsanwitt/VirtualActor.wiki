This project is based on SSML prosody which is explained below.

# Motivation

My first approach was to simply find a natural-enough sounding system from which to quickly retrieve an audio file/stream. Such systems exist in the likes of [AT&T Natural Voices](http://www2.research.att.com/~ttsweb/tts/demo.php) or [Google Translate's built in TTS system through simple HTTP requests](http://www.codeproject.com/Articles/69335/Fun-with-Google-Text-To-Speech-eBook-reader-using), but after discussion with Alex, it was the decided to focus on emotive TTS systems.

### Emotive TTS

I started looking for an existing TTS system that satisfies the needs of this project. As a starting point, I found [this presentation](http://emosamples.syntheticspeech.de/EmotionalTTS.pdf), which summarizes the reasoning behind why we might need and an emotive TTS system and how it would work. It also illustrate the complexity behind speech synthesis. Further reading led me to a few interesting standards which follow.

### EmotionML

The [EmotionML](http://www.w3.org/TR/emotionml) standard is defined as a markup language usable in many contexts to, for instance, generate "emotion-related system responses, which may involve [...] emotional prosody in synthetic speech". EmotionML required a voice engineered with emotional styles, it is thus not as flexible as one would expect.

### SSML

[The Speech Synthesis Markup Language](http://www.w3.org/TR/speech-synthesis/) is used to decorate text with information on how best to render them in synthetic speech. Most notably, it allows full control of [prosody](http://en.wikipedia.org/wiki/Prosody_(linguistics)) (volume, rate of speech, pitch, pitch range and specific pitch variations) as further detailed in the [W3C website](http://www.w3.org/TR/speech-synthesis/#S3.2.4).

These two standards seem to complement each other, as suggested by an [interesting presentation by commercial TTS vendor Loquendo](http://www.w3.org/2010/10/emotionml/slides/w3c_emotionML_workshop_Loquendo.pdf) on how to implement an emtion-aware reactive agent using EmotionML. It mentions how EmotionML could be embedded within SSML before being interpreted by a TTS system.

For the purpose of this project, I decided to use SSML prosody control only as it seemed to fit the requirements of creating an emotive performance.