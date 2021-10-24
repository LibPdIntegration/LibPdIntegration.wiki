# Multi-Channel Audio Output

LibPdIntegration supports all of [Unity's supported speaker modes](https://docs.unity3d.com/ScriptReference/AudioSpeakerMode.html), with some caveats. This page explains how to output to 5.1 or 7.1 etc. and flags up a few issues you may run into.

- [Working with different speaker modes](#working-with-different-speaker-modes)
- [What happens if the soundcard doesn't support the selected speaker mode?](#what-happens-if-the-soundcard-doesnt-support-the-selected-speaker-mode)
- [Changing the speaker mode programmatically](#changing-the-speaker-mode-programmatically)
- [Prologic](#prologic)

## Working with different speaker modes

You can set your project's default speaker mode from **Edit→Project Settings→Audio** in Unity. Unity offers the following options:

- Mono
- Stereo
- Quad
- Surround
- Surround 5.1
- Surround 7.1
- Prologic DTS

(see [Unity's documentation](https://docs.unity3d.com/ScriptReference/AudioSpeakerMode.html) for more details)

LibPdIntegration will automatically work with the selected speaker mode. This means for instance that if your speaker mode is 5.1, LibPdIntegration will give your patches access to 6 channels of audio I/O. These can be accessed in your patches using the usual **`adc~`** and **`dac~`** objects (to access all 6 channels you would create them as **`adc~ 1 2 3 4 5 6`** and **`dac~ 1 2 3 4 5 6`**).

## What happens if the soundcard doesn't support the selected speaker mode?
While you can select any of the above speaker modes in the Unity editor/code, there's no guarantee the current soundcard will support them. If you've requested more output channels than your soundcard supports, LibPdIntegration will choose the next option down that your soundcard **does** support (i.e. if you request a **5.1** output but your soundcard only supports **stereo**, LibPdIntegration will operate in stereo). In this situation LibPdIntegration will output a warning to the console.

## Changing the speaker mode programmatically
It's worth noting that you can change Unity's speaker mode in code, using [AudioSettings.Reset](https://docs.unity3d.com/ScriptReference/AudioSettings.Reset.html). If you do this **you will need to destroy and re-create any LibPdInstances that are already loaded**. This is to ensure that those LibPdInstances get updated with the new channel format, as there is no way to change the channel format for libpd while it is running.

## Prologic
From my understanding of Dolby Prologic and Unity's implementation of it, it's not possible to apply the [SpatialiserFix method of Pd patch spatialisation](https://github.com/LibPdIntegration/LibPdIntegration/wiki/spatialisation#working-with-unitys-default-spatialisation) if you've selected the Prologic speaker mode. This is because Dolby prologic encodes 5.1 or 7.1 spatial information into a 2-channel format using special matrix operations, and I believe Unity applies those operations to the output of AudioSource before we get that audio data.

It may be possible to decode the spatially encoded data in Pd (and then re-encode it before returning it to Unity), but that's a bit beyond my capabilities.