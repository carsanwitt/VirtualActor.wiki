[Mary](http://mary.dfki.de/) is a German-developed TTS system. "MARY TTS supports German, British and American English, Telugu, Turkish, Russian and Italian. MARY TTS comes with toolkits for quickly adding support for new languages and for building unit selection and HMM-based synthesis voices."

http://mary.dfki.de/

## 1. Why Mary?

Mary TTS is a good starting point to implement emotive speech synthesis given its relative recency and the promises it makes through its brief description. Furthermore, it supports both SSML and EmotionML, two markup standards that fit the purpose of this project. Being an open source project, the Java source code is available, and has been included in the development environment of this project.

## 2. SSML, EmotionML, and MaryXML

Mary TTS can generate audio from both SSML and EmotionML. But EmotionML support is limited as [described in this email](http://www.dfki.de/pipermail/mary-users/2012-August/001235.html): unless the voice used has been built with style attribute, EmotionML information will simply be converted to prosody information that can be embedded with SSML <prosody> tags. Furthermore, MaryTTS uses its own markup language MaryXML which extends SSML.

This project uses SSML prosody only, which can be contained within SSML and MaryXML formatted documents.

## 3. Voices

Mary TTS has multiple voices support, but only one comes preloaded in the application (`voice-cmu-slt-hsmm`). This project uses the default voice, but modifying it to support other SSML compatible voices can be done in the future.