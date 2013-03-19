## Which TTS system to use?

My first approach was to simply find a natural-enough sounding system from which to quickly retrieve an audio file/stream. Such systems exist in the likes of [AT&T Natural Voices](http://www2.research.att.com/~ttsweb/tts/demo.php) or [Google Translate's built in TTS system through simple HTTP requests](http://www.codeproject.com/Articles/69335/Fun-with-Google-Text-To-Speech-eBook-reader-using), but after discussion with Alex, it was the decided to focus on emotive TTS systems.

## Emotive TTS

[This presentation](http://emosamples.syntheticspeech.de/EmotionalTTS.pdf) summarizes the reasoning behind why we need and how we can make an emotive TTS system. It also illustrate the complexity behind speech synthesis.

### EmotionML

The [EmotionML](http://www.w3.org/TR/emotionml) standard is defined as a markup language usable in many contexts to, for instance, generate "emotion-related system responses, which may involve [...] emotional prosody in synthetic speech."

### SSML

[The Speech Synthesis Markup Language](http://www.w3.org/TR/speech-synthesis/) is used to decorate text with information on how best to render them in synthetic speech.