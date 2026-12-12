# HeSuVi Dolby Atmos, DTS Headphone:X and DTS:X Ultra HRIR Profiles

Updated HRIR files for **Dolby Atmos**, **DTS Headphone:X** and **DTS:X Ultra** (now called **DTS Virtual:X**) for use with [HeSuVi](https://sourceforge.net/projects/hesuvi/).

## Credits

These HeSuVi profiles were created by [/u/ZeroUmbra595](https://www.reddit.com/user/ZeroUmbra595/) and originally shared on Reddit: [Updated Dolby Atmos, DTS Headphone:X and DTS:X files for HeSuVi](https://www.reddit.com/r/EqualizerAPO/comments/1jl11ag/updated_dolby_atmos_dts_headphone_x_and_dts_x/). All credit for recording and producing the HRIR files goes to the original author. Credit also goes to **Zares_**, who pointed out the left/right channel offset in the DTS files that led to the "fixed" centered versions.

This is not the original author's repository. It hosts the profiles directly so they remain available if external download links go offline. Two versions are provided:

| Version | For | Description |
|---|---|---|
| **Updated HeSuVi Profiles v3.4** | Original EqualizerAPO | The original profiles, unmodified. |
| **Updated HeSuVi Profiles v3.5** | EqualizerAPO-XT | Same profiles, with profile shortcuts formatted to point to the new HeSuVi install location in the EqualizerAPO-XT config folder. |

EqualizerAPO-XT also supports the LoudMax 1.47 VST3 plugin.

## About the Profiles

According to the original author, some of the DTS and Atmos HRIR files bundled with HeSuVi are outdated. The author recorded new ones as an alternative, since on Windows 11 the Atmos and DTS apps stopped working in games for them.

The files were recorded with a Sound BlasterX G6 sound card, following the [HeSuVi tutorial for recording impulse responses digitally](https://sourceforge.net/p/hesuvi/wiki/How-To%20Record%20Impulse%20Responses%20Digitally/). The goal was to make everything as close to 1:1 with the original apps as possible.

## Download

Both versions are hosted on this repository's [Releases](https://github.com/SanguShellz/HeSuVi_Profiles/releases) page, so no external file hosting is required:

- [**Updated HeSuVi Profiles v3.5**](https://github.com/SanguShellz/HeSuVi_Profiles/releases/tag/v3.5) (EqualizerAPO-XT)
- [**Updated HeSuVi Profiles v3.4**](https://github.com/SanguShellz/HeSuVi_Profiles/releases/tag/v3.4) (original EqualizerAPO)
- **Processed 7.1 Audio Tests** (recorded from the original apps, for A/B comparison): included with the v3.4 release.

> **Tip:** Disable HeSuVi before listening to the processed 7.1 tests.

## What's Included

- All **Dolby Atmos for Headphones** settings, with no EQ (all presets from version 3.14.16, even those that use dynamic processing)
- **DTS Headphone:X** Balanced and Spacious modes, with no EQ (all default presets)
- **DTS:X Ultra** (now called DTS Virtual:X for speakers)
- The [LoudMax plugin](https://loudmax.blogspot.com/)
- Per-file volume adjustment settings, which can be modified to taste
- DTS profiles with "Dolby Volume" that keep the original channel setup of the DTS app (these are very low in volume, as in the original app)
- "Fixed" centered DTS files, for cases where the left/right channels sound off
- 48 kHz and 44.1 kHz HRIR files

> DTS Sound Unbound includes a list of various headphones. Requests for a specific DTS headphone EQ can be made in the comments of the [original Reddit post](https://www.reddit.com/r/EqualizerAPO/comments/1jl11ag/updated_dolby_atmos_dts_headphone_x_and_dts_x/).

## Installation

### Option A: EqualizerAPO-XT (Updated HeSuVi Profiles v3.5)

1. Download [**Updated HeSuVi Profiles v3.5**](https://github.com/SanguShellz/HeSuVi_Profiles/releases/tag/v3.5) and extract it.
2. Uninstall Peace Equalizer if installed.
3. Uninstall older versions of EqualizerAPO.
4. Install EqualizerAPO-XT.
5. Install Peace Equalizer.
6. Install HeSuVi (it will install to the EqualizerAPO-XT location).
7. Copy the `HeSuVi` folder into the following location, overwriting what's there:

   ```
   %LOCALAPPDATA%\EqualizerAPO-XT\config\
   ```

8. Select the profile in HeSuVi. Click the profile 2-3 times, as there is a known bug where volume settings sometimes aren't loaded properly.

### Option B: Original EqualizerAPO (Updated HeSuVi Profiles v3.4)

1. Download [**Updated HeSuVi Profiles v3.4**](https://github.com/SanguShellz/HeSuVi_Profiles/releases/tag/v3.4) and extract it.
2. Place everything in the HeSuVi profile folder:

   ```
   C:\Program Files\EqualizerAPO\config\HeSuVi\profile
   ```

3. Select the profile in HeSuVi. Click the profile 2-3 times, as there is a known bug where volume settings sometimes aren't loaded properly.

> **Tip:** In HeSuVi, check the **Stereo** and **5.1** boxes under *Upmix Content* for best results.

## LoudMax Setup

[LoudMax](https://loudmax.blogspot.com/) is included to prevent audio clipping, even if peak gain shows red. The plugin's official site is [loudmax.blogspot.com](https://loudmax.blogspot.com/).

- Set **Out** to **-0.5 dB** in LoudMax.
- The HeSuVi settings must be used with the LoudMax plugin loaded in EqualizerAPO at -0.5 dB on "Out".

### EqualizerAPO-XT: LoudMax VST3 configuration

EqualizerAPO-XT supports LoudMax 1.47 VST3. Add the following line to `Config.txt`, replacing `Your-PC-Name-Here` with your Windows username:

```
VSTPlugin: Library "C:\Users\Your-PC-Name-Here\AppData\Local\EqualizerAPO-XT\config\VSTPlugins\LoudMax.vst3" Thresh 1 Output 0.983333 "Fader Link" 0 "ISP Detection" 0 "Large GUI" 1
```

## Important Note: Peak Gain

When using a custom EQ (or none) in PeaceAPO or EqualizerAPO, make sure the **Peak Gain** (with HeSuVi disabled and LoudMax enabled) stays **below -0.5 dB or -1.0 dB**. After that, re-enable LoudMax and HeSuVi. Doing this via PeaceAPO is recommended.

This avoids a bit of distortion when using the Dolby Atmos Movie preset or the Dolby Volume presets of DTS, in case the volume reaches high levels in a game, music, movie, etc.

## Recording Method

The recording method followed the tutorial above, using all the exact same samples. In the latest versions, Linear view was used instead of zooming all the way in using dB view. Nothing is trimmed: the files are exactly as recorded, intended to make the HRIRs as close to 1:1 with the apps as possible.

## Changelog

See [CHANGELOG.md](https://github.com/SanguShellz/HeSuVi_Profiles/blob/main/CHANGELOG.md) for version history.

## Support

If you like these files, please support the original apps (Dolby Atmos and DTS) if you can.
