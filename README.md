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
- The [LoudMax plugin](https://loudmax.blogspot.com/), in the `VSTPlugins` folder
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
7. Copy both the `HeSuVi` and `VSTPlugins` folders into the following location, overwriting everything that's there:

   ```
   %LOCALAPPDATA%\EqualizerAPO-XT\config\
   ```

8. Add the LoudMax plugin (see [LoudMax Setup](#loudmax-setup)).
9. Select the profile in HeSuVi. Click the profile 2-3 times, as there is a known bug where volume settings sometimes aren't loaded properly.

### Option B: Original EqualizerAPO (Updated HeSuVi Profiles v3.4)

1. Download [**Updated HeSuVi Profiles v3.4**](https://github.com/SanguShellz/HeSuVi_Profiles/releases/tag/v3.4) and extract it.
2. Copy both the `HeSuVi` and `VSTPlugins` folders into the following location, overwriting everything that's there:

   ```
   C:\Program Files\EqualizerAPO\config\
   ```

3. Add the LoudMax plugin (see [LoudMax Setup](#loudmax-setup)).
4. Select the profile in HeSuVi. Click the profile 2-3 times, as there is a known bug where volume settings sometimes aren't loaded properly.

> **Tip:** In HeSuVi, check the **Stereo** and **5.1** boxes under *Upmix Content* for best results.

## LoudMax Setup

[LoudMax](https://loudmax.blogspot.com/) is included in the `VSTPlugins` folder to prevent audio clipping, even if peak gain shows red. The HeSuVi settings must be used with LoudMax loaded and **Out** set to **-0.5 dB**.

Add it using **one** of the two methods below.

| | EqualizerAPO-XT (3.5) | EqualizerAPO (3.4) |
|---|---|---|
| Editor | `%LOCALAPPDATA%\EqualizerAPO-XT-x64-avx2\current\Editor.exe` | `C:\Program Files\EqualizerAPO\Editor.exe` |
| Config file | `%LOCALAPPDATA%\EqualizerAPO-XT\config\config.txt` | `C:\Program Files\EqualizerAPO\config\config.txt` |
| Plugin file | `LoudMax.vst3` | `LoudMax64.dll` |

### Using the Editor

1. Open the Editor for your version.
2. Add a **VST plugin** and select your plugin file from the `VSTPlugins` folder.
3. Open the plugin panel, set **Out** to **-0.5 dB**, and save.

### Manual Configuration

1. Open the config file for your version.
2. In the `VSTPlugins` folder, right-click your plugin file and select **Copy as path**. On Windows 10, hold **Shift** while right-clicking. The full path is required.
3. Add the following line to `config.txt`:

   ```
   VSTPlugin: Library "add-path-here" Thresh 1 Output 0.983333 "Fader Link" 0 "ISP Detection" 0 "Large GUI" 1
   ```

4. Replace `"add-path-here"`, **including the quotes**, with the copied path (the copied path already has its own quotes).
5. Save the file. Editing files under `Program Files` may require administrator permission.

`Output 0.983333` sets **Out** to -0.5 dB.

## Important Note: Peak Gain

When using a custom EQ (or none) in PeaceAPO or EqualizerAPO, make sure the **Peak Gain** (with HeSuVi disabled and LoudMax enabled) stays **below -0.5 dB or -1.0 dB**. After that, re-enable LoudMax and HeSuVi. Doing this via PeaceAPO is recommended.

This avoids a bit of distortion when using the Dolby Atmos Movie preset or the Dolby Volume presets of DTS, in case the volume reaches high levels in a game, music, movie, etc.

## Recording Method

The recording method followed the tutorial above, using all the exact same samples. In the latest versions, Linear view was used instead of zooming all the way in using dB view. Nothing is trimmed: the files are exactly as recorded, intended to make the HRIRs as close to 1:1 with the apps as possible.

## Changelog

See [CHANGELOG.md](https://github.com/SanguShellz/HeSuVi_Profiles/blob/main/CHANGELOG.md) for version history.

## Support

If you like these files, please support the original apps (Dolby Atmos and DTS) if you can.
