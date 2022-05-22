# Blender
- https://blender.org/download
- https://github.com/nutti/Screencast-Keys/releases _(useful for screen casting)_

## Deliverables
Static mesh and associated textures.

## Reference
When modeling a new `game object`, we start by gathering reference. What makes this thing believable in the world we wish to build?

Reference can be **any type of media that communicates the _next steps_ we need to proceed**:
- Text Descriptions
- Image Search
- Concept Art
- Photos
- Maquettes
- Drawings on napkins.
- Whiteboards
- Lego Bricks
- A cut up paper bag with stickers.
- Any; or all of the above!

Store any reference images into a [PrueRef](https://www.pureref.com/download.php) file in the `game object`'s folder. PurRef is an awesome reference image layout application that streamlines the image gathering and sorting process for digital artists of any kind. _(not sponsored)_. The app may be used for free, but please consider supporting the developers of this wonderful tool - https://www.pureref.com/download.php


## Box Model

### Modifiers
- `Mirror`
  - Clipping: **`🗹`** _(as needed)_
  - Merge: `0.1 m`
- `Smooth`

### Hotkeys
#### `Edit Mode`
  - Vertex select: **`[1]`**
  - Edge select: **`[2]`**
  - Face select: **`[3]`**
- Extrude: **`[E]`**
- Loop Cut: **`[Ctrl]` + `[R]`**


## Vert Model
![image](https://user-images.githubusercontent.com/47279470/169632648-8f7715b6-1518-4e91-a6b7-bfc87df557c5.png)

### Modifiers
- **`Mirror`**
  - On Cage: **`🗹`**
  - Clipping: **`🗹`** _(as needed)_
  - Merge: `0.1 m`
- **`Skin`**
  - Smooth Shading: **`🗹`** _(only visible in `Object Mode`)_
  - Mark "pelvis" vertex as root: `[Mark Root]`
- **`Subdivision Surface`**
  - Levels Viewport: `2`

### Hotkeys
- `Edit Mode` > `Vertex Selection` > Scale vertex radius: **`[Ctrl]` + `[A]`**


## Hi Poly Sculpt
### Hotkeys
#### `Sculpt Mode`
- Build out: **`[LMB]` drag**.
- Push in: **`[Ctrl]` + `[LMB]` drag**
- Smooth: **`[Shift]` + `[LMB]` drag**
- Size Brush: **`[F]`**


## Lo Poly Retopo

### Modifiers
- **`Mirror`**
  - Clipping: **`🗹`** _(as needed)_
- **`Shrink Wrap`**
  - Target: `Sculpt Object`

### Hotkeys
- `Edit Mode` > `Vertex Selection` or > Extrude to mouse click _(vert & edge)_: **`[Ctrl]` + `[RMB]`**



## Lo Poly Unwrap
- Mark Seams

## Bake Hi Poly to Lo Poly
- `Render Properties` tab
  - Render Engine: `Cycles`
  - `Bake`
    - Bake Type: `Normal` or `Ambient Occlusion`
    - Selected to Active: **`🗹`**


## Texture Paint
### Material
How to set up **"layers"** when texture painting.

![image](https://user-images.githubusercontent.com/47279470/169720649-e5c101c2-c830-4141-b5f0-9cfd9201e052.png)


- Set up needed textures:
  - Base Color _(Albedo)_
  - Ambient Occlusion
  - Specular
  - Roughness
  - Normal
- Color Grid _(the one with grid numbers)_