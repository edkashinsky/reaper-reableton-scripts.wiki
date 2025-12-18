<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/core-bg/preview.png" alt="Global startup action" width="400"/>
</p>


# Features

This function has many useful perks that processed in real-time:

1. **Track working time on a project**. You can control how much time you spend on every particular project. It works automatically, when checkbox is enabled
2. **Automatically adjust grid to zoom**. When you change zoom level, grid adjusts to it. Also you can choose grid level like in Ableton (adaptive or fixed). For detailed control recommended to install 'ek_Adaptive grid settings' script
3. **Automatically limit zoom to size of project**. Max zoom level limits by the farthest item in the project.
4. **Automatically focus to MIDI editor when you click on an item**. When you single click on item, you see only one MIDI editor and focus on this particular item.
5. **Auto-Switch playback via selected track in Media Explorer**. If you use previewing in the "Play through the first selected track" mode in Media Explorer and want playback to follow the currently selected track.
6. **Stop preview in Media Explorer when playback started**. This option stops preview in Media Explorer, when main playback in arrange view is started
7. **Keep only one open window per docker**. Inspired by Ableton. Helps keep things organized. Supports: Mixer, Video, MIDI Editor, Media Explorer, FX Browser, Region Manager, Render Matrix, Project Bay, Loudness. \nInstall the 'ek_Toggle Docker Window' script for quick shortcut.
7. **Automatically highlight buttons**. This option highlights toolbar buttons in real-time. This applies to scripts: 'ek_Toggle preserve pitch for selected items', 'ek_Toggle trim mode for selected trackes', 'ek_Toggle monitoring fx plugin'
8. **Toggle monitoring fx slots in exclusive mode**. If you use spectrum correction plugins (such as Realphones, Sonarworks Reference 4, SoundID Reference and etc.) on Monitoring FX when using headphones, you can always see if the plugin is enabled. For using it, add script 'ek_Toggle monitoring FX on slot 1-5' to your toolbar and this button will be highlighted automatically when the plugin on monitoring FX in particular slot is enabled.
9. **Different sample rate for recording**. This option useful for sound designers, who usually uses 48kHz and forget to increase the sampling rate before recording to get better recording quality.
10. **Dark mode theme**. If you want to turn on special dark theme in night hours, you can use this feature
11. **Additional global startup action**. If you have your own action on startup, you can specified command Id and it will be executed on startup.


# Installation

1. Install [Core modules](https://github.com/edkashinsky/reaper-reableton-scripts/wiki/Installation)
2. Open **Extensions** -> **ReaPack** -> **Browse Packages** in the menu bar
3. Find and install **ek_Global startup action**
4. Enter licence or start trial for 14 days and restart the script. You can get license key on [Gumroad](https://ekscripts.gumroad.com/l/core-bg).
5. Execute script '**ek_Global startup action - settings**' in Action List and enable 'Enable global action' checkbox
6. Restart Reaper
7. Check script '**ek_Global startup action - settings**' again and enable features you need
