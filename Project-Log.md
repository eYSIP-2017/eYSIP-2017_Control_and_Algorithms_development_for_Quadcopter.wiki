This page contains the log for the daily progress on the project.

### Day 1 - 24th May 
- Study of existing firmware for Quadcopters
- Brief study on Cleanflight, an Open Source Flight Controller
- Components issued: Nucleo F103RB
- Tested a basic program on the Nucleo board using online mbed compiler

### Day 2 - 25th May
- Installed Eclipse for C/C++, GNU ARM Toolchain, Windows Build Tools
- Installed Debug Tools (ST-LINK), OpenOCD, Device Packs and Drivers for STM32F10XX

### Day 3 - 26th May
- Installed TrueSTUDIO
- Successfully compiled and flashed the LED program
- Completed debugging using ST-LINK for the LED program
- Implemented a simple task scheduler for non-blocking tasks using SysTick

### Day 4 - 27th May
- Created custom timing libraries for delay_ms() and millis() support
- Study of various Clock Sources (RCC, RTC, External, PLL) on STM32F103X
- Study of Advanced Peripheral Buses and various peripherals connected on them
- Installed STM32CubeMX
- Developed code for PWM control for all Motors as per the requirement in Pluto Drone Schematic
- Developed code for all digital GPIO pins used in the Pluto Drone Schematic

### Day 5 - 29th May
- Developed code for UART transmit and receive using interrupts
- Developed code for I2C protocol

### Day 6 - 30th May
- Interfaced MPU9250 sensor with STM32 using I2C
- Created libraries for MPU9250 sensor
- Created libraries for UART communication