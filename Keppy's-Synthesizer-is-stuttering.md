# Problem
Keppy's Synthesizer makes the audio stutter, how can I fix this?

## Fix
### For XAudio users:
1. Check if the samples per frame rate is set to 100. You can do that by going in *Advanced settings > Change the maximum samples per frame*.
2. Check if the buffer size fits with the sound card you're currently using. You can check the buffer size value list by going in *Help > Guides > What's the best setting for the buffer?*
3. Switch to WASAPI.
### For DirectSound users:
1. Try updating your DirectX files through the *DirectX Web Installer*. (You can trigger that by reinstalling Keppy's Synthesizer)
2. Try increasing the buffer size to 30 or 50.
3. Switch to WASAPI.
### For WASAPI users:
1. Try using a different audio device. You can switch between devices from Keppy's Synthesizer itself, by opening the configurator, and by going in the **Settings tab** > **Advanced audio settings** > **Change default audio output**.
2. If you've chosen to get **exclusive access** to the device, try disabling it, or try increasing the buffer.
3. Switch to XAudio2.
### For ASIO users:
1. Try using a different ASIO driver. **(Install the demo of FL Studio from there, Image-Line FL Studio. Its driver, FL Studio ASIO, is the most compatible.)
2. Increase the buffer size in the configurator, or in the ASIO driver's settings program.
3. Switch to WASAPI.

## Is the driver *still* not working?
Please report the error here: [Issues](https://github.com/KaleidonKep99/Keppy-s-Synthesizer/issues)