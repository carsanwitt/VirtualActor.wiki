## DFKI Mary

[Mary](http://mary.dfki.de/) is a german-developped TTS system. "MARY TTS supports German, British and American English, Telugu, Turkish, Russian and Italian. MARY TTS comes with toolkits for quickly adding support for new languages and for building unit selection and HMM-based synthesis voices."

http://mary.dfki.de/

## Why Mary ?

Mary TTS seemed like a good starting point to implement emotive speech synthesis given its relative recency and the promises it makes through its brief description. Furthermore, it supports both SSML and EmotionML, two markup standards that seem to fit the purpose of this project. Being an open source project, I was able to download the Java source code to the entire project and decided to build my application using it.

## SSML, EmotionML, and MaryXML

Mary TTS can generate audio from both SSML and EmotionML. But EmotionML support is limited as [described in this email](http://www.dfki.de/pipermail/mary-users/2012-August/001235.html): unless the voice used has been built with style attribute, EmotionML information will simply be converted to prosody information that can be embedded with SSML <prosody> tags.

This raises the question: should I work simply with prosody and contours rather than trying to add an EmotionML layer on top of it?