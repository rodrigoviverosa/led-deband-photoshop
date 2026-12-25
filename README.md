<img src="icon.png" width="96" alt="">

# LED Deband

Free Photoshop plugin that removes the bands LED lights leave in photos taken with an electronic shutter. By **Rodrigo Viveros**, [windshaped.com](https://www.windshaped.com).

**English** | [Español](README.es.md)

### [Download LED Deband](https://github.com/rodrigoviverosa/led-deband-photoshop/raw/main/LED-Deband.ccx)

> **Early version (0.3.2).** Tested on one event shot with one camera (Sony A7 V), in Photoshop 2027 on macOS, in 8 and 16 bits. It has no Mac-only code and should also work on Windows, but that has not been tested yet.

<img src="example.jpg" width="560" alt="Three details of a photo before and after: the stripes on the stage floor, a hand and a drum are gone">

*Details of one real photo, corrected with the Strong option and no other retouching.*

## Install

1. You need Photoshop 24.4 or later and the Creative Cloud app.
2. Download the file above and double-click it.
3. Creative Cloud warns that the plugin does not come from the Adobe marketplace. Accept to install it.
4. In Photoshop, open **Plugins > LED Deband**.

To update, download the file again and install it the same way.

## What it does

LED lights flicker faster than we can see. An electronic shutter reads the sensor line by line, so each line gets a different amount of light and the photo ends up with stripes.

LED Deband finds how often the stripes repeat and removes them, keeping detail, grain and natural light. The result goes into a **new layer with a mask**, so your photo is never modified.

- Runs entirely on your computer. No internet, no account.
- Handles stripes that change across the frame, as happens when several lamps mix.
- 8 and 16-bit RGB.
- Panel in English and Spanish, with built-in instructions.

## No artificial intelligence

LED Deband **does not use artificial intelligence**. It includes no trained models, trains none, and generates no pixels. It corrects the bands with Fourier analysis, and everything happens on your computer.

## Use

1. Open the photo and the panel (**Plugins > LED Deband**).
2. Click **Remove bands**.
3. Toggle the new layer to compare. If something looks off, paint black on its mask.

**How to use**, at the top of the panel, shows these instructions inside Photoshop. The button next to it switches between English and Spanish.

| Option | When to change it |
|---|---|
| Band spacing | Detection missed, or picked the wrong pattern. Measure from one stripe to the next, in pixels. |
| Direction | Bands normally follow the long side of the frame. Change it if you cropped or rotated the photo. |
| Correction | *Careful* avoids drawing false lines on faces. *Strong* removes more. |

Correct the bands **before** straightening the photo: detection works best when they are aligned with the frame.

The plugin reads the photo as it looks on screen. To try again with other options, hide or delete the previous layer first.

## Known limits

- A wide highlight on a forehead can be mistaken for a band. *Careful* reduces this but does not always avoid it; that is what the mask is for.
- Real stripes (blinds, panels, striped clothes) can look like bands. Compare before and after.
- Very wide bands, with only one or two in the whole photo, are not detected.
- Blown-out or pure black areas cannot be recovered.

## Tell me how it went

If you try it with another camera, other lights or Windows, [open an issue](https://github.com/rodrigoviverosa/led-deband-photoshop/issues) and tell me your camera, shutter speed and Photoshop version. Do not upload client photos: issues are public.

## License

© 2026 Rodrigo Viveros. All rights reserved. Free to use in personal and professional work, including paid work. You may not sell it, modify it or publish it as your own. See the full [license](LICENSE).
