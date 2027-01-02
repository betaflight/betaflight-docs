---
sidebar_position: 12.5
---

# Flight Plan Tab

Use the Flight Plan tab to plan a mission, to transfer it to the flight controller, and to fly it. A mission is a list of GPS waypoints for the autopilot.

The tab has two views:

- **Plan:** make the list of waypoints. Save it to the flight controller over USB/MSP, or upload it over MAVLink.
- **Fly:** see the telemetry, change the flight mode, fly guided from a map and start the mission. This view needs a MAVLink link.

The Plan view works over USB/MSP alone. The MAVLink link is optional. It adds the transfer of the mission over MAVLink, and the Fly view. With MAVLink, the tab is a small ground station for Betaflight. It does not replace QGroundControl or Mission Planner.

:::danger Simulation only

Guided flight and missions use the autopilot. The autopilot is experimental. We test it only in simulation (SITL). Do not fly it on a real aircraft.

:::

The tab is the same for a multirotor and a wing. A wing flies some waypoint types differently. For the autopilot, the waypoint types, the settings and the CLI, refer to [Flight Plan and Autopilot](/docs/wiki/guides/current/Flight-Plan-and-Autopilot).

![Plan view of the Flight Plan tab, connected over USB/MSP and over MAVLink](/img/betaflight_app_flight_plan_tab.webp)

## When the Tab Shows

- **Connected:** the tab shows when the firmware has the **FLIGHT PLAN** build option or MAVLink telemetry (**TELEMETRY_MAVLINK**). To load and save the plan over USB/MSP, the firmware needs **FLIGHT PLAN**.
- **Not connected:** the tab shows when **Expert Mode** is on. You can make a plan, and you can open a MAVLink link. The MAVLink link does not need a USB/MSP connection.

The mission transfer, guided flight and the settings over MAVLink need firmware 2027.6 or later ([betaflight/betaflight#16142](https://github.com/betaflight/betaflight/pull/16142)).

## Units

The tab uses the **Display units** from the options of the app. The units change only the display. In the Plan view, all altitudes are above mean sea level (AMSL). In the Fly view, the altitude for guided flight is above the home point. Each field shows its unit and its reference.

## MAVLink Box

The **MAVLink** box is at the top of the tab, in both views. Use it to open the MAVLink link. The USB/MSP connection stays as it is.

### Before You Connect

The MAVLink link needs a port of its own. On a port that is shared with MSP, the flight controller sends MAVLink only while it is armed.

1. In the [Ports tab](/docs/wiki/app/ports-tab), set **MAVLink** telemetry on a free UART. Set the baud rate of the telemetry radio, for example 57600.
2. Connect a telemetry radio or a USB-serial adapter to that UART, or use SITL.

To fly guided or to start a mission from the tab, the firmware also needs remote arming and the GCS-loss failsafe. The **MAVLINK_GCS_CONTROL** build option turns on both, and the flight plan.

### Connect

Enter a **Port or Address** and click **Connect**.

| Address           | Use                                                                                                                 |
| ----------------- | ------------------------------------------------------------------------------------------------------------------- |
| A serial port     | A telemetry radio or a USB-serial adapter. Click **Add a serial port** and set the **Baud Rate**.                   |
| `tcp://host:port` | Desktop and Android app only. A browser cannot open a TCP connection. For SITL, use `tcp://127.0.0.1:5762` (UART2). |
| `ws://host:port`  | All versions of the app, including the browser. Use a WebSocket bridge, for example `websockify`.                   |

The box shows the state of the link as text, for example **Connected to the vehicle.** If there is no heartbeat for more than 3 seconds, the box shows a warning.

While the link is open, the app sends a heartbeat each second as a ground station (GCS). The flight controller uses it for its GCS-loss failsafe.

- When the GCS-loss failsafe is on, the box shows a warning. If the link drops, or you disconnect while flying, the flight controller does its **GCS-Loss Action**.
- When the flight controller is armed, the app asks before it disconnects.

## Plan View

### Flight Plan Map

- Click the map to add a waypoint at that point. A new waypoint is **Fly Over**. Change the altitude after you add the waypoint.
- Drag a waypoint marker to move it.
- Click a waypoint marker to select it.
- Use the mouse wheel to zoom. Drag the map to move it. With the focus on the map, the arrow keys move it and **+** and **-** zoom.

The magenta line shows the route. The map does not show modifier waypoints (**Change Altitude**, **Delay** and **Yaw Rate Cap**). Thus the numbers on the map can skip a number.

The Plan map does not show the aircraft. To see the aircraft, use the Fly view or the [GPS tab](/docs/wiki/app/gps-tab).

### Waypoint List

The list shows all waypoints in the order that the aircraft flies them.

- Click **+** to add a waypoint with the waypoint editor.
- Click a row to select the waypoint.
- Click the arrows to move the waypoint up or down.
- Click the pencil to edit the waypoint.
- Click the bin to delete the waypoint.

### Waypoint Editor

![Waypoint editor for a Hold waypoint](/img/betaflight_app_flight_plan_waypoint_editor.png)

The editor shows only the fields for the selected type:

| Field                       | Types                                            | Description                                                                                                                                                                               |
| --------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Waypoint Type**           | All                                              | Refer to the table below.                                                                                                                                                                 |
| **Latitude**, **Longitude** | Waypoints with a position                        | Decimal degrees.                                                                                                                                                                          |
| **Altitude**                | Waypoints with a position, **Change Altitude**   | Altitude AMSL.                                                                                                                                                                            |
| **Speed**                   | Waypoints with a position                        | Speed on the leg to this waypoint. 0 uses the default speed, `ap_max_velocity`. A wing ignores it and flies at `ap_wing_cruise_speed`.                                                    |
| **Hold Duration**           | **Hold**                                         | Minutes.                                                                                                                                                                                  |
| **Time to Stay**            | **Fly Over**, **Fly By**, **Land**, **Take Off** | Minutes. The aircraft waits at the point for this time. After **Take Off**, it waits where the climb ends. 0 gives no wait. Firmware 2026.6 does not wait at **Fly Over** and **Fly By**. |
| **Delay Duration**          | **Delay**                                        | Minutes.                                                                                                                                                                                  |
| **Hold Pattern**            | **Hold**                                         | **None (hold position)**, **Figure-8** or **Orbit**. A wing ignores it and flies a loiter circle.                                                                                         |
| **Yaw Rate**                | **Yaw Rate Cap**                                 | Maximum yaw rate, in degrees per second.                                                                                                                                                  |

| Type                 | Description                                                                                                               |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Fly Over**         | Flies to the point. With a **Time to Stay** above 0, it holds there for that time.                                        |
| **Fly By**           | Flies to the point, with a smoother corner. With a **Time to Stay** above 0, it holds there for that time.                |
| **Hold**             | Flies to the point and holds there for the duration. A wing flies a loiter circle.                                        |
| **Land**             | Flies to the point, lands and disarms. A wing lands with a circuit. For a wing, set the altitude to the ground elevation. |
| **Take Off**         | Climbs in place to the altitude. A wing climbs on a straight line. The latitude and longitude are not used.               |
| **Change Altitude**  | Modifier. The next waypoint uses this altitude.                                                                           |
| **Delay**            | Modifier. The next leg takes approximately this duration. A wing loiters at the next waypoint until the duration ends.    |
| **Yaw Rate Cap**     | Modifier. Sets the maximum yaw rate. No effect on a wing.                                                                 |
| **Return to Launch** | Flies home and lands. Needs firmware 2027.6 or later. Do not use it with older firmware.                                  |

The flight controller holds a maximum of 30 waypoints. The app does not stop you when you add more. The flight controller then refuses the plan, and the save fails.

The app cannot change the vertical rate and the yaw behaviour of a waypoint. To set them, use the `waypoint` CLI command. A plan that the app loads over USB/MSP keeps these values.

### Elevation Profile

The elevation profile shows the altitude of the route and the ground elevation below it. Click a waypoint label (for example **WP4**) to select that waypoint.

| Value                              | Description                                                                                                            |
| ---------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Total Distance**                 | Length of the route.                                                                                                   |
| **Flight Time**                    | Approximate flight time. It is not known when a waypoint has speed 0, because the app does not know the default speed. |
| **Min Altitude**, **Max Altitude** | Lowest and highest waypoint altitude.                                                                                  |
| **Avg Ground Elevation**           | Average ground elevation below the route.                                                                              |
| **Max Ground Elevation**           | Highest ground elevation below the route.                                                                              |

Make sure that all waypoints are well above the **Max Ground** line. Also look for trees, buildings and power lines. The elevation data does not include them. If the app cannot get the ground elevation, it shows no ground.

### Save, Load and Clear Over USB/MSP

**Save to FC (USB/MSP)** and **Load from FC (USB/MSP)** need a USB/MSP connection and the **FLIGHT PLAN** build option. Without them, the app keeps the plan.

- **Save to FC (USB/MSP)** writes the plan to the flight controller. The flight controller does not restart. The button is off when the plan has no waypoints. To delete the plan on the flight controller, use **Clear plan**.
- **Load from FC (USB/MSP)** reads the plan from the flight controller. The app asks before it replaces waypoints.
- **Clear plan** deletes all waypoints. If a flight controller with the **FLIGHT PLAN** build option is connected, it also deletes the plan on the flight controller.

The flight controller must be disarmed. If it is armed, or does not report its state, the app changes nothing.

If the flight controller refuses a waypoint or the write, it restarts with its stored plan. The plan in the app does not change. If the connection closes during a save or a clear, load the plan again to see what the flight controller has.

When you open the tab with no waypoints in the app and a flight controller is connected, the app loads the plan from the flight controller. With a plan in the app, the app asks which plan to use:

- **Load from FC (USB/MSP)** replaces the plan in the app with the plan on the flight controller.
- **Keep current** keeps the plan in the app. Click **Save to FC (USB/MSP)** to write it to the flight controller.

### Mission Box (MAVLink)

The flight controller keeps one mission. **Save to FC (USB/MSP)** and the MAVLink upload write the same mission. The **Mission** box shows the mission as the app last read it over MAVLink.

- **Read mission (MAVLink)** reads the mission and loads it into the plan. The app asks before it replaces waypoints.
- **Upload plan (MAVLink, waypoints: N)** replaces the mission on the flight controller with the plan. The flight controller saves it. If it is armed, it saves the mission after you disarm.
- **Clear mission (MAVLink)** deletes the mission on the flight controller.

When a vehicle connects, the plan is empty and USB/MSP is not connected, the app loads the mission into the plan one time, with no question.

The flight controller does not change the mission while it flies it. Pause the mission first. After an upload to a paused mission, **Continue mission** does not work. Use **Start mission** to start the new mission from its first item.

MAVLink cannot carry all parts of a plan. Before an upload, the app shows what MAVLink cannot carry, for each waypoint. **Save to FC (USB/MSP)** keeps these parts.

![Upload confirmation with the parts of the plan that MAVLink cannot carry](/img/betaflight_app_flight_plan_upload.webp)

| Part of the plan                                                                   | Over MAVLink                                                                              |
| ---------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| **Figure-8** hold pattern                                                          | The aircraft holds in place.                                                              |
| **Yaw Rate Cap** waypoint                                                          | Not sent.                                                                                 |
| **Time to Stay** of **Land** and **Take Off**                                      | Not sent.                                                                                 |
| Vertical rate and yaw behaviour of a waypoint                                      | Not sent. The flight controller uses its defaults.                                        |
| **Orbit** hold on a wing                                                           | Sent as a hold of that duration with no pattern.                                          |
| **Orbit** hold, when the app did not read the hold radius and the maximum velocity | Sent with the turns calculated from the firmware defaults. The duration can be different. |

After an upload, the app reads the mission back. It shows each waypoint that the flight controller did not keep as sent.

A read has the same limits. If a mission has these parts and you read it over MAVLink, the plan does not have them. If you then save the plan over USB/MSP, the flight controller loses them. The app also lists each item that the editor cannot show, for example an item with an altitude that is not AMSL, or an orbit when the app did not read the hold radius and the maximum velocity. It does not load these items.

If the mission on the flight controller changes after the app read it, for example from the CLI, the box shows a notice. Read the mission again. After a save or a clear over USB/MSP, the box shows that the mission can be outdated.

## Fly View

The Fly view needs a MAVLink link to a vehicle. Without one, each box shows a warning.

![Fly view while the aircraft flies its mission](/img/betaflight_app_flight_plan_fly.webp)

### Guided Flight

Click the map, or enter a latitude and longitude, to select a target.

| On the map       | Meaning                                                          |
| ---------------- | ---------------------------------------------------------------- |
| Numbered circles | The mission as last read. The larger circle is the current item. |
| **H**            | The home point.                                                  |
| Diamond          | The target.                                                      |
| Pin              | The aircraft.                                                    |

The map shows the mission on the flight controller. It does not show the plan from the Plan view.

| Command              | Description                                                                              |
| -------------------- | ---------------------------------------------------------------------------------------- |
| **Take off**         | Arms, climbs to the altitude and holds there.                                            |
| **Land**             | Lands where the aircraft is now.                                                         |
| **Go to target**     | Flies to the target and holds there.                                                     |
| **Orbit target**     | Flies to the target and circles it at **Orbit Radius**.                                  |
| **Pause**            | Holds where the aircraft is now.                                                         |
| **Continue mission** | Continues a paused mission.                                                              |
| **Start mission**    | Starts the mission on the flight controller from its first item.                         |
| **Set speed**        | Sets the speed. **Reset speed** goes back to the default speed of the flight controller. |

- **Altitude** is above the home point, so the flight controller needs a home fix. For **Go to target** and **Orbit target**, leave it empty to keep the current altitude.
- Leave **Speed** or **Orbit Radius** empty to use the default of the flight controller.
- The app asks before each command. The question shows the coordinates, the distance from the aircraft, the altitude and the speed. For **Start mission**, it shows the distance to the first waypoint.
- To start a mission on the ground, the mission must start with a **Take Off** waypoint. **Start mission** does not arm the multirotor. Click **Arm** in less than 30 seconds after it. The multirotor then arms, and starts the climb when the position is ready. An arm with the switch of a transmitter cancels the start. A wing cannot start a mission from the ground with this command.
- Guided flight ignores the maximum distance from home. The geofence operates only while a mission flies.
- **Go to target** and **Orbit target** are off while the aircraft reports that it is on the ground. **Take off** is off while it reports that it is in the air. **Pause** and **Land** are always available while the vehicle answers.

The view shows if the position of the aircraft is current:

- If the heartbeat or the GPS fix stops, the map keeps the last known position and shows its age. You cannot send commands while there is no heartbeat.
- If the link closes, or a different vehicle answers, the app clears the position, the mission and the target. It shows the reason.

### Control

The flight controller decides if it does a command. It refuses what its arming and safety checks do not allow. The tab shows the answer.

- **Flight Mode:** the list of modes comes from the flight controller. Select a mode to change to it.
- **Arm** and **Disarm:** the arming checks always apply. In Acro, Angle and Horizon, the flight controller also needs stick input from a transmitter. Without it, use **Take off**, which arms the multirotor, or click **Start mission** and then **Arm**. If you click **Arm** after **Start mission**, the multirotor takes off. Remove the propellers on the bench. If you disarm in the air, the aircraft falls.
- **Return to launch:** starts GPS Rescue. It is available while the aircraft is armed.

The app asks before each command.

The flight controller does not arm while the app is connected to it over USB/MSP. Disconnect USB/MSP in the app before you unplug the cable. If you unplug the cable first, the flight controller continues to refuse.

### Mission

The list shows the mission on the flight controller, as the app last read it over MAVLink, with the time of the read and the current item. The app reads the mission when a vehicle connects and when the flight controller reports that the mission changed. To change the mission, use the Plan view.

### Telemetry

- **Roll / Pitch / Yaw**, **Battery**, **GPS** (fix and satellites) and **Altitude / Speed / Heading / Throttle**. A value that the flight controller does not have shows as **—**.
- **Message Rates:** how often each message arrives, measured over the last second. To change the rates, use the stream rate settings.
- **Messages From the Vehicle:** the status texts that the flight controller sends, for example why it refused to arm or to take off. When a mission stops with an error, the reason is not sent. Look at the OSD or use the CLI.

### Vehicle

| Value                     | Description                                                                                           |
| ------------------------- | ----------------------------------------------------------------------------------------------------- |
| **Autopilot**             | **Betaflight**, or the ID of a different autopilot.                                                   |
| **Firmware Version**      | From the flight controller.                                                                           |
| **System / Component ID** | The MAVLink IDs of the flight controller.                                                             |
| **State**                 | The MAVLink system state, for example standby while disarmed.                                         |
| **Arming**                | **Armed** or **Disarmed**.                                                                            |
| **Parameter Protocol**    | **Yes** when the firmware lets the tab read and change the settings over MAVLink.                     |
| Link counters             | Frames, checksum errors and bytes received. Checksum errors show a bad baud rate or a bad connection. |

## Settings

The **Settings** box is below both views. It has the MAVLink and ground station settings of the flight controller. A change applies immediately. Click **Save settings** to keep it after a reboot. The flight controller does not save while it is armed.

- **Over MAVLink:** when the firmware has the parameter protocol, the tab reads the settings over the MAVLink link.
- **Over USB/MSP:** with no MAVLink link, the tab reads the same settings over USB/MSP, with their CLI names. Use this on the bench, when USB is MSP and MAVLink is on a UART or a radio.

| Group                           | Settings                                                                                                                                                                                         |
| ------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Ground Station**              | Ground station system ID (0 uses the first one seen), GCS-loss timeout and GCS-loss action.                                                                                                      |
| **Autopilot**                   | Maximum velocity, maximum angle, hover throttle, landing altitude and descent rate, minimum navigation altitude, yaw mode, receiver-loss policy, maximum distance from home and geofence action. |
| **Waypoints**                   | Waypoint arrival radius, hold radius and orbit radius.                                                                                                                                           |
| **Telemetry Stream Rates (Hz)** | Extended status, RC channels, position, attitude, HUD, and battery and system. Do not set rates higher than the baud rate of the radio allows.                                                   |

`mavlink_min_txbuff` is not in the tab. Set it with the CLI.

## Test with SITL

1. Build and start SITL: `make TARGET=SITL`, then `./obj/main/betaflight_SITL.elf`. UART*n* is `tcp://127.0.0.1:576n`.
2. Connect the app over MSP to UART1. The desktop app connects to `tcp://127.0.0.1:5761`. A browser cannot open a TCP port. For the browser app, start `websockify 127.0.0.1:6761 127.0.0.1:5761` in a terminal and connect to `ws://127.0.0.1:6761`. Refer to [Connect the Betaflight App](/docs/development/autopilot/SITL_Autopilot_Testing_Gazebo#connect-the-betaflight-app).
3. In the CLI, enter `serial 1 512 115200 57600 115200 115200` and `save`. This sets MAVLink on UART2. On SITL, the CLI `save` command stops the SITL program. Start SITL again from the same directory, because SITL reads `eeprom.bin` from the current directory.
4. In the **MAVLink** box of the Flight Plan tab, connect to `tcp://127.0.0.1:5762`. For the browser app, start `websockify 127.0.0.1:5862 127.0.0.1:5762` in a terminal and connect to `ws://127.0.0.1:5862`.

To fly guided and missions in SITL with Gazebo, refer to [Testing the Autopilot in SITL](/docs/development/autopilot/SITL_Autopilot_Testing_Gazebo).

## Privacy

- To find the start location of the maps, the app uses the location from your browser. If that is not available, the app asks you before it uses your IP address with ipapi.co. If you do not agree, or if internet access is off, the map starts at Sydney.
- The maps use satellite images from Google.
- To get the elevation profile, the app sends the route coordinates to open-elevation.com.
