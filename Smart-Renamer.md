<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/smart-renamer/preview.png" alt="Smart Renamer preview" width="400"/>
</p>

# Introduction

This script allows for convenient context-aware renaming of objects in REAPER. It also offers advanced features for batch renaming using simple rules. As a bonus, it lets you change the color of selected elements.

# Features
* Renaming of items, tracks, regions, and markers based on the selected context
* Changing object colors, with the option to create and manage a custom color palette
* Advanced batch renaming tools, such as Replace Text, Add text as suffix/prefix, and Format
* Context-aware wildcards that are easy to use and adapt to your current selection

# Installation

1. Install [Core modules](https://github.com/edkashinsky/reaper-reableton-scripts/wiki/Installation)
2. Open **Extensions** -> **ReaPack** -> **Browse Packages** in the menu bar
3. Find and install **ek_Smart renaming depending on focus**
4. Execute script **ek_Smart renaming depending on focus** in the action list
5. Enter licence or start trial for 14 days and restart the script. You can get license key on [Gumroad](https://ekscripts.gumroad.com/l/smart-renamer).
   
# Main workflow

While working on the project, you can select various objects such as tracks, items, markers, and regions—either individually or multiple at once. The script will take the current context into account and highlight the selected element in real time.

It’s also worth mentioning that you can select multiple regions or markers at the same time. To do this, open the Region Manager and choose the ones you need. The script will adapt to your selection accordingly.

![Preview](https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/smart-renamer/image0.gif)

# Color picking

You can color all elements as needed. For greater convenience, the script allows you to add your own custom color palette.

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/smart-renamer/image1.gif" alt="Smart Renamer preview" width="450"/>
</p>

# Advanced workflow

To simplify renaming a large number of elements, the script includes several special modes:

### Text Replacement
This mode allows you to replace a specified substring with the desired text. Both the search and replacement fields store a history of entered values, which is useful for repetitive actions. There’s also a case-insensitive search option. Each mode offers the ability to trim leading and trailing spaces from the final name.

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/smart-renamer/image2.png" alt="Smart Renamer preview" width="450"/>
</p>

### Text Addition
Allows you to add text either at the beginning or at the end of the element name.

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/smart-renamer/image3.png" alt="Smart Renamer preview" width="450"/>
</p>

### Format Mode
Provides the ability to insert a special incremental counter, which is useful for naming similar variations or voiceover takes. The possibilities are limited only by your imagination.

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/smart-renamer/image4.png" alt="Smart Renamer preview" width="450"/>
</p>

# Wildcards

Sometimes you may need to take the name from another element—for example, using the item or track name for a region. To quickly rename a large number of elements, the script includes a wildcard system. It takes the current context into account, and by pressing the W button, you can choose any element to include in the name.

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/smart-renamer/image5.png" alt="Smart Renamer preview" width="450"/>
</p>