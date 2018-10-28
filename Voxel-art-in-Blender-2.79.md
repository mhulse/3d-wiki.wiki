Here’s how I did it …

## Grid settings

Before starting, there’s some setup work to be done …

### Grid snapping

Make sure these settings are enabled: 

![](https://user-images.githubusercontent.com/218624/45923965-aa8dc100-bea8-11e8-91eb-54e55b0993fd.png)

1. Snap during transform
1. Snap to: Increment
1. **Disable** absolute grid alignment (you may need to toggle this setting [depending on situation](https://www.youtube.com/watch?v=TbjQY9-Iy1k)) … I have found that you want to use absolute grid alignment when alighting a single line of verts/edges/faces and disable it when moving objects.

**IMPORTANT:** Make sure the center point of 3D object is precisely on grid. I have found that it works best to always set object’s origin points to the 0,0,0 coordinate and only move/scale/rotate objects in edit mode only:

![](https://user-images.githubusercontent.com/218624/46912904-cb40b800-cf36-11e8-8200-bf176c80cb79.png)

**NOTE:** You may need to force-fit an object to the grid; I have found that a good trick is to go into object mode, select your object, set it’s origin point to be on a corner point of the grid from where you want the scale origin, and then open the properties panel (<kbd>T</kbd> key), and in the `dimensions` input, do the math to scale the object to fit the grid. For example, grid unit size of `0.03125`, then multiple * 8, becomes 0.25; now the object is 8 grid units high:

![](https://user-images.githubusercontent.com/218624/47591408-569d4e80-d924-11e8-9eaa-5e34efbdb17f.png)

When done scaling, reset your object’s origin point back to 0,0,0.

### Grid size

In Blender, as a default, I set my grid “scale” to `0.5` unit, and my default cube to `0.5` radius, as this matches Unity’s unit/default scale/unit/cube size.

For voxel/pixel-like art in Blender, I want to create a grid that has 16 grid units per `0.5` cube size.

Create a `0.5` unit cube; select a 3D object, hit <kbd>TAB</kbd> to enter edit mode, and:

- Click the <kbd>N</kbd> key; this will toggle the “Show Properties region” menu
- Scroll down to the “Display” section and change “Lines” to `256`, “Scale” to `0.0625` and “Subdivisions” to `1`:  
    ![](https://user-images.githubusercontent.com/218624/45921063-1c431c00-be63-11e8-99c7-f33838a89124.png)
    - `0.5` / `8` = `0.0625`; note that blender rounds this number down to `0.062`
- Scroll down to “Edge Info” and check “Length”  
    ![](https://user-images.githubusercontent.com/218624/45921418-e9e8ed00-be69-11e8-89af-7ad36cc35ec8.png)

Now, when you create a `0.5` radius cube, the grid units will be `1/16` increments, thus cubic snapping will be easy in perspective and orthographic views.

![](https://user-images.githubusercontent.com/218624/45921438-67acf880-be6a-11e8-9521-b0614004019c.png)

Note in the above image, there are 16 grid units per square cube dimension.

## Unity player reference object

In Unity, the default character controller size is `1w` x `1.8h` x `1d` (Unity units). This is important to know, as you can keep the character size near this number and not have to worry about scaling up or down when making a game in Unity.

In Blender, create a new cube at `0.5` radius (after creating the object, you can press <kbd>T</kbd> to show properties for the object you just created; edit the “Radius” value to be `0.5`).

Next, go into edit mode and extrude the top face:

- In face select mode, select the top face and press the <kbd>E</kbd> key
- Press the numeric <kbd>1</kbd> key; this will extrude the face by `1` unit
- Return back to object mode
- Move reference object off to side

You should end up with a 2-unit tall reference object that looks like:

![](https://user-images.githubusercontent.com/218624/45923841-be83f380-bea5-11e8-922d-552f2341bfbc.png)

**Note:** Scene shader is set to “Wireframe” (click <kbd>Z</kbd> key and choose “Wireframe”).

## Voxel template object

Create a new cube mesh object; upon it’s creation, set the size to `0.03125`. This will create a cube that is 0.0625 square:

![](https://user-images.githubusercontent.com/218624/45924618-81c1f780-beb9-11e8-89ae-edbc6edd3f07.png)

Move this object off to the side for use later (see below).

## Voxel-like character

For this tutorial, I’m going to create a really basic voxel-like character.

### Voxel starting point

Select the voxel template object and <kbd>CMD</kbd> + <kbd>C</kbd> to copy and paste in place.

In object mode, move your 1/16 voxel template object to a good starting location; in this case, I’m starting with the feet.

### Mirroring

**This is optional, but could save you time depending on complexity of character.**

Once you have moved your object to a desired location, use <kbd>CTRL</kbd> + <kbd>A</kbd> and reset the object’s location.

Next, apply the “Mirror” modifier and set it to mirror along the `Y` axis.

![](https://user-images.githubusercontent.com/218624/45924506-5ee21400-beb6-11e8-973d-c965a30c12c3.gif)

### Basic character structure

Using extrude (<kbd>E</kbd>), build a simple character mesh:

![](https://user-images.githubusercontent.com/218624/45931708-7a850300-bf26-11e8-9969-e23da733be22.png)

![](https://user-images.githubusercontent.com/218624/45931840-7d80f300-bf28-11e8-9bf7-55550d2ef08b.png)

### Apply mirror and cleanup

Once you’re happy with the basic end result, apply the mirror modifiers:

![](https://user-images.githubusercontent.com/218624/45933179-88458300-bf3c-11e8-8aab-d3c9ecfc08d5.png)

Select all of the character’s body parts and use <kbd>CTRL</kbd> + <kbd>J</kbd> to make them one object:

![](https://user-images.githubusercontent.com/218624/45933308-c8a60080-bf3e-11e8-8b52-61b801fb6bf9.gif)

Go into edit mode and clean up any interior faces: Select face and use <kbd>X</kbd> key to delete “face”.

## TODO

- Add frills to mesh to make more unique
- Texture map
- Add rigging (use IK)
- Animations/poses
- Export FBX to Unity
- Setup simple platform game using character
- Bonus! Pixel art tiles

## Links

- [How to animate your character in three minutes!](https://www.youtube.com/watch?v=3Hmhtwq8Fpc&t)
