Here’s how I did it …

## Grid settings

Before starting, there’s some setup work to be done …

### Grid snapping

Make sure these settings are enabled: 

![](https://user-images.githubusercontent.com/218624/45923965-aa8dc100-bea8-11e8-91eb-54e55b0993fd.png)

1. Snap during transform
1. Snap to: Increment
1. **Disable** absolute grid alignment (you may need to toggle this setting [depending on situation](https://www.youtube.com/watch?v=TbjQY9-Iy1k))

### Grid size

In Blender, as a default, I set my grid “scale” to `0.5` unit, and my default cube to `0.5` radius, as this matches Unity’s unit/default scale/unit/cube size.

For voxel/pixel-like art in Blender, I want to create a grid that has 16 grid units per `0.5` cube size.

Create a `0.5` unit cube; select a 3D object, hit <kbd>TAB</kbd> to enter edit mode, and:

- Click the <kbd>N</kbd> key; this will toggle the “Show Properties region” menu
- Scroll down to the “Display” section and change “Lines” to `256`, “Scale” to `0.625` and “Subdivisions” to `1`:  
    ![](https://user-images.githubusercontent.com/218624/45921063-1c431c00-be63-11e8-99c7-f33838a89124.png)
    - `0.5` / `8` = `0.625`; note that blender rounds this number down to `0.62`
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

## Voxel/pixel unit

Create a new cube mesh object; upon it’s creation, set the size to `0.03125`. This will create a cube that is 0.0625 square:

![](https://user-images.githubusercontent.com/218624/45924618-81c1f780-beb9-11e8-89ae-edbc6edd3f07.png)

## Mirroring

In object mode, move your 1/16 sized cube to a good starting location; in this case, I’m starting with the feet.

Once you have moved your object to a desired location, use <kbd>CTRL</kbd> + <kbd>A</kbd> and reset the object’s location.

Next, apply the “Mirror” modifier and set it to mirror along the `Y` axis.

![](https://user-images.githubusercontent.com/218624/45924506-5ee21400-beb6-11e8-973d-c965a30c12c3.gif)

## Build your character

Using extrude (<kbd>E</kbd>), build a simple character mesh:

![](https://user-images.githubusercontent.com/218624/45931708-7a850300-bf26-11e8-9969-e23da733be22.png)

![](https://user-images.githubusercontent.com/218624/45931840-7d80f300-bf28-11e8-9bf7-55550d2ef08b.png)

## TODO

- Add frills to mesh to make more unique
- Apply mirror and clean up mesh
- Texture map
- Add rigging (use IK)
- Animations/poses
- Export FBX to Unity
- Setup simple platform game using character
- Bonus! Pixel art tiles

## Links

- [How to animate your character in three minutes!](https://www.youtube.com/watch?v=3Hmhtwq8Fpc&t)
