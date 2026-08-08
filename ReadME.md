STM32 + DHT22 Weather Node
Firmware for reading Temperature & Humidity from a DHT22 sensor on an STM32 NUCLEO-G071RB using STM32 HAL, CMake, and Arm GCC. Includes a non-blocking driver, scheduled reads, and LED status indication.
**Status:** 8/10 Complete - Driver, Build, and Integration Done. Pending: Flash & Monitor
1. Problem Definition
The DHT22 uses a strict 1-wire timing protocol that requires microsecond-level delays. Standard `HAL_Delay` only provides milliseconds, which is not accurate enough.
This project implements a portable, HAL-based DHT22 driver for STM32 that:- Reads temperature and humidity reliably- Uses a hardware timer for us delays so it doesn't block SysTick- Handles timeouts to prevent the firmware from hanging- Integrates into a CMake build system for professional embedded workflows- Provides visual feedback via onboard LED
Target platform: `NUCLEO-G071RB` as a reference bring-up example for FirmGen Labs.
2. Target Users
1. **Embedded Students & Engineers**: Learning STM32 HAL, CMake, and bare-metal driver development2. **Firmware Teams**: Need a drop-in DHT22 driver without Arduino dependencies3. **IoT Prototypers**: Building weather stations, greenhouse monitors, HVAC nodes with STM324. **FirmGen Lab Participants**: Completing the "Sensor Integration + Build System" module
3. Build Instructions
Prerequisites- CMake >= 4.4.2- Arm GNU Toolchain >= 15.3.1- STM32CubeProgrammer CLI- ST-LINK USB Drivers
Steps1. **Clone the project**```bashcd path/to/weather_monitoring2. *Configure with CMake*cmake -S. -B build -DCMAKE_TOOLCHAIN_FILE=cmake/arm-toolchain.cmake3. *Build firmware*cmake --build build --config ReleaseOutput will be at: `build/weather_monitoring.bin`
4. *Flash to board*STM32_Programmer_CLI -c port=swd -w build/weather_monitoring.bin -v -s5. *Monitor Serial Output*Open any serial terminal on `COM7 @ 115200 8N1`Expected output:[OK] DHT22 Read: Temp=27.30C Humidity=54.20%4. Wiring / BOM
Bill of MaterialsQty	Component	Notes1	NUCLEO-G071RB	Board with onboard ST-LINK1	DHT22 / AM2302 Module	3.3V - 5V compatible1	10K Ohm Resistor	Pull-up for data line3	Jumper Wires M-F1	Micro USB Cable	For programming + UARTWiring DiagramNUCLEO-G071RB DHT22 Module------------------ --------------3V3 --------------> VCCGND --------------> GNDPA8 --[10K]--3V3--> DATANotes:1. Use a 10K pull-up resistor between DATA and VCC for signal stability2. Use the `ST-LINK USB` connector on the board. This provides power + `ST-LINK Virtual COM Port`
5. Features Implemented
- Reserve GPIO PA8 for DHT22 data- HAL-based DHT22 driver with timeout protection- TIM6 @ 1MHz used for microsecond delays- Scheduled sensor reads in main bring-up loop- LED status: ON=OK, BLINK=Error, OFF=Init- CMake build integration- Serial output @ 115200 baud[x]
6. Limitations
1. *Single Sensor*: Driver currently supports 1x DHT22 on PA8. Clone instance for multiple sensors.2. *Timer Usage*: TIM6 is dedicated to us delays. Do not use TIM6 elsewhere without modifying `dht22.c`.3. *Blocking Read*: Each sensor read takes ∼4-5ms. Scheduled every 2s. Not for hard real-time.4. *Accuracy*: DHT22 spec: +/-0.5C, +/-2-5% RH. Not for precision metrology.5. *Cable Length*: Keep DATA line < 20m. Use lower pull-up for longer runs.6. *UART*: Assumes USART2 is routed to ST-LINK VCP. Change in `main.c` if remapped.
7. Project Structure.├── cmake/│ └── arm-toolchain.cmake├── Core/│ ├── Inc/│ │ └── dht22.h│ └── Src/│ ├── main.c│ └── dht22.c├── CMakeLists.txt└── README.md8. Next Steps- [ ] Flash and monitor the DHT22 firmware- [ ] Add data logging to SD card / UART DMA- [ ] Add low-power sleep between reads
---Made for FirmGen Hands-On Lab v0.31
