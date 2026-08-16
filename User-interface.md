![Main UI page](https://github.com/iliketigerz/GifCensor/blob/main/docs/gc_main.png)

The top of the UI is divided into two tabs, Main and Animation Utilities. Below that are the options for the effects, some extra mask controls, and the buttons to process and move between files.

## Main
This tab is where you will spend the bulk of your time. You can see your file and create your [masks](https://github.com/iliketigerz/GifCensor/wiki/Masks).
Once an image is loaded, you can pan around with the middle mouse button and zoom in and out on the image.
Mask drawing controls are located at the top of the window.

## Effects
Located in the lower left. Pick an [effect](https://github.com/iliketigerz/GifCensor/wiki/Effects) using the radio buttons. Effects that have their own settings will have some extra fields or controls next to it.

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

