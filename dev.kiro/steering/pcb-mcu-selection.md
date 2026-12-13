---
name: pcb-mcu-selection
description: How to choose a microcontroller (MCU) or MCU module for a PCB. Use when a board needs an MCU, when comparing ESP32, RP2040, RP2350, STM32, ATmega, nRF52, or similar parts, when planning programming and debug headers, or when checking PlatformIO support. Prefers MCUs that PlatformIO can build and upload, with strong community support.
inclusion: auto
---
# Choosing an MCU
Pick the MCU after the requirements are known, and pick it so that the firmware is easy to write, build, and maintain. An MCU that [PlatformIO](https://platformio.org) can program is preferred. A strong community (examples, documentation, tutorials, forum answers, and libraries) is a second major advantage.
This document works together with `pcb-assembly-and-part-selection`. The assembly method (hand or JLCPCB) limits which packages are acceptable, so settle that first.
## Process
1. **Collect requirements.** Ask the user for anything not stated:
   - Interfaces: I2C, SPI, UART, USB, CAN, ADC channels, PWM, I2S, SDIO.
   - Wireless: Wi-Fi, Bluetooth LE, none.
   - Performance, memory, and power budget (battery or mains).
   - I/O voltage (3.3 V or 5 V) and the number of GPIOs.
   - Existing firmware, framework, or MCU family the user already knows.
   - Quantity, cost target, and assembly method.
2. **Shortlist two or three candidates** from the table below or from outside it. State what each one offers and what it costs.
3. **Verify PlatformIO support** for the exact chip and the board or framework the firmware will use (see below).
4. **Verify availability** for the chosen assembly method (see below).
5. **Recommend one**, and say why. Mention the runner-up and when it would be the better choice.
6. **Design in the programming path** (see below) before the schematic is done.
## Selection Criteria, in Priority Order
1. **PlatformIO support.** The chip must have a PlatformIO platform and a framework that works for it.
2. **Community and documentation.** Prefer MCUs with a large user base, a complete datasheet and reference manual, official or widely used example code, hardware design guides, and active forums. A part with a popular development board is ideal, because the development board's schematic is a verified reference design to copy.
3. **Fit for the requirements.** Peripherals, memory, speed, and power.
4. **Package and assembly.** Hand assembly needs a package that can be soldered at the bench, or a module. JLCPCB assembly needs the part in the JLCPCB library and in stock.
5. **Supply and cost.** Prefer parts with long product lifetimes and steady stock.
## PlatformIO Support
Check the following before recommending an MCU. Use the PlatformIO registry (https://registry.platformio.org), the platform documentation (https://docs.platformio.org/en/latest/platforms/index.html), and the board list (https://docs.platformio.org/en/latest/boards/index.html).
- The chip's family has a PlatformIO **platform**.
- The firmware framework (Arduino, ESP-IDF, STM32Cube, Zephyr, Pico SDK, or another) supports the chip under that platform.
- A **board definition** exists for a development board that uses the same chip. A custom board can use the closest board definition and override pins, flash size, and clock in `platformio.ini`, or add a custom board JSON file.
- The upload method is one the user can perform: USB bootloader, UART bootloader, or a debug probe (SWD or JTAG).
Some platforms are official and some are community maintained. Say which one applies, because it affects how quickly new chips are supported. Do not claim support without checking. If the check cannot be done, say that it was not verified.
## Candidate Families
This table is a starting point, not a complete list. Confirm each detail against current documentation, because chip lines and PlatformIO platforms change.
| Family | PlatformIO platform | Strengths | Cautions | Typical use |
| --- | --- | --- | --- | --- |
| **ESP32 (C3, C6, S3, and others)**, usually as a module | `espressif32` | Wi-Fi and Bluetooth LE built in, pre-certified modules, huge community, Arduino and ESP-IDF, USB on S3 and C3 | The module needs a clear antenna area. Higher power draw than low-power MCUs. | Connected devices, general projects |
| **RP2040 and RP2350** | Community `raspberrypi` platform (`platform = https://github.com/maxgerhardt/platform-raspberrypi.git` for the Arduino-Pico core) | Low cost, excellent documentation, Programmable I/O (PIO), USB bootloader with no programmer | Needs external flash, a crystal, and several supply rails. No built-in wireless. | USB devices, timing-critical I/O, LED control |
| **STM32 (F1, F4, G0, G4, L4, and others)** | `ststm32` | Wide range of sizes and prices, strong peripherals, official HAL and reference manuals, many packages | Many variants, so the choice is harder. Genuine parts are preferred over clones. | Motor control, precise analog, battery devices |
| **ATmega328P, ATmega32U4, ATtiny** | `atmelavr` | Very large Arduino community, simple, 5 V tolerant, easy to hand solder in TQFP and DIP | Low performance and memory. Older design. | Simple boards, learning, Arduino-compatible designs |
| **nRF52 (nRF52832, nRF52840)**, often as a module | `nordicnrf52` | Low-power Bluetooth LE, good SDK and Zephyr support | Smaller community than ESP32. RF layout is critical, so prefer a module. | Battery-powered Bluetooth LE devices |
| **SAMD21 and SAMD51** | `atmelsam` | Native USB, Arduino support | Less community activity than RP2040 or ESP32 for new projects | USB devices, Arduino-compatible designs |
When the requirements do not decide the choice, favor this order: an **ESP32 module** if wireless is needed, an **RP2040 or RP2350** for wired and USB projects, and an **STM32** when specific peripherals or low power demand it. Say so, and let the user override it.
## Modules or Bare Chips
- **Use a module** (for example an ESP32 module) when there is a radio, when the board is hand assembled, or when the design should be simple. A module contains the MCU, flash, crystal, and RF parts, and often has a pre-certified antenna.
- **Use a bare chip** when volume, cost, size, or a specific peripheral requires it, and the assembly method supports its package.
- For a bare chip, copy the manufacturer's reference design and the schematic of a popular development board. Do not invent the power, clock, and boot circuit.
## Assembly and Availability
- **Hand assembly:** choose a module, or an MCU in QFP, TSSOP, SOIC, or QFN at 0.5 mm pitch or larger. See `pcb-assembly-and-part-selection`.
- **JLCPCB assembly:** search the JLCPCB library with `search_jlcpcb_parts` and check stock with `get_jlcpcb_part`. MCUs are Extended parts, so the loading fee applies. Note that the cost in the summary. Choose modules and chips that are stocked in volume.
- Always **record the MPN** and, for JLCPCB, the `LCSC` part number in the symbol fields.
## Design In the Programming and Debug Path
Every MCU board needs a way to load firmware, and a way to recover from a bad firmware image. Add these to the schematic:
- A **programming connector** or a **native USB bootloader** path, whichever the chip supports:
  - ESP32: a UART header (TX, RX, GND, 3V3), plus `EN` (reset) and `BOOT` (`GPIO0`, or the equivalent for the chip) buttons or pads. Boards with native USB can use USB for upload.
  - RP2040 and RP2350: a `BOOTSEL` button (the QSPI chip select line) and a USB connector.
  - STM32: a 2×5 1.27 mm SWD header or a Tag-Connect footprint, plus the `BOOT0` pin on a jumper or button. Make the USB DFU path available where the chip supports it.
  - ATmega and ATtiny: a 2×3 ISP header, and a UART header if a bootloader is used.
  - nRF52: an SWD header or a Tag-Connect footprint.
- A **reset button** or a reset pad.
- A **serial console** (UART TX and RX) on a header or test pads, for debug logging.
- **Test points** for power rails and for the main bus lines.
- At least one **status LED** on a free GPIO.
- **Decoupling** per the datasheet, and a crystal with the recommended load capacitors if a crystal is used.
- **Strapping and boot pins** (for ESP32, `GPIO0`, `GPIO2`, `GPIO12`, `GPIO15`, and others, depending on the chip) held at their required levels. Check the datasheet for the chip in use.
Pick pins from the datasheet's pin multiplexing table, and avoid pins with boot-time or flash functions unless they are needed.
## PlatformIO Project Notes
When the board has firmware, offer to create a `platformio.ini` that targets it. Include the platform, board, framework, upload method, and monitor speed. Keep a short `docs/pinout.md` or a comment block that maps schematic nets to GPIO numbers, so the firmware and the schematic stay in step.
## Checklist
- [ ] The requirements and the assembly method are known.
- [ ] The chosen chip has a PlatformIO platform and a working framework, and this was verified.
- [ ] The community, documentation, and reference designs for the chip are adequate.
- [ ] The package is acceptable for the assembly method, and for JLCPCB the part is in stock.
- [ ] The programming, reset, boot, and debug paths are in the schematic.
- [ ] Pin assignments avoid strapping and reserved pins, or those pins are set correctly.
- [ ] The MPN and any LCSC number are recorded.
