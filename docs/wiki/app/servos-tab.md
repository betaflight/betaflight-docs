---
sidebar_position: 11
---

# Servos Tab

![Servos Tab](/img/betaflight_configurator_servos_tab.png)

Configure a servo to move when in response to one of your receiver's channels. Set the servo endpoints with MIN, MID
and MAX. Check the box for the channel you want to control the servo.

Direction and Rate control is a weighting which controls the direction and range of the servo movement

Enable live mode to move your servos when configurator is running

## Motor and Servo Pins

Use **Motor and Servo Pins** to choose the board pad for each output. The row names the
output you are configuring. The dropdown shows the pad, its timer and channel, and the
board's original assignment. For example, selecting **B01 (TIM3 CH4) - Servo 2** for
**Servo 1** sends Servo 1 to B01. The **Servo 2** label in the dropdown stays the same
because it describes the board default.

### Swap two outputs

1. Note the current pad on each row.
2. On the first row, select the second output's pad. The dropdown tells you which
   output will move to **None**.
3. On the second row, select the first output's original pad.
4. Check both rows and any timer warnings, then select **Save and Reboot**.
   After reconnecting, check the assignments again.

Selecting **None** removes the pin assignment. A mixer rule for that output stays in the
rule list. To undo an unsaved swap, restore both assignments, including any alternate timer.
If you only change servo settings or mixer rules, the button returns to **Save**.

### Timer choices

Each active output needs its own timer channel. A complementary channel such as CH2N
shares its channel with CH2. Servos can use an **alternate timer** when the board offers one.
Motor choices use the pad's default timer and require a default DMA option.

Keep motors and servos on separate timers. Expert mode can show choices that share a timer
on different channels. A warning identifies the other output. The app cannot detect every
DMA conflict, including some burst DShot and manual UART DMA assignments.

If the app cannot read pin assignments, you can still edit servo settings. If a pin write
fails, earlier commands may still be in memory. Power cycle the flight controller and check
the assignments before saving again.
