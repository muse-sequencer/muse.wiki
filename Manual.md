<div data-align="CENTER">

<span id="fig:MusE"></span>

<div data-align="CENTER">

</div>

![Image muse2](./muse2.png)

</div>

  

## <span id="SECTION00100000000000000000">Contents</span>

  - [What is this?](documentation.md#SECTION00200000000000000000)
  - [User's manual](documentation.md#SECTION00300000000000000000)
      - [Introduction](documentation.md#SECTION00310000000000000000)
          - [A brief history of computer audio and
            MusE](documentation.md#SECTION00311000000000000000)
          - [Definitions](documentation.md#SECTION00312000000000000000)
          - [Getting up and running for impatient
            people](documentation.md#SECTION00313000000000000000)
          - [Getting up and
            running](documentation.md#SECTION00314000000000000000)
          - [Beginners
            tutorial](documentation.md#SECTION00315000000000000000)
      - [Basic overview](documentation.md#SECTION00320000000000000000)
          - [Main/Arranger](documentation.md#SECTION00321000000000000000)
          - [Mixer](documentation.md#SECTION00322000000000000000)
      - [Tracks and
        parts](documentation.md#SECTION00330000000000000000)
          - [Tracks](documentation.md#SECTION00331000000000000000)
          - [Parts](documentation.md#SECTION00332000000000000000)
      - [Routes](documentation.md#SECTION00340000000000000000)
          - [Anti circular
            routing](documentation.md#SECTION00341000000000000000)
          - [Soloing chain
            routes](documentation.md#SECTION00342000000000000000)
      - [Track soloing](documentation.md#SECTION00350000000000000000)
          - [Phantom
            soloing](documentation.md#SECTION00351000000000000000)
          - [Soloing
            chains](documentation.md#SECTION00352000000000000000)
      - [Plugins](documentation.md#SECTION00360000000000000000)
          - [The audio effects
            rack](documentation.md#SECTION00361000000000000000)
      - [Automation](documentation.md#SECTION00370000000000000000)
          - [Audio
            automation](documentation.md#SECTION00371000000000000000)
          - [Midi
            automation](documentation.md#SECTION00372000000000000000)
      - [Configuration](documentation.md#SECTION00380000000000000000)
          - [MIDI ports](documentation.md#SECTION00381000000000000000)
          - [Global
            settings](documentation.md#SECTION00382000000000000000)
      
  - [Appendix](documentation.md#SECTION00400000000000000000)
      - [Understanding the effects
        rack](documentation.md#SECTION00410000000000000000)

# <span id="SECTION00200000000000000000">What is this?</span>

You are, if you have printed this document, holding in your hand the
written documentation for the audio and midi sequencer MusE version 2.  
`http://www.muse-sequencer.org` is MusE's home on the internet where
everything MusE related should be possible to find, software, this
documentation, forums, mailing lists, bug reporting, FAQs. If you have
this document but not the software head on over there to find what it's
all about.

# <span id="SECTION00300000000000000000">User's manual</span>

# <span id="SECTION00310000000000000000">Introduction</span>

## <span id="SECTION00311000000000000000">A brief history of computer audio and MusE</span>

To quickly summarize over a decades open source development: in 1999
Werner Schweer released the first version of MusE, muse-0.0.1.tar.gz, in
it's first few releases (actually not few, Werner relentlessly churned
out new releases) MusE was only a midi sequencer. The target was to
create a fully fledged midi sequencer for the Linux operating system.
Over the years audio was added among with other things implemented and
sometimes abandoned. Today MusE is a stable and feature rich music
creation environment which strives to encompass most of the music
recording process, creation, editing, mastering.

## <span id="SECTION00312000000000000000">Definitions</span>

<span class="textbf">CTRL</span> refers to the control key on the
keyboard, e.g. <span class="textbf">CTRL+C</span> means to press and
hold the control key while pressing the c key. Make sure you know where
you have it so you won't accidentally lose control (bad jokes are the
best jokes, so say we all\!).  
<span class="textbf">SHIFT</span> refers to the shift key on the
keyboard, see above for usage  
<span class="textbf">ALT</span> refers to the alt key on the keyboard,
see above for usage  
`$>` is used as a generic definition for a terminal prompt. When the
manual lists a command that shall be typed, the prompt is not part of
the command.  
Keys are always referred to in bold uppercase, e.g.
<span class="textbf">A</span>. For instance
<span class="textbf">SHIFT+A</span> for the key a pressed together with
the shift key.  
Sometimes terminal examples are written tabbed in with a fixed font to
visualize more closely what something looks like on the screen. E.g.  
`$> muse2`  

## <span id="SECTION00313000000000000000">Getting up and running for impatient people</span>

Install MusE from the repository of your chosen distribution. To get
decent performance start http://jackaudio.org/Jack with the following
command in a terminal:  
`$> jackd -d alsa -d hw:0 -p 256`  
Or, if you prefer, use the launcher utility
http://qjackctl.sourceforge.net/QJackCtl to get some help starting Jack.
After this, start MusE from the menu or fire up another terminal and
type

`muse2`.  
If this didn't work out read on for the slightly more complete route for
getting things started.

## <span id="SECTION00314000000000000000">Getting up and running</span>

### <span id="SECTION00314100000000000000">Installation from binaries</span>

There are several ways to install MusE depending on your situation. The
most convenient way is to install a prepackaged version from your chosen
distribution. The drawback of this is that it may not be the most recent
version, though often there is a more recent package from a private
packager.

### <span id="SECTION00314200000000000000">Installation from source</span>

Building MusE from source is not hard, there are a number of
prerequistes that must be met but the actual building should be painless
(ha, famous last words).  
Please follow the README in the source package and/or read the
instructions on the homepage:
`http://muse-sequencer.org/index.php/Installation`

### <span id="SECTION00314300000000000000">Hardware</span>

MusE on the Linux platform supports midi through ALSA and Jack-midi and
audio through Jack. For information on what hardware is supported there
are some convenient places to check:

  - Alsa soundcard matrix at
    `http://www.alsa-project.org/main/index.php/Matrix:Main`
  - `http://FFADO.org` for firewire devices.

Also, as is often a very good approach for Linux and open source, the
various forums available on the internet often contain good information.
Chances are someone has already tried your configuration and/or had your
specific problem and the solution is already written down.

### <span id="SECTION00314400000000000000">Launching</span>

After installation the binary muse2 is installed on the computer. If
MusE was installed from a distribution repository the binary may have a
different name depending on the distribution policies. Most
distributions do however install a menu entry so MusE should be
conveniently available from there.

### <span id="SECTION00314500000000000000">Audio preconditions</span>

In the standard case MusE expects to find and connect to the Jack audio
server `http://jackaudio.org`. Make sure jack is installed (if MusE was
installed with a distribution-package Jack will very likely already be
installed) For Jack to run with best performance your system should be
sufficiently tuned to allow it to run with realtime capabilities. The
realtime configuration is configuration of the operating system and
roughly consists of two parts.

1.  By default on most distros only the superuser lets applications
    setup realtime capabilities. Please see the APPENDIX for setting up
    realtime
2.  Maximizing performance. A standard linux installation may not able
    to reach the performance required by a power user. This requires
    exchanging the linux kernel for a so called lowlatency kernel, this
    is also covered by the realtime APPENDIX.

### <span id="SECTION00314600000000000000">Running MusE</span>

Find MusE in the menu or open a terminal and enter muse2.

`$> muse2`  
A splash screen should pop up followed by the main application window
and you are off\!  
If an error like the screenshot below pops up the Jack audio server is
either not running or started as a different user than what you are
trying to start MusE as.

<div data-align="CENTER">

<span id="fig:no_audio"></span><span id="101"></span>

<table>
<caption><strong>Figure 2.1:</strong> Jack server missing</caption>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div data-align="CENTER">

</div>
<img src="./no_audio.png" width="506" height="178" alt="Image no_audio" /></td>
</tr>
</tbody>
</table>

</div>

### <span id="SECTION00314700000000000000">Midi only</span>

MusE can be started in Midi-only mode where MusE does not have any
external dependencies apart from ALSA midi. In this case start MusE from
a terminal: `$> muse2 -a`

### <span id="SECTION00314800000000000000">ALSA midi with Jack</span>

If Jack is running, by default MusE will not use ALSA devices,
preferring Jack midi instead. To force ALSA devices to be used as well
as Jack midi, start MusE with the -A option: `$> muse2 -A`

## <span id="SECTION00315000000000000000">Beginners tutorial</span>

To get a quick grip of what MusE can achieve please follow this
beginners tutorial.

### <span id="SECTION00315100000000000000">Midi Setup</span>

First off, fire up MusE as was described in the previous chapter, making
sure that the jack audio server is started with sufficient configuration
to allow for audio output without breakup. Also make sure your system
can make sound.

### <span id="SECTION00315200000000000000">Soft synth test</span>

With MusE up and running right click in the Track-pane (see Fig.
[2.8](#fig:Main_Window)) and select <span class="textbf">Add Synth \>
MESS \> vam soft synth</span>. A Soft Synth track called vam-0 should
appear as well as a separate GUI for the synthesizer.

Now right click once more in the Track-pane and select
<span class="textbf">Add Midi Track</span>. Another track appears called
Track 1, and its track list Port column should show it is bound to the
synth that was just created vam-0. If it is not, click on the Track 1
Port column to open a drop-down list of available devices and choose
vam-0.

<div data-align="CENTER">

r0.05 ![Image arrow\_tool](./arrow_tool.png)

</div>

Now select the drawing tool icon from the toolbar, alternatively press
the shortcut key <span class="textbf">D</span>. Move the mouse over to
the arranger canvas as referenced in Fig. [2.8](#fig:Main_Window) and
point at the midi track, the mouse should have changed to a small
pencil. Draw a Part along the midi track using the mouse. For this
exercise it is not important where or how large the drawn Part is. When
you are done double click on the drawn part. This will open up the Piano
Roll editor. To the left of the Piano Roll there are piano keys in a
vertical line, try clicking on the keys in this virtual keyboard each
click should be rewarded with a synth sound (maybe of questionable
quality, a sound nevertheless)

<div data-align="CENTER">

<span id="fig:vam_synth"></span><span id="123"></span>

<table>
<caption><strong>Figure 2.2:</strong> vam synthesizer</caption>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div data-align="CENTER">

</div>
<img src="./vam_synth.png" width="750" height="560" alt="Image vam_synth" /></td>
</tr>
</tbody>
</table>

</div>

### <span id="SECTION00315300000000000000">Missing sound</span>

If you got sound from the previous exercise you can carry on to the
next, or keep reading for further enlightenment in case you come upon
trouble later on. If there is no sound we need to do some fault hunting.
First off, click on Arranger window once more and select the vam-0 track
in the track-pane.

<div data-align="CENTER">

<span id="fig:Midi_editor"></span><span id="129"></span>

<table>
<caption><strong>Figure 2.3:</strong> Midi editor view</caption>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div data-align="CENTER">

</div>
<img src="./main_window_with_midi_editor_vam.png" width="914" height="679" alt="Image main_window_with_midi_editor_vam" /></td>
</tr>
</tbody>
</table>

</div>

Now bring back Piano Roll window and align the windows so you can see
the piano keys as well as the Meter on the Mixer Strip (see the 5
Function by function chapter for more information on these windows). The
result should be something like the following:

When pressing one of the keys on virtual Keyboard the Meter on the Mixer
Strip should light up in green to visualize that the Synth is making
sound, if it is not try to trace back your steps and and see if you did
anything differently than described. Now, if the Meter lights up but
there is still no sound we need to check the routing between the tracks.
Click on the Arranger window again and select the Out 1 track, this is
the predefined output which MusE by default loads at startup, at the
bottom of Mixer Strip there are two buttons looking like tele- jacks,
these bring up the inputs and outputs of the track, click on the right
one, the output and make sure that it is connected to some valid outputs
on your system.

<div data-align="CENTER">

r0.25 ![Image output\_routing](./output_routing.png)

</div>

Click on the outputs to select them, if you did changes here go back and
try clicking on the Piano Roll keyboard again, hopefully it helped. If
there still are problems make sure your system actually can make sound
through Jack, this is however getting outside the scope of this
manual.  
  
<span class="textit">This might be the time to bring up the concept of
community support. Open source software could never be what it is
without the support given by individuals on forums and mailinglists, if
the information given in this document is not enough, try googling your
problem and/or get in touch with one of the online forums for MusE or
Linux audio in general. See some pointers in the Support chapter.</span>

### <span id="SECTION00315400000000000000">Recording Midi</span>

TBD

### <span id="SECTION00315500000000000000">Recording Audio</span>

At this point we'll make a slight detour into full on audio recording.
Getting audio out of MusE has already been covered in the previous
chapters so we will concentrate on the additional steps needed to record
onto an audio track.  
  
When MusE is first fired up, the output track has already been created
(more about this in the chapter about templates), to proceed with audio
recording we need to add two additional tracks, a wave track and an
input track.  
When MusE is first started right click in an empty space on the track
view

<div data-align="CENTER">

<span id="fig:Add_track"></span><span id="142"></span>

<table>
<caption><strong>Figure 2.4:</strong> Add track</caption>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div data-align="CENTER">

</div>
<img src="./main_window_add_track.png" width="782" height="498" alt="Image main_window_add_track" /></td>
</tr>
</tbody>
</table>

</div>

and select <span class="textbf">Add Audio Input</span>. Right click
again and also select <span class="textbf">Add Wave Track</span>. Two
additional tracks are now visible in the Arranger, "Input 1" and "Track
1", bring up the mixer with <span class="textbf">F10</span> and you
should see the following configuration.

<div data-align="CENTER">

<span id="fig:Mixer_with_one_input"></span><span id="150"></span>

<table>
<caption><strong>Figure 2.5:</strong> Mixer with one input</caption>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div data-align="CENTER">

</div>
<img src="./mixer_with_one_input.png" width="216" height="418" alt="Image mixer_with_one_input" /></td>
</tr>
</tbody>
</table>

</div>

  
Note the buttons on each mixer strip. hover over them to see their
functionality. For more information on all the buttons see coming
chapters about the mixer. For now lets just do what we must.  
1\. click on the stereo symbol over the slider to change the input to a
mono track.  
2\. do the same for the wave track (optional)  
3\. click on the Mute (gray speaker) icon on the input track to unmute
it.  
4\. click on the input routing button (see the tooltip, it looks like a
tele plug) on the input track and select an appropriate connection from
your system.  
5\. click on the output routing button on the input track and select
<span class="textbf">Track 1</span>  
  
Already after the meter on the input track should be able to display
that there is incoming sound from your sound source. If there actually
is sound coming from your sound source, that is.  
We are now nearly ready to start recording. First we need to select a
location to store the files. MusE does not use a centralized storage of
soundfiles but uses the path of the song-file (extension .med) as
guidance as to where the audio files should be placed. Now as it happens
MusE will prohibit us from starting a recording until the songfile has
been stored. So lets take advantage of this behaviour and just go ahead
and try to record. Let's get started.  
In the mixer click on the red <span class="textbf">record</span> dot on
the Audio Track to arm it for recording (or enable if you will). Now
when there is audio coming into the input it will also show up on the
Audio Track. Also note that all the input and output routing buttons on
the tracks now have the same gray color, this means that all of the
tracks have a proper connection.

<div data-align="CENTER">

<span id="fig:Mixer_buttons"></span><span id="157"></span>

<table>
<caption><strong>Figure 2.6:</strong> Mixer buttons</caption>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div data-align="CENTER">

</div>
<img src="./mixer_with_one_input_buttons.png" width="217" height="166" alt="Image mixer_with_one_input_buttons" /></td>
</tr>
</tbody>
</table>

</div>

  
All fine and dandy. Now bring up the arranger window and find the round,
red on white <span class="textbf">record</span> button and click on it.
This is your queue to MusE to prepare for recording. However since we
have not saved our song we are presented with a dialog to do just
that.  

<div data-align="CENTER">

<span id="fig:Save_song"></span><span id="163"></span>

<table>
<caption><strong>Figure 2.7:</strong> Save song</caption>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div data-align="CENTER">

</div>
<img src="./project_my_first_song.png" width="575" height="405" alt="Image project_my_first_song" /></td>
</tr>
</tbody>
</table>

</div>

Note the check box for creating a project folder, when working with
audio this is very much recommended or you may soon loose track of what
audio files belong to which song.  
Finally we are ready to start recording\! The process is completed by
clicking on the <span class="textbf">Play</span> button in the Arranger.
If all went well MusE then starts to record a wave file from the Input
Track placed in your song directory.  
When you wish to stop recording press <span class="textbf">Stop</span>
in the Arranger, now the resulting waveform should be visible in the
Arranger. After rewinding the Play position and pressing
<span class="textbf">Play</span> again the resulting sound should be
audible through the connected output.

# <span id="SECTION00320000000000000000">Basic overview</span>

In this section we will make a step by step walk-through of all the
different editors, their purpose and what functions they support.

## <span id="SECTION00321000000000000000">Main/Arranger</span>

<span id="Main_Arranger"></span>

<div data-align="CENTER">

<span id="fig:Main_Window"></span><span id="174"></span>

<table>
<caption><strong>Figure 2.8:</strong> MusE main window</caption>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div data-align="CENTER">

</div>
<img src="./main_window_annotated.png" width="846" height="571" alt="Image main_window_annotated" /></td>
</tr>
</tbody>
</table>

</div>

Above is the main window of MusE, the Arranger, this is what greets you
when launching MusE. The Arranger consists of two main parts, the
Track-pane and the Arranger canvas. The Track-pane lists all currently
visible tracks and the Arranger canvas contains all Parts of the
composition. The screenshot above shows an empty project. Below is MusE
with a song in progress, turns out it wasn't a very good song, but for
our purposes it is fine. In the below screenshot there are a lot of
tracks visible in the Track-pane, each have an icon which indicate it's
type, wave-track, input, output etcetera, more about that later. In the
Arranger canvas a number of parts are visible, the ones in yellow are in
this composition wave files, the multicolored line are different Parts
of a drum track.

<div data-align="CENTER">

<span id="fig:Main_Window_with_arrangement"></span><span id="179"></span>

<table>
<caption><strong>Figure 2.9:</strong> MusE main window with arrangement</caption>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div data-align="CENTER">

</div>
<img src="./main_window_with_arrangement.png" width="1051" height="635" alt="Image main_window_with_arrangement" /></td>
</tr>
</tbody>
</table>

</div>

## <span id="SECTION00322000000000000000"></span> <span id="mixer"></span>  
Mixer

Choosing <span class="textbf">View \> Mixer A</span> or
<span class="textbf">B</span> from the menu in the main window will
bring up the mixer as viewed below. The mixer will open with all options
enabled, showing channel strips for all tracks in the current setup,
depending on how far you have gotten this view may become very large, at
which point it may be a good idea to limit what is viewed in the Mixer.
From the view menu all the different kinds of tracks can be toggled
on/off from the mixer. Some may find it a good idea to use the two
mixers A and B setup with different setup and store this in your song
template(s), more about this in the Song Template section. It can be
argued that everything in MusE is a track analogous to the Unix idiom
that everything is a file. The types of tracks visible in the mixer (and
track-pane) are:

<div data-align="CENTER">

r0.5 ![Image mixer](./mixer.png)

</div>

  - Audio output
  - Audio input
  - Group track
  - Aux track
  - Wave track
  - Synth track
  - Midi track

There is also a Midi Track variation called Drum Track, they are however
not distinguishable from Midi Tracks in the Mixer. Also the strips for
midi tracks are different in the Mixer than in the Track-pane view.

# <span id="SECTION00330000000000000000">Tracks and parts</span>

MusE arranges your music in <span class="textit">tracks</span> and
<span class="textit">parts</span>. The following section shall provide
you an overview of how things are done with MusE. If you are or were a
Cubase or Cakewalk user, you will feel familiar with this.

## <span id="SECTION00331000000000000000">Tracks</span>

There are two general classes of tracks: MIDI tracks and audio tracks.
MIDI tracks (and drum tracks which are internally MIDI tracks) can hold
note data. The Wave track is a type of audio track which holds wave
data. There are also several other kinds of audio tracks.

#### <span id="SECTION00331010000000000000">MIDI tracks</span>

MIDI and drum tracks hold MIDI event data. They don't differ much,
except that drum tracks offer a special editor which is more suitable
for drum editing.

#### <span id="SECTION00331020000000000000">Wave tracks</span>

They hold audio data which can be just played back or be piped through
effect plugin chains. They offer automation for these plugins.

#### <span id="SECTION00331030000000000000">Audio input tracks</span>

These provide the path for your audio data from outside into your
project. Set up the physical audio inputs you want to connect your audio
input track with, and then route the input tracks to various other
tracks such as wave tracks.

#### <span id="SECTION00331040000000000000">Audio output tracks</span>

These provide the path for your project's audio data to outside. Set up
the physical audio outputs you want to connect your audio out track
with, and then route various other tracks, such as wave tracks, to the
output tracks.

#### <span id="SECTION00331050000000000000">Audio group tracks</span>

Group tracks are like busses, where you can route other tracks to them,
then route the groups to other tracks. Since group tracks have all the
features of other audio tracks, like volume and pan, they provide a
convenient common routing point where you have control of the sound
before it is passed to other tracks.

#### <span id="SECTION00331060000000000000"></span> <span id="aux_tracks"></span>  
Audio aux tracks

These provide a more convenient way to mix several audio tracks
together. With each audio aux track added, other audio tracks will gain
a common send knob for adjusting the level sent to the aux track. This
can be more convenient than using several group tracks.

#### <span id="SECTION00331070000000000000">Synthesizer tracks</span>

This type of track is a software synthesizer which MIDI and drum tracks
can be assigned to.

#### <span id="SECTION00331080000000000000">Creation</span>

You can create a track by either right-clicking in the arranger's track
list and then adding the desired track, or via the edit menu.

#### <span id="SECTION00331090000000000000">Attributes</span>

Tracks have several attributes:

  - **Mute:**  
    If you click on the <span class="textit">Mute</span> field (denoted
    with a "M" column header), the track gets muted and stops producing
    sound.
  - **Solo:**  
    <span id="track_attr_solo"></span> The solo button ("S" column
    header) singles out a track for listening. It mutes some other
    tracks but may phantom solo others. For more info see the section on
    soloing: [2.5](#track_soloing) and phantom soloing:
    [2.5.1](#phantom_soloing)
  - **Record:**  
    The R column "arms" your track for recording. When you rec-arm your
    song and have no tracks rec-armed, you won't be able to record
    anything. See also the config option "move rec-arm with selection".
  - **Track name:**  
    Double-click to edit the track name.
  - **Port:**  
    For MIDI tracks, this lets you select the MIDI port to which the
    events should be routed. This can be your physical synthesizer or a
    software synthesizer. For soft synths, this is the port the synth is
    associated to. For other track types, this is disabled.
  - **Channel:**  
    For MIDI tracks, this is the MIDI channel the output is sent to. For
    any kind of audio tracks, this is the number of channels (mono,
    stereo).
  - **Automation:**  
    <span id="track_attr_automation"></span> For audio tracks, this lets
    you set up the automation display in the arranger. (See automation
    [2.7.1](#audio_automation)). Clicking this will provide you with a
    popup menu with lots of submenus. Clicking on a submenu will select
    or unselect it showing or hiding the automation parameter as a graph
    overlaid on top of the track.  
    The submenus let you select the color you want to associate with the
    automation parameter. There you can also assign midi controllers to
    the parameters, a dialog is shown where you can manually choose the
    midi controller, with a <span class="textit">learn</span> button to
    'listen for' and automatically recognize any midi controller
    operated by you.
  - **Clef:**  
    For MIDI tracks, you can specify a clef here. This only affects the
    score editor.

### <span id="SECTION00331100000000000000">The trackinfo side bar</span>

In the arranger and the part editors, you'll have a trackinfo sidebar on
the left side. You can set up track-type specific things there.

#### <span id="SECTION00331110000000000000"></span> <span id="midi_trackinfo_sidebar"></span>  
MIDI trackinfo sidebar

The MIDI trackinfo sidebar lets you change program, volume, pan and
more. This sidebar can also be viewed at the left of the pianoroll
editor.

##### <span id="SECTION00331111000000000000">Old style drum tracks:</span>

These are MIDI tracks as well, but with a few differences. They allow
you to map certain drum sounds with different input notes, and you can
change the output settings of a certain "drum instrument" without having
to alter each single event.

However, they have certain limitations: They only can handle 128 sounds
(even if you have more synthes), they aren't really compatible with MIDI
tracks (you can interchange parts between them, but if you touched the
drum list, you'll get unexpected results), you can't set a program for
the used channel and more.

### <span id="SECTION00331200000000000000">New style drum tracks</span>

Because of these limitations, we introduced the new-style drum tracks.
They're not fully compatible with the old drum tracks, so the old are
still retained. Under "Global Settings", "GUI settings", you can set up
whether you prefer the old or new.

They are handled exactly like plain MIDI tracks (staying compatible with
them), and offer all of the functionality, though in a different way.
They allow you to re-order the drum map efficiently, you can open parts
from multiple drum tracks in <span class="textit">one</span> drum editor
(MusE will separate the sounds from different tracks according to your
settings, see the "Window Config" menu), and you can set programs as
with normal MIDI tracks.

##### <span id="SECTION00331201000000000000">MIDI trackinfo controls:</span>

  - **Output port:**  
    This drop-down list selects the midi port to send midi output from
    this track.
  - **Output channel:**  
    This box selects the midi channel to be used on the output port.
  - **Input and output routing:**  
    Selects midi ports and channels to receive midi from, and soloing
    paths. (See Routes [2.4](#routes)).
  - **Midi through:**  
    This button selects whether midi input is passed through to the
    selected output port.  
    Depending on your midi devices and settings, there are cases when
    this should be off such as using the same port and channel for input
    and output (otherwise a double-note <span class="textit">echo</span>
    will be heard), and cases when it must be on such as when using a
    synthesizer track as output device.
  - **Input detect indicator:**  
    Blinks when midi activity is detected on the selected midi channels
    on the selected midi input ports.
  - **Transpose:**  
    This transposes midi input notes up or down in pitch. This is very
    useful if your midi keyboard hasn't enough keys or the selected
    output device plays an octave too low or high, and you would like to
    shift the octave of the incoming notes to compensate.
  - **Delay:**  
    Adjusts the delay of the notes.
  - **Length:**  
    Adjusts the length of the notes.
  - **Velocity:**  
    Adjusts the velocity of incoming notes. Use it to compensate for a
    too-loud or too-soft keyboard.
  - **Compression:**  
    Adjusts the compression of incoming note velocities. Use it to make
    soft incoming notes louder, and loud notes not so loud.
  - **Instrument:**  
    Selects the midi instrument patch to be used by the selected output
    port. This is equivalent of dialing the patch in the bank and
    program boxes, except it displays a more friendly patch
    <span class="textit">name</span> as defined by the selected output
    port's midi instrument. See instruments, or port configuration
    [2.8.1](#midi_port_config)
  - **H-Bank:**  
    Selects the high bank number of the current patch.
  - **L-Bank:**  
    Selects the low bank number of the current patch.
  - **Prog:**  
    Selects the program number of the current patch.
  - **Volume:**  
    Adjusts the midi volume controller.
  - **Pan:**  
    Adjusts the midi pan controller.

The buttons beside the Prog, Volume, and Pan boxes store the value, at
the current transport position, for midi automation. (See automation
[2.7.1](#midi_automation)).

Note that the 'Prog' button stores H-Bank and L-Bank along with 'Prog'
value, so there are no H-Bank and L-Bank buttons.

The 'All' button simply stores all three Program (and banks), Volume,
and Pan values at once.

<span class="textit">Tip:</span> If the Song Type is GM, GS, or XG, you
may need to store desired values at transport position zero, otherwise
your adjustments may be overridden by the instrument when the transport
is moved back to position zero. If this behaviour is undesired, you can
set the Song Type to 'NO' meaning no song type.

#### <span id="SECTION00331210000000000000">Audio trackinfo sidebar</span>

Unlike the midi trackinfo sidebar, the audio trackinfo side bar is
nothing more than an embedded audio mixer strip, the exact same strip as
found in the mixers. (See mixer [2.2.2](#mixer)).

##### <span id="SECTION00331211000000000000">Effects rack:</span>

On the top of the audio trackinfo sidebar, there is an effects rack
which allows you to apply various plugins on the audio. For more
information on this, refer to [2.6.1](#effects_rack).

## <span id="SECTION00332000000000000000">Parts</span>

Within MIDI, drum and wave tracks, you can create
<span class="textit">parts</span>. Parts are chunks of coherent notes or
wave data which can be moved around, copied, cloned and deleted
independent from other parts.

Parts are created by selecting the pencil tool and then drawing onto the
right part area in the arranger. You can move them with the arrow tool,
delete them using the <span class="textbf">DEL</span> key, and a
right-click opens a popup menu. This menu allows you even more stuff,
such as setting the part's color, saving the part to disk etc.. You can
use <span class="textbf">CTRL+C</span> and
<span class="textbf">CTRL+V</span> for copying and pasting parts.
<span class="textbf">CTRL+B</span> pastes the part as a clone. Pressing
<span class="textbf">SHIFT</span> additionally provides you a dialog
which allows you to paste the part multiple times and set more stuff.

You can also copy parts with the mouse by moving the part with the mouse
while holding down the <span class="textbf">CTRL</span> key.

# <span id="SECTION00340000000000000000"></span> <span id="routes"></span>  
Routes

Routes are how tracks are connected together and to the outside world.
(They are also how Jack midi ports connect to the outside world. See
midi port configuration [2.8.1](#midi_port_config)). Each track strip
has two buttons whose icons look like plugs. One button is for input
routing and the other is for output routing. Clicking on these buttons
will pop up a menu of available input or output routes that you can
connect to. Most audio tracks list other tracks to connect to, but audio
input and output tracks are special: Audio input track input routing
menus list available Jack audio input ports. Conversely audio output
track output routing menus list available Jack audio output ports.

<div data-align="CENTER">

r0.25 ![Image output\_routing](./output_routing.png)

</div>

Meanwhile MIDI and drum tracks allow you to route available MIDI ports
and channels to the track using a handy popup matrix.

<div data-align="CENTER">

r0.25 ![Image midi\_routing\_matrix](./midi_routing_matrix.png)

</div>

## <span id="SECTION00341000000000000000"></span> <span id="anti_circular_routing"></span>  
Anti circular routing

Any routing menu item which would cause a circular routing condition is
grayed out. Find out why the condition would exist by examining routing
paths involved and correct the situation if required.

Also, you cannot use a track's aux sends if the track has an input route
path from ANY Aux Track. (See aux tracks [2.3.1](#aux_tracks)). Aux send
knobs and labels are disabled in that case.

## <span id="SECTION00342000000000000000"></span> <span id="soloing_chain_routes"></span>  
Soloing chain routes

Soloing chains (see solo chains [2.5.2](#soloing_chains)) are really
just routes like any other. The available solo chaining paths are
displayed in the routing popup menus.

# <span id="SECTION00350000000000000000"></span> <span id="track_soloing"></span>  
Track soloing

Soloing allows you to single out a track for listening while muting
others, without you having to mute the other tracks. (See soloing track
attribute [2.3.1](#track_attr_solo)).

## <span id="SECTION00351000000000000000"></span> <span id="phantom_soloing"></span>  
Phantom soloing

In order to solo a track and mute others so that it is heard, MusE
employs 'phantom' soloing: When a track is soloed, MusE automatically
solos all tracks routed to and from this track. (See routes
[2.4](#routes)). A phantom soloed track is indicated by a black square
in the track pane solo column. (See track attributes
[2.3.1](#track_attr_solo)).

<div data-align="CENTER">

<span id="fig:Soloing"></span><span id="295"></span>

<table>
<caption><strong>Figure 2.10:</strong> Soloing, with phantom soloing</caption>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div data-align="CENTER">

</div>
<img src="./soloing_window.png" width="529" height="476" alt="Image soloing_window" /></td>
</tr>
</tbody>
</table>

</div>

## <span id="SECTION00352000000000000000"></span> <span id="soloing_chains"></span>  
Soloing chains

When an audio output track sends audio to some external entity, such as
an external running application, and audio from the external entity is
fed back into a MusE audio input track, solo chains allow you to solo
the input or output, and MusE will complete the path automatically
soloing the other, and all paths that came before or after it.

Solo chains also work with MIDI tracks chained to audio inputs: When a
MIDI track drives some MIDI device whose audio is fed into MusE, solo
chains allow the entire chain to be soloed.

Solo chains are accessed via routing menus. (See solo chain routes
[2.4.2](#soloing_chain_routes)).

# <span id="SECTION00360000000000000000"></span> <span id="plugins"></span>  
Plugins

Plugins are small add-ons which can process a track's data.

MIDI plugins operate on midi and drum tracks, and are found in the
<span class="textbf">Midi</span> menu.

Audio plugins can be applied to any track handling audio (that is,
inputs, outputs, wave tracks, synth tracks). The effects rack section
describes this. (See effects rack [2.6.1](#effects_rack)).

## <span id="SECTION00361000000000000000"></span> <span id="effects_rack"></span>  
The audio effects rack

All audio track types (Input, Output, Group, Wave, Synth, and Aux) have
an effects rack into which audio plugins can be inserted in a chain.
Currently each rack can accommodate up to four plugins.

MusE currently supports LADSPA plugins and DSSI synth and effects
plugins.

Plugins can be added by double-clicking on an entry in the effect rack
in the track info pane (which is shown at the left side of the arranger
when the according track is selected). Right-clicking the rack items
offers a self-explanatory popup menu.

All plugin controls can be automated. (See audio automation
[2.7.1](#audio_automation)).

One must carefully consider how many audio inputs and outputs a plugin
has, and how may channels the particular audio track has (1 mono or 2
stereo), and how MusE uses the plugins in the rack.

Learn more about this in the appendix Understanding the Effects Rack:
[3](#apx_effects_rack)

### <span id="SECTION00361100000000000000"></span> <span id="plugin_guis"></span>  
Audio plugin Graphical User Interfaces (GUIs)

Once a plugin is added, you need a way to manipulate its controls, which
affect its behaviour and operate on the sound.

MusE can show a generic GUI which contains all of the plugin's controls
arranged in a rather plain generic fashion.

Some plugins may also have a native GUI which looks much better (it was
specifically designed for the plugin).

Both GUI types are opened from the effects rack right-click popup menu.

# <span id="SECTION00370000000000000000"></span> <span id="automation"></span>  
Automation

Automation is the ability to record (or construct) and playback exact
sequences of control movements.

MIDI and audio automation are each currently uniquely different, but
share some similarities.

## <span id="SECTION00371000000000000000"></span> <span id="audio_automation"></span>  
Audio automation

Almost all graphical audio controls in MusE can be automated.

This includes an audio track's volume and pan, and the controls of any
plugins in the effects rack, and if the track is a synthesizer track,
all of the synth's controls.

Each control has a manual adjustment value. This value is shown when
there is no automation data at all, or automation has been disabled.

For plugin and synth controls, it is usually more desirable to
manipulate automation with the generic plugin GUIs, because MusE has
full control over their behaviour. (See plugin GUIs
[2.6.1](#plugin_guis)).

There are a few ways to enter audio automation data:

  - By adjusting audio controls while the transport is rolling. MusE
    will record the exact movements.
  - By adjusting audio controls while the transport is stopped, at
    different transport positions. TOUCH mode allows this.
  - By right-clicking any audio control and choosing an operation from
    the automation popup menu. This includes storing, erasing, and
    clearing automation events, and seeking the next or previous event.
  - By drawing the data on the audio track's automation graphs. (See
    track automation [2.3.1](#track_attr_automation)).

#### <span id="SECTION00371010000000000000">Audio automation modes</span>

Each audio track strip has an automation mode button at the bottom.
There are four automation modes:

  - **OFF:**  
    Disables all automation, uses manual value always.
  - **READ:**  
    Automation data is applied to controls. If any automation data
    exists, the manual value is overridden and has no effect.
  - **TOUCH:**  
    Allows you to alter a control at any time, while transport is
    stopped or rolling, If rolling, when the control is released it
    returns to reading from automation data.
  - **WRITE:**  
    Allows to adjust an initial value before rolling the transport.
    While rolling, when the control is released it does not return to
    reading from automation data.

Here is a screenshot of automation WRITE mode, and some automation data,
with the track pane automation popup menu showing (see track automation
[2.3.1](#track_attr_automation)):

<div data-align="CENTER">

<span id="fig:audio_automation"></span><span id="329"></span>

<table>
<caption><strong>Figure 2.11:</strong> Audio automation graphs</caption>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div data-align="CENTER">

</div>
<img src="./main_window_with_automation.png" width="782" height="524" alt="Image main_window_with_automation" /></td>
</tr>
</tbody>
</table>

</div>

<span id="midi_automation"></span>

## <span id="SECTION00372000000000000000">Midi automation</span>

MIDI automation is a slightly different concept: Unlike audio
automation, currently there is no automation 'mode' and it doesn't
record graphical control movements. Data is viewed from within the
pianoroll and drum editors, by clicking on the 'Ctrl' button on those
canvases.

Similar to audio controls, each midi control has a manual adjustment
value. This value is overridden when there is midi automation data.

There are a few ways to enter MIDI automation data:

  - By adjusting external MIDI controls (such as a midi keyboard pitch
    or modulation wheel) while the transport is rolling and both the
    transport and midi track are in record mode. MusE will record the
    exact movements. As mentioned earlier, note that graphical control
    movements are not recorded.
  - By right-clicking any midi control and choosing an operation from
    the automation popup menu. This includes storing and erasing
    automation events.
  - By adjusting volume, pan, bank or program boxes in the midi
    trackinfo panel and clicking the corresponding volume, pan, or
    program buttons. (See midi trackinfo
    [2.3.1](#midi_trackinfo_sidebar)).
  - By drawing the data on a midi part's automation graphs.

Here is a screen shot of a midi track, containing a midi part which has
been opened with the pianoroll editor and automation data showing.

The 'Ctrl' popup menu (bottom left) shows available midi controllers and
the green dot indicates there is some data.

<div data-align="CENTER">

<span id="fig:midi_automation"></span><span id="339"></span>

<table>
<caption><strong>Figure 2.12:</strong> MIDI automation graphs</caption>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div data-align="CENTER">

</div>
<img src="./main_window_with_midi_automation.png" width="628" height="620" alt="Image main_window_with_midi_automation" /></td>
</tr>
</tbody>
</table>

</div>

# <span id="SECTION00380000000000000000">Configuration</span>

## <span id="SECTION00381000000000000000">MIDI ports</span>

MIDI ports provide an abstraction layer for your MIDI hardware and
synthesizers (which can be both software and hardware synthesizers), and
other MIDI applications. Port are numbered. In order to produce sound,
each MIDI track is assigned to exactly one MIDI port, to which the MIDI
events are then sent.

The advantage of this abstraction layer is that if your system changes,
for example you change MIDI hardware, then you need only modify the
ports instead of all the tracks using those ports. This is similar to
the audio input and output track abstraction to the outside world.

<span id="midi_port_config"></span>

#### <span id="SECTION00381010000000000000">MIDI port configuration</span>

In the midi/softsynth configuration menu, you must map the port numbers
to the actual devices (by selecting ALSA or jack midi ports, or synth
plugins).

Try left-clicking on the "Ports" column of some MIDI track. If you use a
soft synth, right-clicking the Ports column of the synth or any track
using the synth lets you launch the synth's GUI.

<div data-align="CENTER">

<span id="fig:midi_config_window"></span><span id="348"></span>

<table>
<caption><strong>Figure 2.13:</strong> Midi configuration window</caption>
<colgroup>
<col style="width: 100%" />
</colgroup>
<tbody>
<tr class="odd">
<td><div data-align="CENTER">

</div>
<img src="./midi_config_window.png" width="865" height="597" alt="Image midi_config_window" /></td>
</tr>
</tbody>
</table>

</div>

#### <span id="SECTION00381020000000000000">Columns in the MIDI configuration ports list:</span>

  - **GUI:**  
    For synthesizer devices, indicates if a gui is available and if it
    is showing. Click to show.
  - **I:**  
    If present, the port can accept MIDI input. Click to enable or
    disable it.
  - **O:**  
    If present, the port can send MIDI output. Click to enable or
    disable it.
  - **Instrument:**  
    Selects the instrument to be used when MIDI is played through the
    port.
  - **Device name:**  
    Selects or creates a MIDI device assigned to the port. These can be
    Jack MIDI devices or ALSA MIDI devices (if ALSA is enabled), or soft
    synthesizers. Jack MIDI devices are created by selecting Create Jack
    Device from the Device name drop-down menu. Jack MIDI devices can be
    renamed as you wish by clicking the device name. Soft synthesizers
    are created by clicking in the soft synthesizer list and then Add
    Instance. Or you can simply create a new synthesizer track from the
    arranger track list, or even the mixer menus.
  - **In and Out routes:**  
    These are for Jack MIDI devices, they are the routes to and from
    available Jack MIDI ports. Jack may provide different alias names
    for these ports, you can select which alias is shown.
  - **Default in channels:**  
    Auto-connect these port channels to new midi or drum tracks.
  - **Default out channel:**  
    Auto-connect new midi or drum tracks to this channel on the port.
  - **State:**  
    Indicates the state of the port including any errors opening it.

## <span id="SECTION00382000000000000000">Global settings</span>

### <span id="SECTION00382100000000000000">Audio settings</span>

#### <span id="SECTION00382110000000000000">Minimum control period</span>

Plugins can usually process an arbitrarily small (or large) amount of
samples. If some plugin control value changes continuously, to provide
ideal listening experience, MusE would need to call the plugin 44100
times a second, asking for one single value at a time. With the minimum
control period setting, the user can force MusE to ask the plugin for at
least N values. Setting this value to 64 would in this situation make
MusE call the plugin
<span class="MATH">![$689=\\frac{44100}{64})$](img1.png)</span> times a
second, asking for 64 values at a time. While doing this will reduce
accuracy of control changes, it may also reduce CPU usage, because
calling the plugin more often, requesting smaller chunks, is more
expensive than calling it seldomly, requesting larger chunks.

##### <span id="SECTION00382111000000000000">Recommendation</span>

If you have no performance problems, or if you want to do the final
downmix of your project, set this to a low value. If you're experiencing
performance problems, increasing this value might help.

# <span id="SECTION00400000000000000000"></span> <span id="apx_effects_rack"></span>  
Appendix

# <span id="SECTION00410000000000000000">Understanding the effects rack</span>

One must carefully consider how many audio inputs and outputs a plugin
has, and how may channels the particular audio track has (1 mono or 2
stereo), and how MusE uses the plugins in the rack.

MusE will try to internally create as many independent copies
(instances) of a plugin as necessary, to satisfy the number of channels
in the audio track. Basically it divides the number of track channels by
the number of plugin audio inputs or outputs to determine how many
copies to make. First it examines the number of plugin audio outputs,
and if there are none, it will examine the number of audio inputs, and
if there are none, it will simply use just one plugin copy.

For mono tracks with plugins having more than one audio input or output,
MusE uses the first input or output and ignores the rest.

For stereo tracks:

|               |         |        |                         |                          |
| ------------- | ------- | ------ | ----------------------- | ------------------------ |
| plugin inputs | outputs | copies | track in route channels | track out route channels |
| 0             | 0       | 1      | 0                       | 0                        |
| 0             | 1       | 2      | 0                       | 2                        |
| 0             | \>=2    | 1      | 0                       | 2                        |
| 1             | 0       | 2      | 2                       | 0                        |
| 1             | 1       | 2      | 2                       | 2                        |
| 1             | \>=2    | 1      | 1 (L only)              | 2                        |
| \>=2          | 0       | 1      | 2                       | 0                        |
| \>=2          | 1       | 2      | 2                       | 2                        |
| \>=2          | \>=2    | 1      | 2                       | 2                        |

Notice that on a stereo track with a plugin having one audio input and
two audio outputs, only the first track input route channel is used
(left only).

These same rules apply to inter-plugin audio when more than one plugin
is in the rack chain. Extra audio outputs of one plugin may be ignored
by the next plugin if not used.

Currently specialized plugins with many inputs and/or outputs are not
really useful in MusE.

Nor are so-called 'realtime' control plugins which use audio inputs and
outputs for control signals.

Loud noise alert\! Beware of using such plugins in an audio effects
rack.

Example: Consider a stereo Audio Input track with these effect rack
LADSPA plugins:

  - comb\_splitter Comb Splitter by Steve Harris
  - tap\_stereo\_echo Tap Stereo Echo by Tom Szilagyi

The Comb Splitter has one audio input and two audio outputs. The Stereo
Echo has two audio inputs and two audio outputs.

The stereo Audio Input track will therefore ignore its second input
route connection. It will process the left input only, separating it
into stereo with the Comb Splitter, passing the split stereo signal into
the Stereo Echo, finally producing stereo output available at the Audio
Input track's output routes.

One improvement would be not creating unused redundant plugin copies
between plugins in stereo tracks. For example, for a plugin having one
audio input and one audio output, feeding a plugin having one audio
input and two audio outputs, the extra copy of the first plugin is
redundant and not required, but currently it is created anyway.  

-----
