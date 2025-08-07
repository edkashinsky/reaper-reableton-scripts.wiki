<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/ai-11-labs-sfx/preview.png" alt="Pitch tool preview" width="550"/>
</p>

# Introduction

This script allows you to generate sounds via [Eleven Labs](https://elevenlabs.io/app/sound-effects/generate) directly from Reaper.
Simply enter a prompt describing the sound you want to create - whether it’s the crackle of fire or an alarm signal on an orbital station. The script will generate the sound and insert it directly onto the timeline.

# Installation

1. Install [Core modules](https://github.com/edkashinsky/reaper-reableton-scripts/wiki/Installation)
2. Open **Extensions** -> **ReaPack** -> **Browse Packages** in the menu bar
3. Find and install **ek_Generate SFX via ElevenLabs**
4. Execute script **ek_Generate SFX via ElevenLabs** in the action list
5. Enter licence or start trial for 14 days and restart the script. You can get license key on [Gumroad](https://ekscripts.gumroad.com/l/ai-11-labs-sfx).
6. To use the script, you’ll need an API key from Eleven Labs. You can obtain one at:
https://elevenlabs.io/app/settings/api-keys
7. Create key and enable **Sound Effects** access:

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/ai-11-labs-sfx/image0.png" alt="Pitch tool preview" width="500"/>
</p>

8. Press **Settings** in Menu tab and insert API key in the field

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/ai-11-labs-sfx/image1.png" alt="Pitch tool preview" width="500"/>
</p>

# Settings

In the form, you can specify: 
- **Amount of variations** - how many files to generate
- **Prompt influence** - how strictly the script should follow the prompt (the higher the value, the less creative freedom and the more literal the result),
- **Duration** - control the desired duration of the generated asset.
- The query field also stores a history of previous queries. You can click the button on the right or use the up/down arrow keys to navigate through the history.

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/ai-11-labs-sfx/image2.png" alt="Pitch tool preview" width="500"/>
</p>

The request limits and pricing for using the API are managed on the Eleven Labs side. This script simply uses the Eleven Labs API.

# Special thanks

Thanks to [Tyoma Makeev](https://tyoma.io) in development of Python part and [Konstantin Knerik](https://konstantinknerik.com) for the script idea and support.