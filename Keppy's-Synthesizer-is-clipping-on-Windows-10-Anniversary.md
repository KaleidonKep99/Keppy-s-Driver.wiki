# Problem
The audio is clipping when there are a lot of notes playing at the same time.

This seems to be an issue with Windows itself, CoolSoft VirtualMIDISynth seems to be affected too.

Microsoft did some changes to WASAPI (Windows Audio Session API), which influenced the audio quality on some apps, including BASS-based ones.

## Fixes
### Fix 1
Update to Windows 10 Creators Update, or downgrade to Windows 10 RTM.
### Fix 2
1. Open the *Keppy's Synthesizer Configurator* tool.
2. Go to **Tools** > **LoudMax installation**.
3. Click **Install**.

## Is the driver *still* not working?
Please report the error here: [Keppy's Driver Issues](https://github.com/KaleidonKep99/Keppy-s-Synthesizer/issues)