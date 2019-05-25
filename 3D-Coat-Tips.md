## Pro tip: High poly paint and bake to low poly

> … if you paint onto a sculpt, then try baking to low poly, make SURE your paint layers are not named the same as your sculpt layers, or else the low poly bake will not take.
>
> For example, your sculpt is named “hair” and your paint layer for the sculpt is named “hair”, the baking process will try to take the name of the sculpt as the layer it should bake texture information to
so in this case, the name conflicts and it doesn’t bake but won’t ever let you know whats up.
>
> To fix this, you simply **make sure the sculpt is NOT named the same as the paint layer**, or vice versa

h/t [@caseydedore](https://github.com/caseydedore)

## Navigation

These notes are based on [Wacom mapping](#wacom-mapping).

- **Rotate:** Click on background with pen and drag
- **Translate:** Click on background with pen, click <kbd>MMB</kbd> (top pen button) and drag
- **Zoom:** Click on background with pen, click <kbd>RMB</kbd> (bottom pen button) and drag

## Shaders

### Apply to all

If you have multiple objects, you can right-click on a shader and “Apply to all”. Conversely, if you have a single object, just click on the shader.

## Sculpt mode

### Smoothing

Hold down shift key in a tool to smooth

### Change brush depth or size

<kbd>RMB</kbd> on mesh and drag either along x or y to change depth or size:

![](https://user-images.githubusercontent.com/218624/49425374-3a29d880-f752-11e8-8ef6-ddb4abec8a38.gif)

### Optimal resolution

> Starting out, try to stay as low as possible for as long as possible, only increasing when you're ready to refine on the next level of detail.
>
> For optimal target density, go for the minimum needed to provide the correct “non faceted” look at the correct distance you need.
>
> h/t [@caseydedore](https://github.com/caseydedore)

### Resolution test

> Take a test object, increase the mesh resolution a bunch, test tools, then keep going until things seem slow, then you know the limits of a single object while sculpting.
>
> h/t [@caseydedore](https://github.com/caseydedore)

## Voxel sculpting

### Per-object resolution

Using the VoxTree (layers) you can have multiple objects that are resolution-independent of one another. This is useful due to the fact that smaller objects may need less resolution/voxel density than larger ones (or objects that need more detail).

### Merging objects of differing resolutions

When they merge, the highest resolution object is the target resolution for all objects in the merge.

## Wacom mapping

Model: **Wacom Intuos Drawing Tablet, 7.9"x 6.3", Black (CTL4100)**

### General settings

![](https://user-images.githubusercontent.com/218624/49424639-11a0df00-f750-11e8-9182-bff27d8a3cf4.png)

![](https://user-images.githubusercontent.com/218624/49424661-25e4dc00-f750-11e8-8c7a-5cb8c0dcf12a.png)

![](https://user-images.githubusercontent.com/218624/49424684-3432f800-f750-11e8-9169-5c574536751b.png)

### Specific settings

![](https://user-images.githubusercontent.com/218624/49424713-47de5e80-f750-11e8-8503-98f501970a4d.png)