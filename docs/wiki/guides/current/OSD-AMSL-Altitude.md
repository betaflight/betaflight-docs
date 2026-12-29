# AMSL Altitude Display at the OSD

Betaflight can show altitude above mean sea level (AMSL) in the OSD as option. 

Betaflight shows GPS altitude when GPS is fixed and estimates AMSL altitude when GPS is lost, so the OSD can continue to show a useful altitude value.

## How the OSD shows altitude

The OSD altitude value can appear in four ways:

| Display | Meaning |
|---------|---------|
| Normal value, for example `123 m` | GPS fix is available. This is the GPS-derived AMSL altitude. |
| Value with `E`, for example `123 m E` | GPS fix is lost, but a GPS home point is available. The value is an **estimated** AMSL altitude based on the home point altitude plus barometer/rangefinder altitude. |
| Value with `R`, for example `45 m R` | GPS fix is lost and no GPS home point is available. The value is **relative** altitude from the barometer or rangefinder. |
| No value | No altitude source is available. The altitude field is left empty and the altitude ladder is hidden. |

## When estimation is used

- **GPS fix available:** Betaflight uses GPS altitude as AMSL altitude.
- **GPS fix lost, home point available:** Betaflight estimates AMSL altitude using the GPS home point altitude plus relative altitude from the barometer or rangefinder.
- **GPS fix lost, no home point available:** Betaflight shows relative altitude with the `R` suffix.
- **No altitude source available:** Betaflight shows no altitude value.

## Supported platforms

- Standard OSD implementation
- PICO OSD implementation
