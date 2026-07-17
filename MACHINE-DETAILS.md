# Machine Details

Configuration recovered from `machine.json` and other files inside
`nanodlp.debug.-1993014395.zip`, captured from the running printer. This
documents the stock configuration of this specific Phrozen Make XL unit and
is useful as a reference if you need to rebuild settings from scratch rather
than restoring the full image.

## System

| Item | Value |
|---|---|
| SoC | Broadcom BCM2709 (Raspberry Pi 2 Model B class) |
| OS | Raspbian GNU/Linux 8 (Jessie) |
| Kernel | `4.1.18-v7+ #846 SMP Thu Feb 25 14:22:53 GMT 2016` |
| nanoDLP build | `generic:1829` (Phrozen-customized) |
| nanoDLP service | `systemd` unit, working dir `/home/pi/printer`, launched via `/home/pi/printer/config/run.sh` |
| Serial console | `/dev/ttyS0` (also used as the RAMPS shield link, see below) |

## Display / projector (`config.txt`)

The boot partition's `config.txt` sets custom HDMI timings to drive the
2560×1600 LCD masking panel as an HDMI display:

```
hdmi_force_hotplug=1
hdmi_pixel_freq_limit=500000000
hdmi_timings=2560 0 123 10 50 1600 0 12 4 4 0 0 0 50 0 223000000 0
hdmi_drive=2
disable_overscan=1
max_framebuffer_width=2560
max_framebuffer_height=2560
hdmi_group=2
config_hdmi_boost=4
display_rotate=0x10000
framebuffer_width=2560
framebuffer_height=1600
dtparam=i2c_arm=on
dtparam=audio=off
start_x=1
dtoverlay=pi3-disable-wifi
dtoverlay=pi3-disable-bt
enable_uart=1
core_freq=250
gpu_mem=192
disable_camera_led=1
hdmi_pixel_encoding=2
dtparam=i2c1=on
```

Note `enable_uart=1` and the Pi 3-style Wi-Fi/Bluetooth-disable overlays are
present even though this unit is BCM2709 (Pi 2 class) — carried over from a
shared Phrozen boot config template.

## nanoDLP `machine.json` (key fields)

| Field | Value | Meaning |
|---|---|---|
| `Name` | `Phrozen` | Machine display name |
| `ShieldUSBAddress` | `/dev/ttyS0` | Serial device to the RAMPS motion controller |
| `ShieldSpeed` | `115200` | Serial baud rate to RAMPS |
| `ShieldType` | `1` | RAMPS/Marlin-style G-code shield |
| `ProjectorAddress` | `/dev/ttyUSB0` | Serial address used for projector power control |
| `ProjectorWidth` / `ProjectorHeight` | `2560` / `1600` | LCD masking resolution |
| `XYRes` / `YRes` | `75` / `75` | XY resolution in microns |
| `MaxSpeed` / `MinSpeed` / `StartupSpeed` | `3000` / `1500` / `1000` | Z-axis speed settings |
| `MotorDegree` | `1.8` | Stepper motor step angle |
| `MicroStep` | `32` | Microstepping setting |
| `LeadscrewPitch` | `2` | Z leadscrew pitch (mm) |
| `ZAxisHeight` | `409595` | Max Z steps |
| `ShutterPin` / `ShutterType` / `ShutterMode` | `11` / `2` / `1` | UV shutter GPIO config |
| `LCDType` / `LCDAdress` / `LCDPath` | `1` / `63` / `/dev/i2c-1` | Front panel LCD (I²C) |
| `EnablePin` / `DirectionPin` / `LimitPin` | `16` / `15` / `18` | RAMPS GPIO mapping used by nanoDLP |
| `WifiType` | `WPA` | Wi-Fi auth type template (no credentials stored) |

Full field list is in the extracted `machine.json` inside
`nanodlp.debug.-1993014395.zip`.

### G-code macros (stock)

```
ShieldBootup: G90 / G92 Z[[CurrentPosition]] F100 / M84
ShieldStart:  G28 / G90 / [[PositionSet 0]]
ShieldResume: G1 Z[[LayerPosition]] / [[WaitForDoneMessage]] / [[PositionSet [[LayerPosition]]]]
ShieldFinish: M651 / G1 Z{[[LayerPosition]]+5} / [[WaitForDoneMessage]] / [[PositionSet ...]] / G1 Z200 F200 / M84
```

## Print profiles (from `profiles.json`)

| Profile | Z step wait (ms) | Cure time (s) |
|---|---|---|
| Phrozen_Grey | 400 | 10 |
| FTD-IB-BLACK | 400 | 8 |
| FTD-IB-RED | 400 | 7 |
| FTD-SNOW WHITE | 400 | 7 |
| GREEN-TEST | 400 | 8 |

These reflect resin profiles that were configured on this unit as of its
last use; they are provided as reference starting points only — resin
formulations vary by batch and should always be validated with test prints.

## Networking

- `boot-files/nanodlp-wifi.txt` and `boot-files/nanodlp-network.txt` are
  editable templates for setting a static IP or joining a Wi-Fi network;
  no real Wi-Fi credentials were present in the source card (only
  commented-out examples).
- Ethernet was configured with a static private (RFC1918) LAN address on
  the original owner's network. Any new owner will need to reconfigure
  `nanodlp-network.txt` (or use DHCP, the default when the static block is
  left commented out) for their own network.

## What's not included

No Wi-Fi passwords, printer usernames/passwords, or online-service keys
were present in the source card's configuration files — the relevant
`machine.json` fields (`Username`, `Password`, `ViewUsername`,
`ViewPassword`, `WifiPass`, `OnlineKey`) were all empty at capture time.
