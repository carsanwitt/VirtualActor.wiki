The Director UI is the main application interface.

It can be accessed by launching the `VirtualDirector` class within the `directorui` package of the `VirtualActorJavaProject` project.

## Concept

![director ui sketch](http://uppix.net/MtBqFU.png)

## Appearance

![director ui screenshot](http://uppix.net/gHed40.jpg)

## Functionality

The current prosody element is editable through:
- a text field
- sliders for prosody properties
- the contour graph for editing the pitch contour

The working document can contain multiple prosody elements at a time, these can be removed, new can be added. Only the currently selected elements is editable.

The current element can be played as audio, as well as the entire document.

A document can be exported as an SSML formatted XML file, as well as an audio file in uncompressed WAV format.