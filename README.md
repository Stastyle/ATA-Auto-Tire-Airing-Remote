# Auto Tire Airing: Bluetooth remote

Handheld remote for the
[Auto Tire Airing main unit](https://github.com/Stastyle/Auto-Tire-Airing), an automatic
tire inflator/deflator for off-road driving. The remote shows the live tire pressure,
sets the target pressure and starts or stops airing over a Bluetooth link.

Runs on an Arduino Pro Micro with a 128x32 OLED display.

## How it works

1. **Connect.** On power-up the remote waits for the Bluetooth link to the main unit
   (`Connecting...`, then `CONNECTED!`).
2. **Set the target.** While the switch is off, the knob sets the target pressure
   (0-50 PSI). The display shows `SET` next to the `TIRE` pressure reported by the main
   unit.
3. **Flip the switch.** The remote sends the target together with a start command and
   waits for the main unit to acknowledge it. The top line then follows the main unit:
   `Airing UP!`, `Airing DOWN!`, `Measuring...`, and finally `DONE!` with a buzzer.
4. **Flip it back** to stop.

The target is sent when the switch changes, so turning the knob while airing has no effect
until the switch is cycled. If the link drops, the display shows `LOST CONNECTION` until
it comes back.

The serial protocol is described in the
[main unit's README](https://github.com/Stastyle/Auto-Tire-Airing#with-the-remote).

## Hardware

| Part | Notes |
|---|---|
| Arduino Pro Micro (ATmega32U4) | Built as the PlatformIO `leonardo` board |
| SSD1306 OLED, 128x32, I2C | Address `0x3C` |
| HC-05 Bluetooth module | Paired with the main unit's module |
| Potentiometer | Target pressure |
| Toggle switch | Start / stop |
| Buzzer | |

### Pins

| Pin | Function |
|---|---|
| A0 | Potentiometer wiper |
| 15, 14 | Potentiometer supply: HIGH and LOW |
| 7 | Airing switch (internal pull-up, reads LOW when on) |
| 8 | Switch return (held LOW) |
| 9 | Buzzer |
| 6 | HC-05 STATE |
| RX / TX (`Serial1`) | HC-05 data, 9600 baud |
| SDA / SCL | OLED |

## Build and flash

The project uses [PlatformIO](https://platformio.org/). The Adafruit GFX and SSD1306
libraries are downloaded automatically. The source is `src/main Remote.cpp`.

```
pio run -t upload
```

## Bluetooth pairing

The link is a plain serial bridge between two HC-05 modules that were paired with each
other beforehand using AT commands (one master, one slave). This firmware does not
configure the modules. The addresses used in the original build are noted at the top of
each unit's source file.

## Related

- [Auto-Tire-Airing](https://github.com/Stastyle/Auto-Tire-Airing): the main unit with
  the valves and the pressure sensor.
