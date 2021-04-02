<img alt="Card" src="https://i.imgur.com/UDyoxXf.png" width="100%">

**UniMaker • Manual** // Version: ``1.2`` [UniMaker 1.S]

1. [User Guide](#user-guide)  
1.1 [Basics](#basics)  
1.2 [Troubleshooting](#troubleshooting)  
1.3 [Questions and Answers](#questions-and-answers)  
2. [Customization Guide](#customization-guide)  
2.1 [First Steps](#first-steps)  
2.2 [Reference](#reference)  
2.3 [Using Themes](#using-themes)  
3. [Developer Guide](#developer-guide)  
3.1 [Compiling](#compiling)  
3.2 [Importing Songs](#importing-songs)  

# User Guide

*This section is made to be consulted by any user.*

## Basics

### Player controls

|Action		|Keyboard Key			|Gamepad Button
|-|-|-
|**Move**	|◁, ▷ *or* A, D		|◁, ▷
|**Crouch**	|▽ *or* S				|▽
|**Jump**	|X, P *or* Shift		|B *or* X
|**Dash**	|Z, O *or* Ctrl			|A *or* Y
|**Spin**	|△ *or* W + **Jump**	|L *or* R

### Shortcut keys

|Key 			|Action
|-|-
|**SPACEBAR**	|Quick test your course.
|**ALT**		|Test your course from the beginning.
|**TAB**		|Open elements menu.
|**L**			|Switch layout visibility.
|**G**			|Switch grid visibility / type.
|**V**			|Switch player visibility.
|**T**			|Switch player trails.
|**ESCAPE**		|Open main menu.
|**END**		|While playing a course: Start over.

### Managing courses

By clicking on the **coursebot** <img alt="coursebot" src="https://i.imgur.com/HK6vvU7.png" width="24"> icon, the following options will be available:

- <img alt="save" src="https://i.imgur.com/YJoLbH3.png" width="16"> **Save** - Exports your course into a file to your local storage.
- <img alt="load" src="https://i.imgur.com/mFt2Htn.png" width="16"> **Load** - Imports a course file from your local storage. It replaces any data that is currently loaded in the course maker, make sure to save your current course before loading another one.
- <img alt="image" src="https://i.imgur.com/xov59pV.png" width="16"> **Image** - Generates a ``.png`` image of the current course. You can use it as a preview when sharing your course.

### 🌐 Loading courses from the internet

When loading courses, you can easily import them directly from the internet:

1. Select the option to open a course as you normally would do.
2. Search for the course you want to play (must be in ``.uni``or ``.unis``) and copy its URL.
3. Paste it in the **name** bar, then select **open** and wait until the course is automatically downloaded and started.

> **Note:** This will not work with courses packed in ``.zip``.

####

### Erasing / placing elements in the course

- <img alt="place" src="https://i.imgur.com/Fagzu3F.png" width="16"> **Place**
	1. Select an element in the **Course Elements** menu.
	2. In your course, **left click** to place the selected element in an empty area.
- <img alt="erase" src="https://i.imgur.com/nWj0ZJU.png" width="16"> **Erase**
	1. Hover over some element in the course.
	2. **Right click** to erase that element.

![Reproduction](https://i.imgur.com/7zcJYXb.gif)

> **Tip:** You can erase or place multiple elements by holding one of buttons. You can clear your current selection by clicking on the **eraser** <img alt="eraser" src="https://i.imgur.com/7NZwbYi.png" width="24"> icon.

### Placing items inside blocks

1.	Place an item and a block in an empty area apart from each other.
2.	Drag the item over the block by pressing and holding the **left mouse button**.
3.	Then drop the item by releasing the **left button**.

![Reproduction](https://i.imgur.com/wZNTSQr.gif)

### Accessing alternative versions of an element

1.	Select an element in the **Course Elements** menu.
2.	Press *SHIFT* or *E*.

![Reproduction](https://i.imgur.com/jTCR3su.gif)

> **Note:** Not all elements have an alternative version.

### Changing the size of semi-solid platforms

1.	Place the semi-solid element in an empty area.
2.	Hold this semi-solid by pressing and holding the **left mouse button**.
3.	Then press and hold the **right mouse button** as well.
4.	With both buttons held:
	- Press **left or right** to decrease or increase the **horizontal size**.
	- Press **up or down** to decrease or increase the **vertical size**.
5.	After changing the size, first release the **right mouse button** and then the **left button** to place the element on the area again.

![Reproduction](https://i.imgur.com/xH2QyCM.gif)

> **Tip:** You can also use the WASD keys instead of arrow keys.

##  Troubleshooting

### General solutions

The following steps can avoid/solve common problems regarding the overall functionality of the game:

+ Go to the ``.zip`` file you downloaded containing the game, right-click on it and go to ``Properties``, check the ``Unblock`` box and click on the **apply** button, extract the game again and then, if possible, run it as **administrator**. This can solve problems regarding permissions.

+ Avoid storing the game and its files in directories with special characters in their names (E.g.: ``â,Ñ,ç,&.``). If you are still having trouble when starting the game, try moving it to the main drive, usually ``C\``.

### Specific solutions

• **I can't save my course, the file does not appear.**
> For unknown reasons it is not possible to save courses in the same directory as the game, you can try saving in a different directory; it's always recommended to run the game as administrator.

• **I can't load my course, it's incomplete / totally empty.**
> The file wasn't properly generated, something may have interrupted the exporting step, usually when the game is closed during the save process or some fatal error shows up. There is no way to recover it.

• **Songs won't play.**
> Try moving the game directory to a shorter location. If it's on a different driver, try moving it to the main one (usually ``C:\``)

• **I'm having performance issues.**
> Try changing the graphics settings in the game: set **vsync** to ``ON (Alt.)`` or set **graphic processing** to ``Normal``, If the problem is with a specific level, check the size of the customization files, this may be the cause.

• **I can't change the key binding.**
> It is not possible in the beta versions, however you can use gamepads compatible with *DirectInput* or *Xinput* by enabling it on settings menu.

• **I'm using a gamepad, but the button mapping doesn't work as expected.**
> In that case I highly recommend using a third party software for mapping the controls, you can try something like [antimicro](https://github.com/AntiMicro/antimicro).

## Questions and Answers

• **Why can't I use warp pipes?**
> The current beta does not support multiples sub-areas, this will be implemented in upcoming versions, for now pipes can be used as decorations, as well as some other features that are still in beta stage.

• **Where can I share my courses with other people?**
> In the official [Discord](https://discord.me/marionetwork) server or any other place of your choice. You can also share your themes!

• **How do I create and use custom themes?**
> Scroll down and read the **Customization Guide** section.

• **How do I share my course if I use customizations?**
> Just as you would normally do, the only difference is that you must share the customizations files alongside your course file, you can do this easily by putting everything in a single ``.zip`` file.

• **Why some parts of the customizations seem to be unused?**
> Customizations are designed to be compatible with new features that will be available in upcoming versions.

• **What is the difference between the current and the previous versions?**
> Performance improvements, revamped themes and effects, support for customizations and a more stable experience in general. Version 1.2 is compatible with all courses created with previous versions. This is the latest open-beta available at the moment.

• **Will this game receive new updates?**
> 2D Universe Studio (a.k.a. UniStudio) is the upcoming version that is still under development. It is a overhaul of the entire project with tons of new features such as: New enemies and items, completely revamped graphics and soundtrack and a brand new course maker.
> **Tip:** You can find the devlog on my [Discord](https://invite.gg/ninstar) server.

• **Is the new version already playable?**
> It does not have any open beta yet, version 1.2 is the most up-to-date open beta avaiable.
> **Note:** 2D Universe Studio has no defined release date. If you are a developer, you can find the source of the project at [ninstar/UniStudio](https://github.com/ninstar/UniStudio/).

• **Is there a mobile version?** (I.e.: Android, iOS)
> Not officially, and I do not have plans on making one due to technical limitations, both UniMaker has essential functions that are limited to desktops.

• **⚠  How do I erase my score record and courses played?**
> First close UniMaker, then open you file explorer, in the address bar type: ``%localappdata%\UniMaker`` and then delete the ``settings.ini``.

# Customization Guide

## First Steps

First, you should look for a base, on ``/Courses/[Customization Example]`` folder there are 3 different custom templates that you can use:  

- **Simple** [Recommended]
- **Layers, Parallax & Particles**
- **Animations**

After choosing a template, modify any assets you want with an image editor (for sprites) and audio editor (for songs) of your choice.

Here are some recommendations that you should take into account:

1. UniMaker uses **strip-based animations**, so for all animations, each frame is next to each other in a single file.
	- If you are using Aseprite to make your sprites, you can export your animations in the correct format by going to ``File`` > ``Export Sprite Sheet`` and then changing the ``Sheet Type`` to ``Horizontal Strip``.
2.	**Don't exceed the sprite's limits**, except the background and effect layers.
3.	**You can set any size for the background**, but keep in mind that this can impact the performance for you and other people, the same applies to sprites with too many animation frames.
4.	**All sprites must have an alpha channel** (transparency), you can not use key colors to be automatically removed (E.g.: green or magenta).
5.	**All song files should be in** ``.ogg`` (*Vorbis*), this the only 
format that UniMaker's engine accepts.
	- I recommend using [Audacity](https://www.audacityteam.org/) for exporting in this format.

## Reference

Here is a list of the content of each configuration file and how to use its parameters.

### ``uni_scenery.txt``

• **Base file**
```ini
[UNI_SCENERY]
underwater = 0
color_grid = 0

sprsheet_frames = 1
sprsheet_anim = 0
bg_frames = 1
bg_anim = 0

bg_color_r = 255
bg_color_g = 255
bg_color_b = 255

bg_camfixed = 0
bg_parallax_h = 1
bg_parallax_v = 0
bg_range_h = 0
bg_range_v = 0
bg_tiled_h = 1
bg_tiled_v = 1
bg_offset_h = 0
bg_offset_v = 0
bg_scroll_h = 0
bg_scroll_v = 0

emitter_type = 0
emitter_intensity = 0
```

• **Parameters description**

**underwater** = ...
|State|Result
|-|-|
|``0``|No water/lava.
|``1``|The area is filled by water.
|``2``|The area is partially covered by water.
|``3``|The area is partially covered by lava.

**color_grid** = ...
|State|Result
|-|-
|``0``|Black, recommended for lighter backgrounds.
|``1``|White, recommended for darker backgrounds.

**sprsheet_frames** = ...  
**bg_frames** = ...
|State|Result
|-|-
|``Any value``| The amount of frames to animate.

**sprsheet_anim** = ...  
**bg_anim** = ...
|State|Result
|-|-
|``Any value``|The time interval in which the animation advance one frame (in frames).
> Since the game runs at 60 frames per second, If you set it to ``60``, it will advance 1 frame every second, the same if you set it to ``120`` to advance 1 frame every 2 seconds or ``30`` to advance 2 frames every second. The lower the faster.

**bg_color_r** = ...  
**bg_color_g** = ...  
**bg_color_b** = ...
|State|Result
|-|-
|``0`` ~ ``255``|Fill the background with a specific component color. See the image bellow:

![RGB Example](https://i.imgur.com/OjLyI06.png)

**bg_camfixed** = ...
|State|Result
|-|-|
|``0``|*Default*
|``1``|The background is fixed relatively to the camera position.

**bg_range_h** = ...  
**bg_range_v** = ...
|State|Result
|-|-|
|``0``|*Default*
|``Any value``|The strength of the background's parallax.
> It is recommended to use decimals. Example: ``1.50``.

**bg_tiled_h** = ...  
**bg_tiled_v** = ...
|State|Result
|-|-|
|``0``|The background isn't drawn in the entire area.
|``1``|*Default*

**bg_offset_h** = ...  
**bg_offset_v** = ...
|State|Result
|-|-|
|``Any value``|Initial position of the background (in pixels).
> You can use negative values as well.

**bg_scroll_h** = ...  
**bg_scroll_v** = ...
|State|Result
|-|-|
|``Any value``|Scrolling speed of the background (in pixels).
> Negative values will make it scroll to the opposite direction. You can also use decimals.

**emitter_type** = ...
|State|Result
|-|-|
|``0``|[*Default*] None.
|``1``|**Rain** emitter.
|``2``|**Snowing** emitter.
|``3``|**Sandstorm** emitter.
|``4``|**Cinder** emitter.
|``5``|**Wind** emitter.

**emitter_intensity** = ...
|State|Result
|-|-|
|``0``|*Default*
|``1``|Higher particle flow.

### ``uni_effect_X.txt``

``X`` represents the index, it can range from ``1`` to ``5``.

• **Base file**
```ini
[UNI_EFFECT]
opacity = 1.00
depth = 0
bmode = 0

frames = 1
anim = 0

camfixed = 0
parallax_h = 1
parallax_v = 0
range_h = 0
range_v = 0
tiled_h = 1
tiled_v = 1
offset_h = 0
offset_v = 0
scroll_h = 0
scroll_v = 0
```

• **Parameters description**

**opacity** = ...
|State|Result
|-|-|
|``0`` ~ ``1``|The opacity of the effect layer.
> It is recommended to use decimals. Example: ``0.50`` = 50%

**depth** = ...
|State|Result
|-|-|
|``0``| The effect layer is placed in the background.
|``1``| The effect layer is placed in the foreground.
> The file's index mentioned earlier also influences in the final depth of the effect layer, Also, each layer has its own parallax range. See the image below:

![Depths](https://i.imgur.com/5g2sTFJ.png)

**bmode** = ...
|State|Result
|-|-|
|``0``|[*Default*] **Normal** blend mode.
|``1``|**Additive** blend mode.
|``2``|**Subtractive** blend mode.
|``3``|**Max** blend mode.

The next parameters share the same properties as those listed on the right:

|Parameter				|Does the same as:
|-|-
|frames					|bg_frames
|anim					|bg_anim
|camfixed				|bg_camfixed
|parallax_h, parallax_v	|bg_parallax_h, bg_parallax_v
|range_h, range_v		|bg_range_h, bg_range_v
|tiled_h, tiled_v		|bg_tiled_h, bg_tiled_v
|offset_h, offset_v		|bg_offset_h, bg_offset_v
|scroll_h, scroll_v		|bg_scroll_h, bg_scroll_v

## Using Themes

**[1]** In the course maker interface, go to **themes menu** and then select the "**?**" option;

![Step 1](https://i.imgur.com/PnySfuA.gif)
  
**[2]** Save your course and create a folder;

![Step 2](https://i.imgur.com/akdwTCE.gif)
  
**[3]** Move the course and all customizations files into that folder;

![Step 3](https://i.imgur.com/pT6HeqJ.gif)
  
**[4]** Go back to the course maker and load the same course file once again.

![Step 4](https://i.imgur.com/wFShh0C.gif)
 
 
### Enabling effect layers

If you want to use custom effects: click on the **cat icon** to enable them, but it will only work if there is at least one ``uni_effect_X.png`` file in the course folder.

![Step 5](https://i.imgur.com/6yzh2t8.gif)

> You can also use effect layers on any built-in theme.

### Enabling custom songs on built-in themes
 
If you want to use custom songs in another theme: open the **audio menu** and then select the "**?**" option.

![Step 6](https://i.imgur.com/rpQq4GM.gif )

# Developer Guide

*This section is made specifically for developers and people who are interested in modifying the game.*

## Compiling

In order to compile you will need:

 - *GameMaker: Studio - v1.4.9999*
	1. Download the repository.
	2. Select the ``.zip`` file containing the version you want to compile.
	3. Extract the ``.zip`` file.
	4. Open the extracted ``.project.gmx`` file as a project.
	5. Go into **File** > **Create Executable**.

> **Note:** Since these projects were written with GameMaker: Studio 1.4 when importing to GameMaker Studio 2 you will probably have to manually make some adjustments in order to compile it properly, such as converting some strings to real values and vice versa.

## Importing Songs

Due to copyright reasons, none of the source codes contain songs in their package, but you can extract them from compiled releases, follow these steps:

1. Download the compiled executable.
2. Go to the ``UniMaker`` subfolder (where the executable is located) and then copy all the ``.ogg`` files.
3. Open your project in GameMaker Studio, go to ``Included Files`` folder visible in the resource tree, then import all the files that have been copied.
4. Compile the project and voilà!