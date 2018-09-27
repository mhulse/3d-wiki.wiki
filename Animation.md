## Basic commands in Dope Sheet view:

- <kbd>B</kbd> to select multiple
- <kbd>X</kbd> for delete
- Arrow keys left right for advance 1 frame
- Arrow keys up and down to jump to next/previous keyframe
- <kbd>SHIFT</kbd> + arrow key left and right to jump to beginning or end of visible timeline

## Dope Sheet Basic usage

To open the dope sheet, make a split window view and choose “Dope Sheet” from the “3D viewport” menu.

On frame 1, select your object in 3D view, and press <kbd>I</kbd> key. This will bring up a list of options that you can apply keyframes to (for example, location).

In the dope sheet view, move the playhead line to desired frame number; in 3D view, press <kbd>I</kbd> key again. Choose the same keyframe item as before (location).

You can now drag back and forth the playhead line to see your animation.

## Action Editor

Split 3D view and set one view to the “dope sheet” and switch the “editing context” to “action editor”:

![](https://user-images.githubusercontent.com/218624/46055715-233b8a00-c102-11e8-9fb0-6873097af5fc.gif)

## Inherit rotation and scale

You may find that turning off either of these options may yield desirable results depending on situation; for example, disabling rotation of a “chest” bone can make the rig behave/look and animate better:

![](https://user-images.githubusercontent.com/218624/46056346-06ed1c80-c105-11e8-880d-5418f2eb0b3a.gif)

## Duplicate keyframes

Use <kbd>B</kbd> to select, then <kbd>SHIFT</kbd> + <kbd>D</kbd> for duplicate, and move to desired location.

## Reverse pose paste

In 3D viewport, in pose mode, with all bones selected type <kbd>CMD</kbd> + <kbd>C</kbd>; move your timeline down and then press <kbd>SHIFT</kbd> + <kbd>CMD</kbd> + <kbd>V</kbd> to paste a reverse pose. From there, you can press <kbd>I</kbd> to insert keyframes.

This technique is used to fill out the second half of a walk cycle.

## Play animation

<kbd>OPTION</kbd> + <kbd>A</kbd>

### End frame walk cycle

If you end on frame 33, set timeline end frame to 32, thus avoiding duplicate frames for first and last frames.

## Hide bones

Use <kbd>OPTION</kbd> + <kbd>A</kbd> to play animation, and then <kbd>H</kbd> to hide selected bones (in pose mode).

## Keyframe interpolation

Hover over keyframe area and press the <kbd>T</kbd> key.

**Note:** When blocking out an animation, it can help to set your keyframes to “constant interpolation”.

## Breakdown slider

When between two keyframes for selected bones, press <kbd>SHIFT</kbd> + <kbd>E</kbd> and you can drag side to side to see an interpolation between the two keyframes.

## Links

- [Blender Character Animation: Walk Cycle](https://www.youtube.com/watch?v=DuUWxUitJos&t=80s)
