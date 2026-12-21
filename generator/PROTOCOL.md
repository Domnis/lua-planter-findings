# Lua QR code protocol

What the planter reads, recovered from the original web app (`source/app/assets/js/apphome.js` and
`chunk-112b856b.js`), checked against the QR codes in `images/`, then against the firmware itself.

The firmware is version 1.2.0, the last one. It was read, without running anything, from the resource `planter-crc.bin`
of the official `Installer-Lua_Updater-1.2.0.exe`, still held by the Wayback Machine (SHA-256
`77c5a552b30a3583038653da88b8c7f37c7adde79e8a0a89b135e3f1f6c1c6a3`). It is an STM32 image of 507904 bytes, loaded at
`0x08004000`. Addresses below refer to it. Earlier firmware versions were not available and may behave differently.

## QR code

| Property | Value |
| --- | --- |
| Version | 2 (25x25 modules) |
| Error correction | Q |
| Mode | one byte segment, raw bytes (not UTF-8) |
| Length | 17 bytes: 1 command letter, the constant `15` (number of bytes that follow), 15 bytes |

The `41 15 30 f0 ...` dumps in the main README are raw QR codewords. They start with the 4-bit mode (`4`)
and the 8-bit length (`11` hex = 17), so every byte of the message is shifted by half a byte.

## `S`: plant settings (confirmed)

| Byte | Content | Range in the original app |
| --- | --- | --- |
| 0 | `S` (0x53) | |
| 1 | 15 | |
| 2 | Eye size, px | 7 to 30 |
| 3 | Lowest temperature, °C | 0 to 40, at least 5 apart |
| 4 | Highest temperature, °C | |
| 5 | Lowest soil humidity, % | 10 to 100, at least 10 apart |
| 6 | Highest soil humidity, % | |
| 7, 8 | Lowest light, in tens of lux, little endian | 6 to 60000 lux |
| 9, 10 | Highest light, in tens of lux, little endian | |
| 11 to 16 | 0 | |

Example, sweet basil (30 px, 5 to 30 °C, 25 to 50 %, 2000 to 60000 lux), from `images/qr-code-10.png`:

```
53 0f 1e 05 1e 19 32 c8 00 70 17 00 00 00 00 00 00
```

The firmware (`0x080137a0`) rejects the whole code if a value is out of range or if a lower bound is not below its upper
bound. The minimum gaps are only enforced by the app.

Tested on a real planter in December 2026 with codes from this generator: it winks and its eyes change size. That planter
also winks at the mode 14 code below without showing its version, so it probably runs a firmware older than 1.2.0.

## `R`: factory reset

`52 0f`, six `00`, then nine random bytes. The handler (`0x08015470`) ignores the data, erases the settings and restarts.

## `M`: mode

`4d 0f`, mode number, `01`, then thirteen random bytes. The handler (`0x08015390`) only reads the mode number:

| Mode | Effect | Kept after a power cut |
| --- | --- | --- |
| 11 | Normal | yes |
| 12 | Demo: thirsty, sick, hot, cold, sneeze, vampire, squint, grumpy in a loop, with a new eye size each time. No measurements | yes |
| 13 | Production test: red, green and blue screens, then sensor readings | no |
| 14 | Firmware version for 30 seconds, then back to normal (`images/qr-code-0.png`) | no |

Any other number is refused (puzzled face). Scanning the current mode again is accepted but does nothing.
There is no command to play one chosen expression.

## `O`: options

`4f 0f`, option number (16 bits, little endian), value (32 bits, little endian), then nine random bytes.
The handler is at `0x08015280`.

| Option | Effect | Value |
| --- | --- | --- |
| 111 | Power saving mode | 0 or 1 |
| 112 | Screen backlight | 0 to 980, 500 by default in the app |

The backlight follows the ambient light, from 20 % at 10 lux to 100 % at `1000 - value` lux. A higher value therefore
gives a brighter screen in a dark room. This is why the app stores it as `inverseMaxIlluminance`.

## Still missing

The plant database (`assets/json/LuaDatabase.json`, `PlantsName_en.json`, `PlantsName_fr.json`). The Wayback Machine
does not have it. Anyone who still has the app installed can find it in the browser's cache storage or in IndexedDB.
