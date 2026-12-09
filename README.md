# LIS3DSH Accelerometer Driver

SPI driver for the STMicroelectronics **LIS3DSH** 3-axis accelerometer, written in **C++** for the **STM32F407** (STM32F4-Discovery board) on top of the **Miosix** RTOS and Skyward Experimental Rocketry's **Boardcore** framework.

Developed in 2024 for [Skyward Experimental Rocketry](https://skywarder.eu), the student rocketry team of Politecnico di Milano.

## What it does

- **Identifies the device** at startup by reading `WHO_AM_I` (`0x3F`). If the value does not match, `init()` fails with `INVALID_WHOAMI`.
- **Configures the sensor** through `CTRL_REG4` and `CTRL_REG5`:
  - output data rate, from 3.125 Hz to 1.6 kHz (default 100 Hz)
  - block data update, so the high and low bytes of a reading always come from the same sample
  - full-scale range of ±2, 4, 6, 8 or 16 g
- **Reads only fresh data.** It polls the `ZYXDA` bit of `STATUS` and reads the X, Y and Z output registers only when a new sample is ready.
- **Converts raw readings to physical units.** It merges each high/low byte pair into a signed 16-bit value, scales it by the datasheet sensitivity to get milli-g, and timestamps the sample with `TimestampTimer`.
- **Fits the framework.** It implements Boardcore's `Sensor<AccelerometerData>` interface, so it can be used like any other Boardcore sensor. If a read fails, the last valid sample is kept.

## How it works

```
main.cpp ─────────► LIS3DSH : Sensor<AccelerometerData>
                     init()  → WHO_AM_I check, CTRL_REG4/5 setup
                     sample  → STATUS poll → OUT_X/Y/Z → mg + timestamp
                          │
                          ▼
                    SPISlave / SPITransaction   (Boardcore)
                          │
                          ▼
                    SPI1 (clock / 64) ───► LIS3DSH on STM32F4-Discovery
```

| Signal | Pin | Mode |
|---|---|---|
| SCK  | PA5 | AF5 |
| MISO | PA6 | AF5 |
| MOSI | PA7 | AF5 |
| CS   | PE3 | GPIO output, active low |

## Usage

```cpp
#include "LIS3DSH.h"

Boardcore::SPIBus bus(SPI1);
Boardcore::LIS3DSH accel(bus, CS::getPin(),
                         Boardcore::OutPutDataRate::ODR_100_HZ,
                         Boardcore::BlockDataUpdate::UPDATE_AFTER_READ_MODE,
                         Boardcore::FullScaleRange::FS_2G);

if (!accel.init()) {
    // wrong WHO_AM_I: sensor not found or SPI wiring issue
}

auto s = accel.getLastSample();   // reads X, Y, Z over SPI, in mg
```

[`src/main.cpp`](src/main.cpp) is a complete example. It configures the SPI pins, initializes the sensor and prints the three axes every 200 ms over the serial port.

## Build and flash

Requirements:
- STM32F4-Discovery board (STM32F407VG with the on-board LIS3DSH)
- CMake 3.16 or later, the Miosix ARM GCC toolchain and ST-Link tools

```bash
git clone https://github.com/camillonicoletti/Accel-Driver.git
cd Accel-Driver
./sbs -b main    # build
./sbs -f main    # build and flash over ST-Link
```

Boardcore and its dependencies, Miosix included, are vendored under `libs/boardcore`, so no submodule step is needed.

To see the output, open the board's serial port at **19200 baud**, for example with `screen /dev/tty.usbserial-XXXX 19200` on macOS/Linux. With the board lying flat, Z reads about +1000 mg (1 g) and X and Y read close to 0.

## Repository layout

| Path | Content |
|---|---|
| [`src/LIS3DSH.h`](src/LIS3DSH.h) | The driver (header-only) |
| [`src/main.cpp`](src/main.cpp) | Demo application |
| `libs/boardcore/` | Skyward Boardcore framework with Miosix (vendored) |
| `CMakeLists.txt` | Build target `stm32f407vg_stm32f4discovery` |

## References

- [LIS3DSH datasheet](https://www.st.com/resource/en/datasheet/lis3dsh.pdf), STMicroelectronics
- [Miosix](https://miosix.org), the embedded OS used by Boardcore

## License

MIT. © 2024 Camillo Nicoletti and Skyward Experimental Rocketry. See [LICENSE](LICENSE).
