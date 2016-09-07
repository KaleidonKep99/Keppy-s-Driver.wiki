This seems to be an issue with Windows itself, CoolSoft VirtualMIDISynth seems to be affected too.

Microsoft did some changes to WASAPI (Windows Audio Session API), which influenced the audio quality on some apps, including BASS-based ones.

You can fix the issue by adding LoudMax to the following folder: **"%userprofile%\Keppy's Synthesizer"**

LoudMax page: http://loudmax.blogspot.com/
*(Download both WIN32 and WIN64, if you're using a x64 OS, and extract them to the folder. If you're using a x86 OS, download the WIN32 version only, and extract it to the folder.)