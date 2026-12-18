<div align = center>

# [LightweightServo](https://github.com/ArminJo/LightweightServo)
A small servo library for ATmega328 and ATmega2560.<br/>
The servo signals are generated only by timer hardware, without any interrupts.

[![Badge License: GPLv3](https://img.shields.io/badge/License-GPLv3-brightgreen.svg)](https://www.gnu.org/licenses/gpl-3.0)
 &nbsp; &nbsp;
[![Badge Version](https://img.shields.io/github/v/release/ArminJo/LightweightServo?color=yellow&logo=DocuSign&logoColor=white)](https://github.com/ArminJo/LightweightServo/releases/latest)
 &nbsp; &nbsp;
[![Badge Commits since latest](https://img.shields.io/github/commits-since/ArminJo/LightweightServo/latest?color=yellow)](https://github.com/ArminJo/LightweightServo/commits/master)
 &nbsp; &nbsp;
[![Badge Build Status](https://github.com/ArminJo/LightweightServo/workflows/LibraryBuild/badge.svg)](https://github.com/ArminJo/LightweightServo/actions)
 &nbsp; &nbsp;
![Badge Hit Counter](https://visitor-badge.laobi.icu/badge?page_id=ArminJo_LightweightServo)
<br/>
<br/>
[![Stand With Ukraine](https://raw.githubusercontent.com/vshymanskyy/StandWithUkraine/main/badges/StandWithUkraine.svg)](https://stand-with-ukraine.pp.ua)

This library is also included in the Arduino library [ServoEasing](https://github.com/ArminJo/ServoEasing), which provides smooth servo movements.

[![Button API](https://img.shields.io/badge/API-yellow?logoColor=white&logo=OpenStreetMap)](https://github.com/ArminJo/LightweightServo?tab=readme-ov-file#api)
 &nbsp; &nbsp;
[![Button Changelog](https://img.shields.io/badge/Changelog-blue?logoColor=white&logo=AzureArtifacts)](https://github.com/ArminJo/LightweightServo?tab=readme-ov-file#revision-history)

</div>

#### If you find this library useful, please give it a star.

&#x1F30E; [Google Translate](https://translate.google.com/translate?sl=en&u=https://github.com/ArminJo/LightweightServo)

<br/>

# Features
- **No servo twitching**, because the signals do not depend on interrupts.
- Works together with libraries that block interrupts for a longer time, like NeoPixel, SoftwareSerial and DmxSimple.
- **Auto initialization** of timer and pin at the first write.
- Requires less program memory and RAM than the [Arduino Servo library](https://github.com/arduino-libraries/Servo).
- Supports 16, 8, 4, 2 and 1 MHz CPU clock.

It is comparable to the [Adafruit TiCoServo library](https://github.com/adafruit/Adafruit_TiCoServo).

### Memory saved compared to the Arduino Servo library
| CPU | Program memory | RAM |
|-|-:|-:|
| ATmega328 | 700 to 800 bytes | around 40 bytes |
| ATmega2560 | 1150 to 1400 bytes | around 150 bytes |

Measured with a minimal sketch for one servo and Servo library 1.3.0. The values depend on your sketch and the compiler options.

<br/>

# Supported pins
The servos must be attached to the output pins of one 16 bit timer. Other pins are not possible.

| CPU | Boards | Timer | Pins | Maximum number of servos |
|-|-|-|-|-:|
| ATmega328 | Uno, Nano | Timer1 | 9 and 10 | 2 |
| ATmega2560 | Mega | Timer5 | 44, 45 and 46 | 3 |

**The timer is then no longer available for other purposes.** This means:
- `analogWrite()` does not work for the pins listed above, even if no servo is attached to them.
- Other libraries using the same timer cannot be used in the same sketch.

<br/>

# Usage
For **ATmega328**, just call `write9()` or `write10()`. No initialization is required.

```c++
#include <Arduino.h>
#include "LightweightServo.hpp"

void setup() {
}

void loop() {
    write9(0);      // Move servo at pin 9 to 0 degree
    write10(180);   // Move servo at pin 10 to 180 degree
    delay(1000);
    write9(180);
    write10(0);
    delay(1000);
}
```

For **ATmega328 and ATmega2560**, you can use the `LightweightServo` class. It is used like the Arduino `Servo` class.

```c++
#include <Arduino.h>
#include "LightweightServo.hpp"

LightweightServo Servo1;

void setup() {
    Servo1.attach(LIGHTWEIGHT_SERVO_CHANNEL_A_PIN); // Pin 9 for ATmega328, pin 46 for ATmega2560
    Servo1.write(90); // There is no valid servo signal before the first write
}

void loop() {
    Servo1.write(0);
    delay(1000);
    Servo1.write(180);
    delay(1000);
}
```

The [LightweightServoExample](https://github.com/ArminJo/LightweightServo/blob/master/examples/LightweightServoExample/LightweightServoExample.ino) moves 2 servos for ATmega328 and 3 servos for ATmega2560.

### Using *.hpp and *.h files
Include `LightweightServo.hpp` in **only one** source file, usually the main program. Otherwise you will get "multiple definition" errors from the linker.<br/>
In all other source files, include `LightweightServo.h`.

<br/>

# API
All functions are declared in [LightweightServo.h](https://github.com/ArminJo/LightweightServo/blob/master/src/LightweightServo.h#L64).

**Degree or microseconds:** All `write` functions with a degree parameter interpret values up to 180 as degree and values above 180 as pulse width in microseconds.

### LightweightServo class
Each object has its own pulse width values for 0 and 180 degree.

| Function | Description |
|-|-|
| `attach(Pin)` | Initializes timer and pin. |
| `attach(Pin, MicrosecondsFor0Degree, MicrosecondsFor180Degree)` | Same, but with other pulse width values than the default 544 and 2400. |
| `write(DegreeOrMicroseconds)` | Moves the servo. |
| `writeMicroseconds(Microseconds)` | Moves the servo. |
| `detach()` | Stops the servo signal and sets the pin to input. |

### Functions for ATmega328 and ATmega2560
| Function | Description |
|-|-|
| `writeLightweightServoPin(DegreeOrMicroseconds, Pin, UpdateFast)` | Moves the servo and returns the pulse width in microseconds. |
| `writeMicrosecondsLightweightServoPin(Microseconds, Pin, UpdateFast)` | Moves the servo. |
| `deinitLightweightServoPin(Pin)` | Stops the servo signal and sets the pin to input. |
| `initLightweightServoPins()` | Initializes the timer and **all** supported pins. Only required if auto initialization is disabled. |
| `setLightweightServoPulseMicrosFor0And180Degree(MicrosecondsFor0Degree, MicrosecondsFor180Degree)` | Sets the pulse width values for all functions which are not part of the class. Default is 544 and 2400. |
| `setLightweightServoRefreshRate(PeriodMicroseconds)` | Sets the [refresh period](https://github.com/ArminJo/LightweightServo?tab=readme-ov-file#refresh-period). |
| `DegreeToMicrosecondsLightweightServo(Degree)` | Converts degree to pulse width. |
| `MicrosecondsToDegreeLightweightServo(Microseconds)` | Converts pulse width to degree. |

### Functions only for ATmega328
| Function | Description |
|-|-|
| `write9(DegreeOrMicroseconds, UpdateFast)`<br/>`write10(DegreeOrMicroseconds, UpdateFast)` | Moves the servo at pin 9 or 10. |
| `writeMicroseconds9(Microseconds, UpdateFast)`<br/>`writeMicroseconds10(Microseconds, UpdateFast)` | Moves the servo at pin 9 or 10. |
| `writeMicroseconds9Direct(Microseconds)`<br/>`writeMicroseconds10Direct(Microseconds)` | Same, but always **without** auto initialization. |
| `initLightweightServoPin9_10(UsePin9, UsePin10)` | Initializes the timer and the selected pins. |
| `deinitLightweightServoPin9_10(UsePin9, UsePin10)` | Stops the servo signal for the selected pins and sets them to input. |

`UpdateFast` is optional and `false` by default. If `true`, a new pulse is started immediately if the last one started more than 2.5 ms ago. Some servos react faster in this mode.

### Refresh period
A servo pulse is sent every 20 ms. If your servos accept a higher rate, you can change this in two ways:
- **At compile time** with the macro [`ISR_COUNT_DEFAULT`](https://github.com/ArminJo/LightweightServo?tab=readme-ov-file#compile-options--macros-for-this-library).
- **At runtime** with `setLightweightServoRefreshRate()`, e.g. `setLightweightServoRefreshRate(10000)` for 10 ms.
  Call it **after** the first write or `attach()` of all servos, because each initialization of a pin sets the period back to its default.

<br/>

# Compile options / macros for this library
To customize the library to different requirements, there are some compile options / macros available.<br/>
These macros must be defined in your program **before** the line `#include "LightweightServo.hpp"` to take effect.

| Name | Default value | Description |
|-|-:|-|
| `DISABLE_SERVO_TIMER_AUTO_INITIALIZE` | disabled | Saves around 60 bytes program memory, depending on your sketch. You must then call `initLightweightServoPins()` or `initLightweightServoPin9_10()` before the first write. This is not required for the `LightweightServo` class, since `attach()` always initializes the pin. |
| `ISR_COUNT_DEFAULT` | `(F_CPU / (8 * 50))` | Timer count for the refresh period. The default is 50 Hz / 20 ms. Use e.g. `(F_CPU / (8 * 100))` for 100 Hz / 10 ms. |
| `DEBUG` | disabled | Prints debug output to `Serial`. |

Example for ATmega328 without auto initialization:

```c++
#include <Arduino.h>
#define DISABLE_SERVO_TIMER_AUTO_INITIALIZE
#include "LightweightServo.hpp"

void setup() {
    initLightweightServoPin9_10(true, false); // Use only pin 9
    write9(90);
}

void loop() {
}
```

<br/>

# Troubleshooting
| Problem | Possible reason |
|-|-|
| Compile error: `'write9' was not declared in this scope` | Your CPU is not supported or it is an ATmega2560, which requires `writeLightweightServoPin()` or the `LightweightServo` class. |
| Linker error: `multiple definition of ...` | `LightweightServo.hpp` is included in [more than one source file](https://github.com/ArminJo/LightweightServo?tab=readme-ov-file#using-hpp-and-h-files). |
| Servo does not move | The servo is not connected to a [supported pin](https://github.com/ArminJo/LightweightServo?tab=readme-ov-file#supported-pins), or auto initialization is disabled and no init function was called. |
| Wrong servo moves | An unsupported pin number was used. It is treated like pin 10 for ATmega328 and like pin 44 for ATmega2560. |
| Servo does not reach 0 or 180 degree | Adapt the pulse width values for 0 and 180 degree to your servo. |

<br/>

# Revision History
### Version 2.1.0
- Added macro `ISR_COUNT_DEFAULT` to change the default refresh period of 20 ms.
- Auto initialization now also works if `analogWrite()` was used on the pin before.
- `LightweightServo.h` now includes `Arduino.h`, so it can be used in plain .cpp files.
- Replaced example TwoServos by LightweightServoExample, which also supports ATmega2560.
- `DISABLE_SERVO_TIMER_AUTO_INITIALIZE` now also saves program memory for ATmega328 if LTO is enabled.

### Version 2.0.0
- Improved API.
- Support for ATmega2560.

### Version 1.1.0
- Improved API.
