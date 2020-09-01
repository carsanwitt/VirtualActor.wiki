This project is based on SSML prosody which is explained in [[Text to Speech - SSML]].

# 1. Introduction

### 1.1. What is Text-to-Speech?

"Speech synthesis is the artificial production of human speech". I recommend starting with the [Wikipedia Article on TTS](http://en.wikipedia.org/wiki/Text-To-Speech).
Here's a nice simplified diagram of the TTS pipeline:

![TTS System](https://raw.githubusercontent.com/wiki/carsanwitt/VirtualActor/images/TTS%20System.svg)

### 1.2. TTS Approaches

There are multiple technical approaches to speech synthesis. [According to Wikipedia](http://en.wikipedia.org/wiki/Text-To-Speech#Synthesizer_technologies), "The two primary technologies for generating synthetic speech waveforms are concatenative synthesis and formant synthesis. Each technology has strengths and weaknesses, and the intended uses of a synthesis system will typically determine which approach is used." Here I'll quickly explain how a few of them work.

**Concatenative** synthesis consists of the concatenation of recorded segments. These are put together to form words and thus can have unnatural artifacts added during interpolation. Unit selection and diphone synthesis are the most widely used concatenative systems. Domain specific synthesis can be used when the vocabulary used is limited and known in advance (i.e., train stops announcements) and consists in full words being recorded rather than subword segments.

**Formant** synthesis doesn't use prerecorded sound, instead modeling voice as a mathematical sum of sine waves defined through acoustic models (used in speech recognition to infer text from speech). According to Wikipedia, "Many systems based on formant synthesis technology generate artificial, robotic-sounding speech that would never be mistaken for human speech," but they have "complete control of all aspects of the output speech, a wide variety of prosodies and intonations can be output, conveying not just questions and statements, but a variety of emotions and tones of voice."

There are also other less used approaches like Articulatory synthesis (based on modeling vocal and nasal articulations) and HMM-based synthesis (based on hidden Markov models.)

# 2. Standards for Emotive Speech Synthesis

### 2.1. Emotive TTS

As a starting point for this project, I found the presentation ["Emotional SpeechSynthesis, State of the art" by Felix Burkhardt](http://emosamples.syntheticspeech.de/EmotionalTTS.pdf), which summarizes the reasoning behind why we might need and an emotive TTS system and how it would work. It also illustrate the complexity behind speech synthesis. Further reading led me to a few interesting standards which follow.

### 2.2. EmotionML

The [EmotionML](http://www.w3.org/TR/emotionml) standard is defined as a markup language usable in many contexts to, for instance, generate "emotion-related system responses, which may involve [...] emotional prosody in synthetic speech". EmotionML required a voice engineered with emotional styles, it is thus not as flexible as one would expect.

### 2.3 SSML

[The Speech Synthesis Markup Language](http://www.w3.org/TR/speech-synthesis/) is used to decorate text with information on how best to render them in synthetic speech. Most notably, it allows full control of [prosody](http://en.wikipedia.org/wiki/Prosody_(linguistics)) (volume, rate of speech, pitch, pitch range and specific pitch variations) as further detailed in the [W3C website](http://www.w3.org/TR/speech-synthesis/#S3.2.4).

These two standards seem to complement each other, as suggested by an [interesting presentation by commercial TTS vendor Loquendo](http://www.w3.org/2010/10/emotionml/slides/w3c_emotionML_workshop_Loquendo.pdf) on how to implement an emotion-aware reactive agent using EmotionML. It mentions how EmotionML could be embedded within SSML before being interpreted by a TTS system.

For the purpose of this project, I decided to use SSML as prosody control as it seemed to fit the requirements of creating an emotive performance.

# 3. External Links

[Wikipedia Article on Text to Speech](http://en.wikipedia.org/wiki/Text-To-Speech).

["Emotional SpeechSynthesis, State of the art" by Felix Burkhardt](http://emosamples.syntheticspeech.de/EmotionalTTS.pdf) summarizes the reasoning behind why we need an emotive TTS system and how we can make it. It also illustrate the complexity behind speech synthesis.

[The segmental structure of speech](http://www.ims.uni-stuttgart.de/phonetik/EGG/page3.htm#setting) gives a starting explanation of how speech is split in smaller units.

[VocalTractLab](http://vocaltractlab.de) is an advanced software useful to understand the articulatory mechanics of speech and how that translates to speech synthesis.