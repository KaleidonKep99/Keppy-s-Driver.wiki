# Problem
Keppy's Synthesizer makes the audio stutter, how can I fix this?

## Fix
For XAudio users:

1. Check if the sample per rate value is set to 100. You can do that by going in *Advanced settings > Change the maximum samples per frame*.
2. Check if the buffer size fits with the sound card you're currently using. You can check the buffer size value list by going in *Help > Guides > What's the best setting for the buffer?*

For DirectSound users:

1. Try using the alternative buffer system. You can enable that by going into the *Settings* tab, and by checking *Alternative buffer system*. (Be sure to use a value higher than 20)
2. Try updating your DirectX files through the *DirectX Web Installer*. (You can trigger that by reinstalling Keppy's Driver)

### Is the driver *still* not working?
Please report the error here: [Keppy's SynthesizerIssues] (https://github.com/KaleidonKep99/Keppy-s-Synthesizer/issues)