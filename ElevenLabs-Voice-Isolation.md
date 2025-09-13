<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/ai-11-labs-isolation/preview.png" alt="Voice isolation" width="450"/>
</p>

# Introduction

A simple script that removes background noise from voice recordings using the [ElevenLabs](https://elevenlabs.io/voice-isolator) service.

# Installation

1. Install [Core modules](https://github.com/edkashinsky/reaper-reableton-scripts/wiki/Installation)
2. Open **Extensions** -> **ReaPack** -> **Browse Packages** in the menu bar
3. Find and install **ek_Isolate audio via ElevenLabs**
4. Execute script **ek_Isolate audio via ElevenLabs** in the action list
5. Enter licence or start trial for 14 days and restart the script. You can get license key on [Gumroad](https://ekscripts.gumroad.com/l/ai-11-labs-isolation).
6. To use the script, you’ll need an API key from Eleven Labs. You can obtain one at:
https://elevenlabs.io/app/settings/api-keys
1. Create key and enable following access: **Audio Isolation**, **User: Read**

<p align="center">
    <img src="https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/ai-11-labs-isolation/image0.png" alt="Voice isolation" width="500"/>
</p>


# Workflow

The script is very straightforward — just select the items you want to clean from background noise and run the script.

![Preview](https://raw.githubusercontent.com/wiki/edkashinsky/reaper-reableton-scripts/images/ai-11-labs-isolation/image1.gif)

# Settings

You can open the settings window by hovering over the transport bar and running the script.

The script includes a settings popup where you can configure the following options:

* **API Key** – your key for accessing the service API.
* **Quota Warning** – an extra safeguard against overly large requests. If any of your selected items exceeds the duration specified in this setting, the script will warn you about the large request to the API. Zero means no warning.

Additionally, the script allows you to check your subscription balance directly from REAPER. Simply click **Check Balance**.
