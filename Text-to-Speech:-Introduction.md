## What is Text-to-Speech?

"Speech synthesis is the artificial production of human speech". I recommend starting with the [Wikipedia Article on TTS](http://en.wikipedia.org/wiki/Text-To-Speech).
Here's a nice simplified diagram of the TTS pipeline:

![tts](http://upload.wikimedia.org/wikipedia/commons/b/b5/TTS_System.svg)

## TTS Approaches

There are multiple technical approaches to speech synthesis. [According to Wikipedia](http://en.wikipedia.org/wiki/Text-To-Speech#Synthesizer_technologies), "The two primary technologies for generating synthetic speech waveforms are concatenative synthesis and formant synthesis. Each technology has strengths and weaknesses, and the intended uses of a synthesis system will typically determine which approach is used." Here I'll quickly explain how a few of them work.

**Concatenative** synthesis consists of the concatenation of recorded segments. These are put together to form words and thus can have unnatural artifacts added during interpolation. Unit selection and diphone synthesis are the most widely used concatenative systems. Domain specific synthesis can be used when the vocabulary used is limited and known in advance (i.e., train stops announcements) and consists in full words being recorded rather than subword segments.

**Formant** synthesis doesn't use prerecorded sound, instead modeling voice as a mathematical sum of sine waves defined through acoustic models (used in speech recognition to infer text from speech). According to Wikipedia, "Many systems based on formant synthesis technology generate artificial, robotic-sounding speech that would never be mistaken for human speech," but they have "complete control of all aspects of the output speech, a wide variety of prosodies and intonations can be output, conveying not just questions and statements, but a variety of emotions and tones of voice."

There are also other less used approaches like Articulatory synthesis (based on modelling vocal and nasal articulations) and HMM-based synthesis (based on hidden Markov models.)

## Links

[Wikipedia Article on Text to Speech](http://en.wikipedia.org/wiki/Text-To-Speech).

[This presentation](http://emosamples.syntheticspeech.de/EmotionalTTS.pdf) summarizes the reasoning behind why we need and how we can make an emotive TTS system. It also illustrate the complexity behind speech synthesis.

[The segmental structure of speech](http://www.ims.uni-stuttgart.de/phonetik/EGG/page3.htm#setting) gives a starting explanation of how speech is split in smaller units.

[VocalTractLab](http://vocaltractlab.de) is an advanced software useful to understand the articulatory mechanics of speech and how that translates to speech synthesis.