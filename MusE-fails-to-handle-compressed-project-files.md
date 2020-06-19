Scenario:
* create new project with one MIDI track and one part, draw some notes
* save as "gzip compressed med Files (*.med.gz)", provide a song info
* close file
* open the compressed file again

The song info appears, but the MIDI track is missing in the arranger.

The same scenario works of course if "Uncompressed med Files (*.med)" is selected when saving the project.

The .med.gz project file can be opened again if it is uncompressed with "gunzip" to .med, so the content of the compresses project file seems to be OK.

Version: MusE 3.1master, (git: master - c3712157 - 2020-06-18 15:07:56 -0400)

_I hope it is OK to report this kind of minor bugs here; I'm a MusE tester now and this is OK for me. SW bug reporting and bug tracking is a part of my professional job too (nomen est omen in respect to my user name)._
