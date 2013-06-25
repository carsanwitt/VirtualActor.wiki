Week 1:
* Meeting with Alex, project discussion, initial project proposal.

Week 2:
* Fixed on project, initial discussion on how to proceed.
* assignment for this week: survey on existing TTS technologies.

Week 3:
* Presentation of some TTS options. Settled on the need for an emotive solution.
* Further investigation of MaryTTS needed.

Week 4:
* Research on MaryTTS, experiment with online demo.
* Results are inconclusive... don't fully understand how it works yet.

Week 5:
* Aggregate progress documentation and fill in wiki.
* Settled on using MaryTTS local server and Java.
* Continue research on SSML and EmotionML, but compatible with MaryTTS.

Week 6:
* Set up working Java environment with MaryTTS source projects and first VirtualActor project.
* Use default voice to read MaryXML formatted text (compatible with SSML prosody control tags.)

Easter Break:
* Created [MaryXML demo](https://github.com/sinlab-semester-2013/VirtualActor/blob/master/xml-input/maryxml_donquixotewindmills.xml) using SSML prosody formatting and default MaryTTS voice. [Audio here](https://docs.google.com/file/d/0B6yjxGplNXSzY3phTXh3Z2s3ZHc/edit?usp=sharing).
* Created simple tweet retrieving and read out loud functionality using the [Twitter4J](http://twitter4j.org/) Java library.

Week 7:
* Set new goals:
* 1. Design a "Director UI" for explicit prosody control
* 2. Design a dynamic mode that would take in any source and apply prosody to it.
* Decided to use Processing for the UI (and OSC for communicating with external projects.)

Week 8:
* Restructured application source code organisation.
* Added Processing support to project source code.
* First review with SINLAB/LDM.

Week 9:
* Initial Director UI development:
* Set up Processing component in Java Project (with some help from: [here](http://www.sebastianoliva.com/en/en/2010/05/using-a-processing-sketch-as-a-java-component/trackback/index.html))

Week 10:
* Created very rough UI using Processing library [controlP5](http://www.sojamo.de/libraries/controlP5/).
* Created rough object oriented representation of an SSML document.

Week 11:
* Finished Director UI development:
* Working prosody control for a single `prosody` element.
* Audio and formatted SSML output (through console).

Week 12:
* Second review with SINLAB/LDM.
* Decided on future of project: further develop the Director UI into a more functional tool and demonstrate its usage in a meaningful example (recreate a real actor's performance.)

Week 13 & 14:
* Sickness + end of semester = little progress

Week 15 (post end of semester):
* Added option to display a waveform graph from an audio stream (with modified code from [here](https://forum.processing.org/topic/how-to-generate-a-simple-waveform-of-an-entire-sound-file))
* Added the [minim library for Processiong](http://code.compartmental.net/tools/minim/) with a few modifications as it was require to render the waveform.

Week 16 & 17:
* Added file load/save, support for multiple prosody elements, finalized UI.
* Preparation of final video report.
* Added the final presentation [xml and audio files](https://github.com/sinlab-semester-2013/VirtualActor/tree/master/final-presentation-files) to repository.