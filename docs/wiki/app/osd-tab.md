---
sidebar_position: 14
---

# OSD Tab

Betaflight OSD allows the pilot to view in-flight information and telemetry data overlaid onto their FPV camera feed.
This is where you can configure the OSD elements and their layout, as well as the alarms and warnings which will be
displayed.

![OSD Tab](/img/betaflight_configurator_osd_tab.png)

OSD requires a supported device. Supported devices include the onboard MAX7456 featured in many flight controllers, the
FrSky OSD board and digital VTXs which support the MSP Displayport protocol.

OSD elements enabled by toggling the checkbox next to the element. Elements can then be moved by dragging them around
the Preview pane, changes are reflected in real-time and viewable via the VTX and goggles. Three profiles are available
and can be swapped to provide different elements and layouts.

## Active OSD profiles

Selects the OSD profile which will be overlaid on the camera data.

## Text alignment

Use the **…** menu next to a text element to select its **Text anchor**. For example, select **Keep the right edge fixed** for
altitude and drag it to the right edge. When the altitude changes from 9.5 m to 123.5 m, the unit stays in
the same column. The icon and digits move to the left.

| Anchor | Value | What stays at the selected column |
| ------ | ----- | --------------------------------- |
| Left (default) | 0 | The first character |
| Center | 1 | The middle character. For an even width, the right of the two middle characters |
| Right | 2 | The last character |

Betaflight counts the icon and unit as part of the text. It aligns each row separately and moves centered or
right-aligned text back onto the screen if necessary. All OSD profiles share the position and alignment of an
element. Each profile has its own visibility setting.

For live readings that can gain and lose digits, the OSD keeps the widest value it has shown since arming.
For example, when RSSI changes from `-100` to `-99` dBm and back, the OSD puts one space between the
signal icon and `-99`. The icon and the last digit stay in their columns. A wider value can still expand
the field. Peak padding applies with every anchor, including the default Left.
The OSD tracks each motor separately and starts over when you arm again. Padding never consumes
cells needed by the current value. The renderer can still truncate a value that exceeds the display width.
Padding can expand into nearby columns, so leave a gap before an element that must not overlap.
The app preview shows sample values, not the history of a flight.

Alignment does not apply to graphics such as the artificial horizon, stick overlays and camera frame. It also
does not apply to `OSD_SYS_*` elements such as VTX temperature and bitrate. The goggles draw those elements.

On a Pico framebuffer OSD, **Left** keeps the native altitude ladder and compass bar. **Center** and **Right**
use the text versions of those instruments so that the preview and the display use the same anchor.

### CLI and presets

Enter `osd_align` to list the available names and their current alignment. Use the name of the element's
position setting to change its alignment. For custom messages, use `osd_custom_msg1` to `osd_custom_msg4`.
The command does not change the stored position.

```text
osd_align osd_altitude_pos RIGHT
osd_align osd_home_dist_pos CENTER
save
```

Use `LEFT` to restore the default. `diff` and `dump` use element names so you can copy commands between
builds that include those elements.

The app reads and writes `osd_alignments` as eight unsigned 32-bit words. Element `N` uses two bits in
word `floor(N / 16)`, starting at bit `2 * (N % 16)`. Element, word and bit numbers start at zero.
The values are in the table above. Value `3` is reserved. **Only copy the packed setting between builds
with the same options.** Optional elements change the numbering. Use `osd_align` in presets instead.

## Video Format

- **Auto** - attempts to guess the appropriate output type

- **PAL** - Uses a 30 columns x 16 row grid of OSD elements. If the MAX7456 chip is used then this must match the
  camera signal

- **NTSC** - Uses a 30 columns x 13 row grid of OSD elements. If the MAX7456 chip is used then this must match the
  camera signal

- **HD** - Used by Digital VTXs which accept OSD commands via MSP Displayport

:::info

HD OSD defaults to a 53 column x 20 row grid of
OSD elements. When the VTX is online BetaFlight will query via MSP Displayport to determine the optimum grid size and
may update the grid to match what is supported by the digital VTX system

:::

## Units

Set the system of Units to use when rendering OSD data.

| System   | Speed               | Distance   | Temperature |
| -------- | ------------------- | ---------- | ----------- |
| Metric   | Kilometers per hour | Kilometers | Celsius     |
| Imperial | Miles per hour      | Miles      | Fahrenheit  |
| British  | Miles per hour      | Kilometers | Celsius     |

## Timers

Three timer alarms are available to show and OSD alarm when one of the selected timer Sources reaches the Alarm value.

## Alarms

Show an OSD alarm when one of the values reaches the number input here.

## Warnings

The OSD Warnings element can show error conditions from a number of different sources. If the pilot wishes they can
disable some of these warnings.

## Post Flight Statistics

When the craft disarms the OSD will show a post-flight screen including the statistics selected here

## Font Manager

When using a MAX7456 chip the font glyphs are uploaded from the Font Manager

![OSD Font Manager](/img/betaflight_configurator_font_manager.png)

### Font Presets

This can be used to select different font styles with heavier or lighter lettering and different styles. Use Upload
Font to save changes

### Boot Logo

A custom boot logo can be uploaded. The image must be 288x72 pixels, and green/white/black. Green areas are rendered as
transparent. Use Upload Font to save changes

### Upload Font

Font upload may be required when upgrading from older versions of Betaflight as font symbols have been added and
changed over time. In particular if your crosshair looks wrong or if your display appears garbled or using incorrect
characters you should try uploading the font again.

For more information about OSD profiles and switching between them, see the [OSD Profiles guide](/docs/wiki/guides/current/OSD-Profiles).
