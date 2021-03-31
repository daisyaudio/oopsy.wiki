## MIDI Thru

If you want any MIDI received on the hardware input to be forwarded ot the hardware output, create an [in N midithru] object. (This object will also give you the raw MIDI input scaled by 1/256, just like [in N midi]). Here, `N` means any integer that is not being used for audio input, e.g. 5 on a Daisy Patch, or 3 on most other targets. 