# The Basics

## How does this thing work?
PyAudioPlayer (PyAP) looks into 2 directories:
* _Userdir/Music_
* _Userdir/PyAP_

In the music library, you should keep the mp3 files you wanna play.
In the PyAP dir, you need to create a play.list file, in which you put your files' names in order you want to play them.
For example: If you have _Startupsound.mp3_ as a file, if you want to play it, you need to put _Startupsound_ (without the .mp3 extension) into the desired line.

The player plays the file one-by-one if it finds the file. You need to put each audio file in a separate line.