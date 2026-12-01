# xlights_custom

Custom features ported from the WLED 0.12 based `WLED_OutdoorLights` firmware.
Each feature is compiled only when its `XL_ENABLE_*` flag is defined in `wled00/my_config.h`.
All features need MQTT (configure the broker in Settings > Sync Interfaces).

| Flag | Feature | MQTT topics (below the WLED device topic) |
|---|---|---|
| `XL_ENABLE_STATUS_LEDS` | 3 indicator LEDs: yellow flashing = booting, green = MQTT connected, red flashing = MQTT lost | - |
| `XL_ENABLE_ANALOG_MQTT` | Raw `analogRead()` of A0 every 5 s | `/pool/temp` |
| `XL_ENABLE_PUMP_SWITCH` | Relay with Home Assistant discovery; WLED button 0 toggles it and sets a manual override flag | `/switch/pump_relay/set`, `/state`, `/override` |
| `XL_ENABLE_DHT_MQTT` | DHT sensor, JSON payload `{"temp":..,"hum":..}` | `/dht/all` |

Pins, topics and timings can be overridden in `my_config.h`; defaults are in `xl_config.h`.

## Build

Add the module to an environment in `platformio_override.ini`:

```ini
[env:xlights_d1mini]
extends = env:nodemcuv2
custom_usermods = xlights_custom
```

Then add the flags to `wled00/my_config.h` (this file is not tracked by git):

```cpp
#define XL_ENABLE_STATUS_LEDS
#define XL_ENABLE_ANALOG_MQTT
#define XL_ENABLE_PUMP_SWITCH
#define XL_ENABLE_DHT_MQTT
```

At least one feature must be enabled, otherwise the module has no code and the build's module check fails;
remove `xlights_custom` from `custom_usermods` instead.
