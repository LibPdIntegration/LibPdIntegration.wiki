# Spatialisation

- [Summary](#summary)
- [Working with Unity's default spatialisation](#working-with-unitys-default-spatialisation)
- [Working with spatializer plugins](#working-with-spatializer-plugins)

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

Alternatively you can work with a custom spatialisation framework, using a Spatializer Plugin. Spatializer Plugins make implementation a bit simpler, but they do require you to import a spatialisation framework into your project. The following example uses [Steam Audio](https://valvesoftware.github.io/steam-audio/), but the steps are identical regardless of which framework you use.

It should be noted that Spatializer Plugins are almost always intended for VR (i.e. headphone) use. So this approach may not make sense if you're building a project intended for speaker output.

1. _Edit -> Project Settings... -> Audio_.
2. Set **Spatializer Plugin** to **Steam Audio Spatializer** (or, whatever plugin you're using).

![Unity Audio Settings: Spatializer Plugin](https://github.com/LibPdIntegration/LibPdIntegration/blob/master/docs/images/spatializerplugin.png)

Then, for each **Audio Source** in your scene, set the **Spatial Blend** slider to 1(_3D_) and toggle the **Spatialize** and **Spatialize Post Effects** options:

![Audio Source Spatial Blend slider set to 3D](https://github.com/LibPdIntegration/LibPdIntegration/blob/master/docs/images/spatialiserfix-spatialblend.png)

![Audio Source Spatialize toggles](https://github.com/LibPdIntegration/LibPdIntegration/blob/master/docs/images/spatializeposteffects.png)

Other Spatializer Plugins:

- [Resonance Audio](https://resonance-audio.github.io/resonance-audio/)
- [Oculus Audio](https://developer.oculus.com/audio/)