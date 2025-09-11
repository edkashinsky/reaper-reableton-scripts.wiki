Generate voice via ElevenLabs – a script that lets you generate voices from text prompts using the [ElevenLabs](https://elevenlabs.io) service.
The script acts as a wrapper for the ElevenLabs API, sending requests and importing the generated audio directly into REAPER.

To use it, you’ll need to [create an API key](https://elevenlabs.io/app/developers/api-keys).
All content generation limits are defined on [the ElevenLabs side](https://elevenlabs.io/pricing).

The script has three main modes:
* **Simple Text** – Generate voice directly from a text prompt.
* **Take Text from Item Notes** – Use text from item notes as prompts, allowing multi-mode generation. Voices are written into a new take of each item.
* * **Take Audio Voice from Items** – Recognize text from audio waveforms and replace it with a new take using the selected voice.