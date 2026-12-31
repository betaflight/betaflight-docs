---
sidebar_position: 11
---

# Servos Tab

Use the **Servos** tab to set servo travel, forward receiver channels and see which inputs drive each output.

## Output Numbers

**Servo 1** is the first physical servo output. The settings, mixer rules, live bars and
[Failsafe](/docs/wiki/app/failsafe-tab) channel badges use the same numbering.
The flight controller assigns the mixer's fixed outputs first, then the gimbal pair if enabled,
then any additional servos that forward a receiver channel.

The CLI commands `servo` and `smix` use firmware indices. Check the mapping below the settings
before entering a CLI command. For example, the first two outputs have different indices on these mixers.

| Mixer | Servo 1 | Servo 2 |
| --- | --- | --- |
| Flying Wing | 3 | 4 |
| Custom Airplane | 2 | 3 |

**Unused (CLI servo 5)** means that no output currently carries firmware index 5.
You can still select a receiver channel on that row to forward it to an output.
Check the output numbers again after changing the mixer, servo tilt or channel forwarding.

## Servo Settings

![Servo endpoints, channel forwarding and live output bars](/img/betaflight_configurator_servos_tab.png)

Set **MIN** and **MAX** to the servo's endpoints and **MID** to its centre in microseconds.
Select one channel in a row to forward that receiver channel to the servo.
Clear the checkbox to stop forwarding. **Rate and direction** scales the combined mixer
contribution for that servo. A negative rate reverses it.

**Enable Live mode** sends changes to these settings to the flight controller as you edit them.
Servos can move immediately. Select **Save** to keep the changes after a restart.
Mixer rule edits take effect when you save them.

## Servo Mixer

Preset mixers such as **Flying Wing** and **Airplane** show their built-in rules for reference.
The built-in throttle servo rule is omitted. Mixers without servo rules have no rule editor.

To edit rules, select **Custom Airplane** or **Custom Tricopter** on the [Motors tab](/docs/wiki/app/motors-tab).
Both require a custom motor mix. Configure it with `mmix` in the CLI. With no motor entries,
these mixers have zero motor outputs.

### Copy a Preset

When the rule list is empty, select **Same as Airplane** or **Same as Tricopter** to start
with the matching preset. The copy button stays disabled while the list contains rules.
The copy keeps the preset's output numbers. **Same as Airplane** omits the throttle servo
rule for Servo 6. If you use a throttle servo, add a `STABILIZED_THROTTLE` rule for it.
You can edit the copied rules before you save. The motor mix stays unchanged.

### Add a Template

On **Custom Airplane**, select a template to add rules for one or two outputs.
Templates use the first free outputs from Servo 1 through Servo 6, skipping any output
that already has a rule or forwards a receiver channel. This includes unsaved forwarding
changes. You can still add a rule manually to an output that forwards a channel.

With no rules or forwarding, **Ailerons** uses Servo 1 and Servo 2.
If Servo 1 forwards AUX1 for flaps, **Ailerons** uses Servo 2 and Servo 3.
If you start with **Same as Airplane** instead, the ailerons use Servo 2 and Servo 3.

| Template | Outputs needed | Rules added | Stabilized inputs per output |
| --- | --- | --- | --- |
| Ailerons | 2 | 2 | Roll |
| Elevator | 1 | 1 | Pitch |
| Rudder | 1 | 1 | Yaw |
| Elevons | 2 | 4 | Roll and pitch |
| V-tail | 2 | 4 | Pitch and yaw |

If there are too few free outputs or the template would exceed 16 rules, the editor
explains why and leaves the list unchanged. An output is free when it has no rules
and no channel forwarding.

With no rules or forwarding, select **Elevons** to add these four rules.

![Elevons template with separate roll and pitch rules for Servo 1 and Servo 2](/img/servo-mixer-elevons.png)

The **Role** column shows the likely function of each output on both preset and custom
mixers. It updates as you edit. Removing the roll rule from Servo 1 in this example
changes its role to **Elevator**. Servo 2 remains an **Elevon**.

### Edit Individual Rules

Select **Add rule** to connect an input to an output. You can have up to 16 rules.
Rules for the same output add together. For example, an elevon can use one rule for
`STABILIZED_ROLL` and another for `STABILIZED_PITCH`.

| Field | What it controls |
| --- | --- |
| Output | The physical servo output. Unused targets are disabled. |
| Role | The app infers the role from all nonzero rules on this output. You cannot edit it directly. |
| Input | The signal to mix, such as a stabilized axis or a receiver channel. |
| Rate (%) | The strength and direction of this input. Use −100 to 100, excluding 0. A negative rate reverses just this input. |
| Speed | How quickly the input can change. Use 0 for no limit. Smaller positive values are slower. |
| Min (%) and Max (%) | The limits for this rule as percentages of servo travel. Use 0 and 100 for full travel. Min must be below Max. |
| Box | **Always** keeps the rule active. **SERVO1**, **SERVO2** and **SERVO3** enable it only while the selected mode is active. |

Set up **SERVO1** to **SERVO3** on the **Modes** tab for **Custom Airplane**. These are mode names.
Any of them can control a rule on any available servo output. Modes the flight controller does not report are disabled.

To remove a rule, select the **×** in its row. Setting the rate to zero would make the firmware stop
at that rule and ignore all later rules. Select **Save** to write your changes.
If the app cannot read the custom rules, it disables saving. Reconnect and try again.
