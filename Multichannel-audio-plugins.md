## Use multichannel audio plugins

The example uses the AVL Drumkit Black Pearl Multi. The goal is to have separate drum sounds on separate audio channels so we can add fx and pan the different sounds separately from one another.

From [AVL Drumkits](http://x42-plugins.com/x42/x42-avldrums):

> Multi Channel Layout
>
> The plugin ports are named, when using pin-management in Ardour or Mixbus, the names are displayed. Also fan-out will use the port-name as part of the created bus. For reference the 9 ports are
>
> 1 Kick (mono)
>
> 2 Snare (mono)
>
> 3 Hi-Hat (mono)
>
> 4 Tom (mono)
>
> 5 Floor-Tom (mono)
>
> 6+7 Cymbals (stereo)
>
> 8+9 Percussions (stereo)

Make sure you have installed the AVL Drumkit from for example [AVL Drumkits](http://x42-plugins.com/x42/x42-avldrums) or [KXStudio Plugins Repository](https://kx.studio/Repositories:Plugins).

Start MusE.

Do the following in the Arranger:

1. Add the synth (drumkit)
Right click in the Tracks list and select `Add Synth > LV2 (Synths) > Black Pearl Drumkit Multi LV2`.

2. Set the Channel grouping to Mono
In the Audio Track for the drumkit click the small arrow to the right.
Select `Output routing > Channel grouping: Mono`.

![Set the Channel grouping to Mono](img/mc2.png)

3. Add a Drum Track
Add Drum Track for controlling the drums, and make sure it is connected to the Black Pearl drumkit. Rename it "drums".

4. Add a Part
Add a part, 1 bar long, and add some kicks and snares.

5. In the Arranger: Adjust the From and To markers to the beginning and end of the new part, and set Muse to Loop. Press Play. You should hear the Kick and Snare, the Kick to the left and the Snare to the right.

![Listening to the snare and kick](img/mc5.png)

6. Disable normal output of drums
Select the Black Pearl synth track.
In the mixer strip, make sure Black Pearl is not outputting to the main output by deselecting `Out 1`. Now you cannot hear anything but the meter is still moving.

![Deselect Out 1](img/mc5.png)

7. Create an Audio Group Track for the kick drum
Create an Audio Group Track and rename it "BP Kick".

8. Setup the Audio Group Track for the kick drum
In the mixer strip set it to stereo to be able to pan it (enable the "eternity" symbol).

![Set the Audio Group Track to Stereo](img/mc8a.png)

Click `Input routing`, set it to `Mono`, and in the list presented by `Black Pearl Drumkit Multi LV2` select channel 1: 1 and 2 (left and right). The meter should start to move.

![Setup the input channels](img/mc8b.png)

Click `Output routing`, set it to `Stereo` and in the list below `Out 1` select `1 > 1` (left) and `2 > 2` (right). (They are selected as a pair.)
You should now hear the kick.

![Setup the output channels](img/mc8c.png)

9. Create an Audio Group Track for the snare drum 
Create an Audio Group Track and rename it "BP Snare".

10. Setup the Audio Group Track for the snare drum
In the mixer strip set it to stereo to be able to pan it (enable the "eternity" symbol).
Click `Input routing`, set it to `Mono`, and in the list presented by `Black Pearl Drumkit Multi LV2` select channel 2: 1 and 2 (left and right). The meter should start to move.
Click `Output routing`, set it to `Stereo` and in the list below `Out 1` select `1 > 1` (left) and `2 > 2` (right). (They are selected as a pair.)
You should now also hear the snare.

11. Repeat for the rest of the channels you are going to use of the Black pearl kit.
You can now adjust the pan and volume separately for each drum sound. You can also add fx to for example only the snare.