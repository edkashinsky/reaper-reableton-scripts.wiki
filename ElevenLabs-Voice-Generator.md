<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/ai-11-labs-voice/preview.png" alt="ElevenLabs-Voice-Generator preview" width="450"/>
</p>

# Introduction

ElevenLabs Voice Generator – a script that lets you generate voices from text prompts using the [ElevenLabs](https://elevenlabs.io) service.
The script acts as a wrapper for the ElevenLabs API, sending requests and importing the generated audio directly into REAPER.

All content generation limits are defined on the [ElevenLabs side](https://elevenlabs.io/pricing).

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/ai-11-labs-voice/image2.gif" alt="ElevenLabs-Voice-Generator preview" width="700"/>
</p>

# Installation

1. Install [Core modules](https://github.com/edkashinsky/reaper-reableton-scripts/wiki/Installation)
2. Open **Extensions** -> **ReaPack** -> **Browse Packages** in the menu bar
3. Find and install **ek_Generate voice via ElevenLabs**
4. Execute script **ek_Generate voice via ElevenLabs** in the action list
5. Enter licence or start trial for 14 days and restart the script. You can get license key on [Gumroad](https://ekscripts.gumroad.com/l/ai-11-labs-sfx).
6. To use the script, you’ll need an API key from Eleven Labs. You can obtain one at: https://elevenlabs.io/app/settings/api-keys
7. Create key and enable following access: **Text to Speech**, **Speech to Speech**, **Voice: Write**, **Models: Read**, **User: Read**

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/ai-11-labs-voice/image0.png" alt="Pitch tool preview" width="400"/>
</p>

# Features

The script has three main modes:
* **Simple Text** – Generate voice directly from a text prompt.
* **Take Text from Item Notes** – Use text from item notes as prompts, allowing multi-mode generation. Voices are written into a new take of each item.
* **Take Audio Voice from Items** – Recognize text from audio waveforms and replace it with a new take using the selected voice.

# Settings

A Voice Manager is also included. With it, you can generate a voice from a text prompt or clone one from an audio sample taken from an item.

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/ai-11-labs-voice/image1.png" alt="Pitch tool preview" width="550"/>
</p>