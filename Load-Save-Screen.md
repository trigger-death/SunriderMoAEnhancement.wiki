The Load and Save screen are improvements of the Liberation Day screens.

## Features

* Screens now show 12 saves per page, with much larger images, making saves easier to pick out. (This will only scale older saves, so they will look blurry).
* Load and Save screens are now separate entities so it shouldn't be difficult to distinguish them.
* Screens are draggable.

## Improvements

* First, the screen has been paginated so that it will remember your spot when opening the window. No more having to scroll to where your last save was.
* Second, although minor, the .DEFAULT, .AUTO, and .QUICK buttons how highlight in red when selected just like in the Liberation Day Preferences screen. It's surprising they didn't already do that for these screens.
* The third, and nicest improvement is that the save screenshots are now sized to cover the entire save slot instead of just a portion of it, to compensate for the lack of text room, a black gradient is shown at the top to make the slot name more visible.
* A file screenshot is now taken before opening the save menu so that the latest scene is shown in the thumbnail. (Liberation Day sort of messed that up.)

<p align="center"><i>Click to enlarge</i><br/>
<a href="https://i.imgur.com/HKT8xQ0.png"><img src="https://i.imgur.com/9iErKyI.png"></a></p>

## Current Bugs

* Because this window changes the save screenshot thumbnail size, all future thumbnails will be larger than the original Mask of Arcadius' UI intended. In MoA, the Save/Load thumnails do not have a size applied to them, so larger thumbnails will graciously screw up the entire window and make it unusable. The **eui_restore.rpy** mod, *specifically eui_restore_save_load_thumb.rpy*, fixes this issue by overwriting the load and saves screens and only changing it so thumbnails are sized to what was originally intended. 