![Preview](https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/rrm-filler/preview.png)

# Introduction

Region Render Matrix Filler significantly speeds up the process of filling the Render Matrix in REAPER, especially in projects with a large number of regions. It’s particularly useful for tasks like layer-based sound rendering, gameplay VO synced to video, voiceover exports, and other scenarios where batch rendering is needed.

![Preview](https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/rrm-filler/image0.gif)

# Features

- Automatic track assignment in the Render Matrix based on settings
- Optional automatic channel count detection based on region name
- Region and track preview with navigation
- Manual override of track assignment for individual regions
- Ability to rename regions or tracks

# Installation

1. Install [Core modules](https://github.com/edkashinsky/reaper-reableton-scripts/wiki/Installation)
2. Open **Extensions** -> **ReaPack** -> **Browse Packages** in the menu bar
3. Find and install **ek_Region Render Matrix Filler**
4. Execute script **ek_Region Render Matrix Filler** in the action list
5. Enter licence or start trial for 14 days and restart the script. You can buy license key [here](https://ekscripts.gumroad.com/l/rrm-filler)


# Main settings

<img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/rrm-filler/image1.png" width="500"/>


## Base track for region

In order for the script to automatically assign a track to a region, it first needs to determine the base track. This is based on the items within the region and can be determined using one of the following methods:


### Track of first item in region

The script will select the track that contains the item starting exactly at the beginning of the region.

<img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/rrm-filler/image2.png" width="500"/>

### Track of last item in region 

Selects the track that contains the item ending exactly at the end of the region.

<img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/rrm-filler/image3.png" width="500"/>

### Group track of first and last items in region

Selects the track(s) that contain the items marking the start and end of the region.

<img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/rrm-filler/image4.png" width="500"/>

### Group track of all items in region 

Selects the tracks that contain all items located within the region

<img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/rrm-filler/image5.png" width="500"/>

### Per-item track 

Similar to the previous mode, but each track containing an item within the region will be used individually for rendering. Useful in cases where each track within the region needs to be rendered separately.


> ⚠️ **Note:** *For all modes except Per-item track, the script looks for a single common track in the track hierarchy. If no suitable track is found, the master track is used as the fallback.*
>
> <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/rrm-filler/image6.png" width="500"/>

## Hierarchy offset

The next important setting is the track **hierarchy offset**.

Instead of selecting the track that directly contains the items (as defined by the previous setting), you can move up the track hierarchy — for example, selecting the first parent track by setting the offset value to 1.

> ⚠️ **Note:** *If the offset is set to -1, it always means the master track will be selected.*

<img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/rrm-filler/image7.png" width="500"/>

## Start from top parent track

You can also invert the track hierarchy search. If this option is enabled, the selected track will be the topmost parent of the base track.

When using a hierarchy offset with this option enabled, the selection will move down the hierarchy instead of up.

## Channels settings

You can also control the number of channels assigned to a region.

To do this, press "Settings" in the menu bar and specify a specific suffix, prefix, or postfix in the region name — which you can customize to your needs.

<img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/rrm-filler/image8.png" width="500"/>

Here is example:

<img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/rrm-filler/image11.png" width="500"/>

# Overrides

Each track assigned to a region can be manually overridden. To do this, click the small button in the corresponding row of the preview table.
The menu that appears will list only the tracks that contain at least one item within the selected region.
You can also use this menu to rename the region or the track or to cancel overrided track.

<img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/rrm-filler/image9.png" width="500"/>

Here is example:

![Preview](https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/rrm-filler/image12.gif)

# Navigation

You can also navigate between tracks and regions by clicking on them in the preview table

![Preview](https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/rrm-filler/image10.gif)