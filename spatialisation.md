# Spatialisation

- [Summary](#summary)
- [Working with Unity's default spatialisation](#working-with-unitys-default-spatialisation)
- [Working with spatializer plugins](#working-with-spatializer-plugins)
    - [Spatializer Plugin Comparison](#spatializer-plugin-comparison)

## Summary

By default, Unity will not apply spatialisation to Pure Data patches running via **LibPdInstance**, only to soundfiles played via Unity's **AudioSource** Component. There are a few different solutions to this, each with their own advantages and drawbacks.

## Working with Unity's default spatialisation

Applying Unity's built-in spatialisation to our PD patches is unfortunately a little convoluted. For this method we need to use a special sound file ([included in this repository](https://github.com/LibPdIntegration/LibPdIntegration/blob/master/extras/SpatialiserFix.wav)) in our **Audio Source**, and use an **`adc~`** object in our PD patch to apply the **Audio Source** spatialisation to the output of our PD patch.

The necessary steps are:

**In Unity:**

1. Set the **Audio Source**'s **AudioClip** to our _SpatialiserFix.wav_ sound file.

![Audio Source AudioClip set to SpatialiserFix.wav](https://github.com/LibPdIntegration/LibPdIntegration/blob/master/docs/images/spatialiserfix-audioclip.png)

2. Ensure the **Audio Source** is set to **Play On Awake** and **Loop**.

![Audio Source Play On Awake and Loop set to true](https://github.com/LibPdIntegration/LibPdIntegration/blob/master/docs/images/spatialiserfix-loop.png)

3. Set **Spatial Blend** to 1(_3D_).

![Audio Source Spatial Blend slider set to 3D](https://github.com/LibPdIntegration/LibPdIntegration/blob/master/docs/images/spatialiserfix-spatialblend.png)

**In Pure Data:**

Multiply the output of your patch with the stereo input from an **`adc~`** object, like the section highlighted in blue here:

![Pure Data adc~ object output](https://github.com/LibPdIntegration/LibPdIntegration/blob/master/docs/images/spatialiserfix-adc.png)

This will effectively apply the spatialisation that Unity applies to Audio Sources by default, to the output of our PD patch. For more information, see the [LibPdIntegrationExamples](https://github.com/LibPdIntegration/LibPdIntegrationExamples) project, and particularly the comments in the [_FilteredNoise-ADC.pd_](https://github.com/LibPdIntegration/LibPdIntegrationExamples/blob/master/Assets/StreamingAssets/PdAssets/SpatialisationPatches/FilteredNoise-ADC.pd) patch.

## Working with spatializer plugins

Unity currently provides 3 Spatializer Plugins. These are designed specifically for headphone use in VR, and apply a [Head Related Transfer Function](https://en.wikipedia.org/wiki/Head-related_transfer_function) to audio sources in Unity to try and simulate the way the human ear perceives sound spatialisation cues in the real world. As such, they're perhaps not best suited to applications intended to be listened to on speakers instead of headphones. That said, they do offer a simpler setup than the alternative method described further down the page.

The same setup process is used for all 3 plugins:

1. _Edit -> Project Settings... -> Audio_.
2. Set **Spatializer Plugin** to **OculusSpatializer**.

![Unity Audio Settings: Spatializer Plugin](https://github.com/LibPdIntegration/LibPdIntegration/blob/master/docs/images/spatializerplugin.png)

Then, for each **Audio Source** in your scene, set the **Spatial Blend** slider to 1(_3D_) and toggle the **Spatialize** and **Spatialize Post Effects** options:

![Audio Source Spatial Blend slider set to 3D](https://github.com/LibPdIntegration/LibPdIntegration/blob/master/docs/images/spatialiserfix-spatialblend.png)

![Audio Source Spatialize toggles](https://github.com/LibPdIntegration/LibPdIntegration/blob/master/docs/images/spatializeposteffects.png)

### Spatializer Plugin Comparison

- **OculusSpatializer:** Seems to provide the cleanest output, but appears to attenuate the signal compared to the other options.
- **MS HRTF Spatializer:** Louder than OculusSpatializer, but colours the signal noticeably. Only works with a samplerate of [48000Hz](https://docs.microsoft.com/en-us/windows/mixed-reality/spatial-sound-in-unity).
- **ResonanceAudio:** Not working at time of writing?