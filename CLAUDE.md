# PSDR - PortableSDR

A stand-alone HF Software Defined Radio Transceiver with Vector Network Analyzer and Antenna Analyzer, plus GPS. Open-source hardware + firmware project originally by MichaelRColton.

Upstream repo: https://github.com/MichaelRColton/PSDR

## Directory Layout

```
PSDR/
├── Source/          # Firmware (STM32F4 ARM C code)
│   ├── src/         # Application source files
│   ├── include/     # Header files
│   ├── DSP_Lib/     # ARM CMSIS-DSP library
│   ├── system/      # STM32F4 HAL and CMSIS drivers
│   └── ldscripts/   # Linker scripts
├── Hardware/        # PCB design and mechanical
│   ├── PSDR.sch     # Main schematic (Mentor PADS)
│   ├── PSDR.pcb     # Main PCB layout (Mentor PADS)
│   ├── Amp/         # Amplifier board
│   ├── Encoder/     # Rotary encoder board
│   ├── Gerbers/     # Manufacturing files (multiple board versions)
│   ├── BOMs/        # Bill of Materials (versions 1.0.0 through 2.6.1)
│   ├── Enclosure/   # SolidWorks 3D models
│   ├── Assembly/    # Assembly diagrams
│   └── Block_Diagram/
├── Documentation/   # User guides, video scripts
├── Keychain/        # Keychain device variant
├── README.md
├── CONTRIBUTING.md
└── LICENSE.md
```

## Tech Stack

- **MCU**: STM32F415xx ARM Cortex-M4 (32-bit)
- **Language**: C
- **DSP**: ARM CMSIS-DSP library (FFT, filters, math)
- **Build**: gcc-arm-none-eabi toolchain, Make
- **IDE**: Eclipse CDT with GNU ARM and Zylin plugins
- **Debugger**: OpenOCD
- **PCB Design**: Mentor Graphics PADS (.sch, .pcb files)
- **Mechanical CAD**: SolidWorks (.SLDPRT, .SLDASM)

## Building Firmware

See `Source/Firmware_Build_Notes.md` for detailed instructions. Summary:

- **Toolchain**: Install gcc-arm-none-eabi
- **Eclipse**: Import `Source/` as existing C/C++ project, configure cross-compiler
- **Command line**: Navigate to `Source/` and run `make`

## Key Firmware Files

All in `Source/src/`:

| File | Purpose |
|------|---------|
| `main.c` | Main application entry point, UI, radio control |
| `hal.c` | Hardware abstraction layer |
| `ILI9341_t3.c` | LCD display driver (SPI) |
| `Adafruit_GFX.c` | Graphics library |
| `TinyGPS.c` | GPS NMEA parsing |
| `adc.c` | ADC interface |
| `dds.c` | DDS frequency synthesizer control |
| `i2c.c` | I2C communication |
| `spi.c` | SPI interface |
| `uart.c` | UART serial communication |
| `images.c` | Display image/icon data |

## Key Hardware Files

| File/Directory | Purpose |
|----------------|---------|
| `Hardware/PSDR.sch` | Main board schematic |
| `Hardware/PSDR.pcb` | Main board PCB layout |
| `Hardware/PSDR Schematic.pdf` | Printable schematic |
| `Hardware/Gerbers/` | Manufacturing Gerber files for all board versions |
| `Hardware/BOMs/` | Bills of Materials (v1.0.0 through v2.6.1) |
| `Hardware/Enclosure/` | SolidWorks enclosure models |
| `Hardware/Block_Diagram/` | System architecture diagrams |

## Conventions

- Contribution guidelines: see `CONTRIBUTING.md`
- Commit messages: brief summary + optional paragraph for larger changes
- Coding conventions: TBD (per CONTRIBUTING.md)
- No formal test framework — testing is hardware-based
- Hardware schematics are in Mentor Graphics PADS format (not KiCad/Eagle)
