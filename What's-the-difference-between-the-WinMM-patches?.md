## ReactOS WinMM patch
It completely bypasses the Windows Multimedia API, and rather uses a custom built DLL from the ReactOS project, thus making performance better. It's faster than Windows Multimedia, and supports other MIDI drivers/synthesizers too.
<br />
*It does not support MIDI Input and kernel-mode devices.*

## KSDirect API WinMM patch
Same thing as the ReactOS WinMM patch, but it only supports Keppy's Synthesizer. It's the fastest patch available.
<br />
*It does not support MIDI Input and kernel-mode devices.*

## Windows Multimedia Wrapper patch
A custom built DLL made by [Keppy](https://github.com/KaleidonKep99), which directly interfaces with the Windows Multimedia API in Windows. It performs slightly better than the stock Windows Multimedia API, but worse than the KSDirect API-based patch. It's useful for people who want to get rid of the output latency caused by Windows Multimedia by directly interfacing with Keppy's Synthesizer, without losing the ability to use MIDI Input devices.
<br />
*It does support MIDI Input and kernel-mode devices.*