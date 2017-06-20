This page contains the log for the daily progress on the project.

## Week 1
### Day 1 - 24<sup>th</sup> May 
- Study of existing firmware for Quadcopters
- Brief study on Cleanflight, an Open Source Flight Controller
- Components issued: Nucleo F103RB
- Tested a basic program on the Nucleo board using online mbed compiler

### Day 2 - 25<sup>th</sup> May
- Installed Eclipse for C/C++, GNU ARM Tool-chain, Windows Build Tools
- Installed Debug Tools (ST-LINK), OpenOCD, Device Packs and Drivers for STM32F10XX

### Day 3 - 26<sup>th</sup> May
- Installed TrueSTUDIO
- Successfully compiled and flashed the LED program
- Completed debugging using ST-LINK for the LED program
- Implemented a simple task scheduler for non-blocking tasks using SysTick

### Day 4 - 27<sup>th</sup> May
- Created custom timing libraries for delay_ms() and millis() support
- Study of various Clock Sources (RCC, RTC, External, PLL) on STM32F103X
- Study of Advanced Peripheral Buses and various peripherals connected on them
- Installed STM32CubeMX
- Developed code for PWM control for all Motors as per the requirement in Pluto Drone Schematic
- Developed code for all digital GPIO pins used in the Pluto Drone Schematic

---

## Week 2
### Day 5 - 29<sup>th</sup> May
- Developed code for UART transmit and receive using interrupts
- Developed code for I2C protocol

### Day 6 - 30<sup>th</sup> May
- Interfaced MPU9250 sensor with STM32 using I2C
- Created libraries for I2C communication with the MPU9250 sensor
- Created libraries for UART communication for printing different data types on the terminal

### Day 7 - 31<sup>st</sup> May
- Obtained raw data from MPU9250 Accelerometer and Gyroscope
- Obtained filtered data from MPU9250
- Implemented digital filters for sensor readings

### Day 8 - 1<sup>st</sup> June
- Calculated pitch and roll angles from MPU9250 Accelerometer and Gyroscope
- Implemented a simple complementary filter for sensor fusion
- Obtained raw data from AK8963 Magnetometer using MPU9250
- Obtained scaled readings using Magnetometer in milliGauss

### Day 9 - 2<sup>nd</sup> June
- Study of performance of various filters and algorithms for sensor fusion  
- Performed Hard-Iron and Soft-Iron calibration for the Magnetometer
- Visualized the calibrated data using Matlpotlib on Python
- Implemented Madgwick's attitude and heading reference system (AHRS) algorithm for sensor fusion  

### Day 10 - 3<sup>rd</sup> June
- Obtained perfectly calibrated pitch, roll and yaw angles from the sensors
- Developed library for telemetry for visualization in Python
- Visualized all the data using Python

---

## Week 3
### Day 11 - 5<sup>th</sup> June
- Prepared LaTeX presentation for progress review
- 3D visualization of IMU data using OpenGL for Python

### Day 12 - 6<sup>th</sup> June
- First progress review presentation
- Study of different methods of flashing programs on STM32
- Hello World interface using UART bootloader method on STM32F103C8 (Pluto Drone Board)

### Day 13 - 7<sup>th</sup> June
- Achieved wireless programming using CleanFlight configurator
- Tested motors and PWM control on Pluto Drone
- Tested LEDs on Pluto Drone
- Tested on-board MPU9250 IMU on Pluto Drone
- Wireless telemetry achieved using ESP8266 and HW Virtual Serial Port software 

### Day 14 - 8<sup>th</sup> June
- Calibrated IMU sensor on Pluto Drone
- Implemented Multiwii Serial Protocol (Transmission only)
- Developed modules in Python for MSP communication

### Day 15 - 9<sup>th</sup> June
- Developed libraries for MSP Protocol
- Created functions for creating and sending frames
- Developed python scripts to automatically generate functions for MSP

### Day 16 - 10<sup>th</sup> June
- Visualized MSP data using MSP Conf software (Processing based) 
- Study of Interrupts for serial communication
- Study of HAL UART library in detail

---

## Week 4
### Day 17 - 12<sup>th</sup> June
- Created library for FIFO circular buffer
- Re-implemented the serial library with buffered communication
- Implemented callback functions for serial interrupts

### Day 18 - 13<sup>th</sup> June
- Successfully implemented MSP Protocol for receiving frames
- Created functions for parsing MSP frames

### Day 19 - 14<sup>th</sup> June
- Interfaced a USB-HID Gamepad Controller using PyGame module
- Developed a CLI for controlling the drone using Python MSP

### Day 20 - 15<sup>th</sup> June
- Study of different PID algorithms used in CleanFlight Firmware
- Developed library for PID computation algorithm
- Study of PID architectures for Quadcopter control

### Day 21 - 16<sup>th</sup> June
- Updated PID library to support MSP Callback functions for on-the-fly PID tuning
- Developed library for motor control
- Successfully completed initial flight test of the Firmware developed so far (using basic P controller, un-tuned control loop)

### Day 22 - 17<sup>th</sup> June
- Study of various PID tuning techniques for quadcopters and effect of control parameters
- Implemented the Parallel (Roll/Pitch/Yaw/Altitude) PID control architecture
- Updated motor library for PID output power distribution among the 4 brush-less DC motors
- Analysis of PWM and motor speed characteristics to determine backlash and take-off PWM values for motors

---

## Week 5
### Day 23 - 19<sup>th</sup> June
- Set up rig for tuning PID for Quadcopter
- Developed GUI using Python for PID tuning

### Day 24 - 20<sup>th</sup> June
- Successfully tuned PID gains for Roll axis
- Visualized PID  data over MSP using MSP Conf Software