## Raw MIDI bytes

Raw MIDI bytes are available in the patcher by creating a `[in N midi]` or `[in N midithru]` object, where N is an unused input channel. For example, if your Daisy hardware has stereo input, use N=3. If, like the Daisy Patch, you have quad audio input, use N=5. 

The `[oopsy.midi.parse]` abstraction shows how to derive most of the common kinds of MIDI messages from this bytestream, and is likely all you need.

> If you are curious: The byte stream output by `[in 3 midi]` is scaled by 1/256 (i.e. values are normalized in 0..1), which helps protect hardware from excessively large/loud numbers due to accidental patching. Therefore, to recover the MIDI bytes, multiply the signal with `[* 256]`. Also, since MIDI bytes are less frequent than audio sample frames, the empty frames between bytes are filled with negative numbers. That is, you can filter valid bytes only using `[>= 0]`. 

