The top of the UI is divided into two tabs, Main and Animation Utilities. Below that are the options for the effects, some extra mask controls, and the buttons to process and move between files.

# Main
![Main UI page](https://github.com/iliketigerz/GifCensor/blob/main/docs/gc_main.png)
This tab is where you will spend the bulk of your time. You can see your file and create your [masks](https://github.com/iliketigerz/GifCensor/wiki/Masks).
Once an image is loaded, you can pan around with the middle mouse button and zoom in and out on the image.
Mask drawing controls are located at the top of the window.
Note that files cannot be dragged directly into this editing area. This is a software limitation. You can drag them anywhere else!

## Drawing

Masks are done by drawing in the window. At the top there are three buttons to pick between "Paint Mode", "Rectangle Mode" and "Flood fill mode". In paint mode, left click to draw, right click to erase. You can change the brush size with the slider.  In the rectangle mode just click and drag to draw a rectangle. The flood fill mode works the same as in most other programs, with a slider to adjust the sensitivity. It only uses the first frame in videos and gifs, so YMMV, but can help sometimes.

## Effects
Located in the lower left. Pick an [effect](https://github.com/iliketigerz/GifCensor/wiki/Effects) using the radio buttons. Effects that have their own settings will have some extra fields or controls next to it.

The opacity control allows effects to be overlaid on the original file.

## Processing and queue buttons
In the bottom right, click "process" to apply the effect. The progress is displayed in the box above it. There are some arrows to let you navigate the "image history", when an image is processed it gets added to the history. You can clear it with the button at the bottom to release control of those files. The middle arrows step forward and back 1 image, the outer ones will jump to the start or end of the history.

## Mask tools
### Basic tools
Lets you clear or invert the mask, or reuse the last cached mask. This is useful if you want to try an edit again, if you process a file and it's not quite what you want, you can use the arrows to go back to the last one, then load the last mask, tweak settings and try again.

### Frame ranges
For gifs and videos, you can also set a range of frames to which the effect is applied. You turn this on and off with the "Apply effect to frames:" checkbox, then adjust the start and end frame numbers as needed. Click "Show start" or "Show end" to show that frame in the main viewing window. A warning will be displayed if your start frame is after the end frame, it will not let you process the video until this is fixed (doesn't matter if you aren't using the frame range, or are processing an image).

The "step" button will increment the range by the difference between them, this helps in cases where you want to apply lots of sequential edits to a video, after you apply an effect you can just hit "step" and make the next one. This is very useful if you are working through a video where you have the "process video" option off to save time, and won't not be able to see where the last effect ended.

### Chroma keying
This saves you a lot of work if you want to "track" something in a video or gif, if it's mostly a consistent color. Tick the checkbox to enable. You must mask the area which you want the chroma keying to be applied to! Click "eyedropper" and then click on the displayed image / video / gif to pick a color from it, or press the "color picker" button and add a new custom color if you know the color code instead. The sensitivity value is fairly arbritary, just adjust it as needed. Here is an example of it in use, I picked a color on the apple with a fairly high sensitivity (~100). The mask was an L shape that encompassed everywhere I wanted to modify. While not perfect, it's good enough for now. With extra work and careful color picking the result can be improved. Otherwise for 2d animations it works a lot better.

![gif of the chroma keyer in use](https://github.com/iliketigerz/GifCensor/blob/main/docs/BBB_apple_chroma_pixel.gif)

# Animation Utilities
![Main UI page](https://github.com/iliketigerz/GifCensor/blob/main/docs/gc_util.png)
Some basic things to aid with video / gif processing. 
Most of it is taken up with a side by side view of the start and end frame, as set by the frame ranges option. These frames get extracted when an animation is loaded. If you change the frame range, click "Show frames at range" to update the display.

"Reuse processed frames" - Enabled by default. When you process a video, you end up with a folder called (filename)_frames, then (filename)_frames_processed. When this setting is on, any subsequent edits you make will get applied to the frames in the _frames_processed folder, instead of extracting the frames from any modified file. If you turn this off, the program will try to use the original _frames folder, if it exists. Note that this behaviour doesn't cause issues if you start working on a new file with a different filename, you won't end up with the other one's frames. The implementation for this still has some flaws to work out, the program will always search for the newest _frames_processed folder so if you want to use an older exported video, make sure to clear the history and then reimport the file.

"Purge frame folders" will delete any _frames or _frames_processed folders in the same folder as the currently open file, irrespective of filename! Take care not to delete something you care about. You can always manually delete folders later in file explorer, etc.
