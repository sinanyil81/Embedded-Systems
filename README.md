# Embedded Software for the Internet of Things 

This is the repository for the Embedded Software for the Internet of Things (Introduction to Embedded Systems) Course at the [Department of Information Engineering and Computer Science](https://www.disi.unitn.it/), [University of Trento](https://www.unitn.it/en).

# Slides and Materials
## Part 1: Introduction
- Introduction  [[Slides]](Slides/Lecture-1.pdf)
- ARM Cortex Architecture  [[Slides]](Slides/Lecture-2.pdf)
- Embedded Program Development  [[Slides]](Slides/Lecture-3.pdf)
- Interfacing Input/Output [[Slides]](Slides/Lecture-4.pdf)

## Part 2: Introduction to Bare Metal Programming
- Introduction to TI MSP432 Launchpad [[Slides]](Slides/Lecture-5.pdf)
- General Purpose Input/Output (GPIO) [[Slides]](Slides/Lecture-6.pdf)
- Finite State Machines [[Slides]](Slides/Lecture-6b.pdf)
- Interrupts [[Slides]](Slides/Lecture-7.pdf)
- Timers [[Slides]](Slides/Lecture-8.pdf)

### Exercises 
- LED Blink Examples [[lab 0]](Labs/lab0-blink)
- Push Button Examples [[lab 1]](Labs/lab1-gpio)
- Interrupt Examples [[lab 2]](Labs/lab2-interrupts)
- Timer Examples [[lab 3]](Labs/lab3-timers)

## Part 3: Introduction to Hardware Abstraction Layer
- Embedded C [[Slides]](Slides/Lecture-9.pdf)
- MSP32 Memory Map [[Slides]](Slides/Lecture-10.pdf)
- MSP32 Hardware Abstraction Layer: DriverLib [[Slides]](Slides/Lecture-11.pdf)
- Analog-to-Digital Converter [[Slides]](Slides/Lecture-12.pdf)
- Serial Peripheral Interfaces [[Slides]](Slides/Lecture-13.pdf)

### Exercises 
- DriverLib Examples [[lab 4]](Labs/lab4-driverlib)
 
#### DriverLib Download and Configuration 
- Download [DriverLib](MSP432-Docs/DriverLib/simplelink_msp432p4_sdk_3_40_01_02.zip)
- [DriverLib Configuration](MSP432-Docs/DriverLib/driverlibCSSpaths.txt)
- [MSP432 DriverLib Reference](MSP432-Docs/DriverLib/MSP432_DriverLib_Users_Guide-MSP432P4xx-4_40_00_03.pdf)

## Part 4: Interfacing Sensors
- Interfacing MSP432 BOOSTERPACK SENSORS - I [[Slides]](Slides/Lecture-14.pdf)
- Interfacing MSP432 BOOSTERPACK SENSORS - II [[Slides]](Slides/Lecture-15.pdf)
- Accelerometer [[Slides]](Slides/Lecture-16.pdf)

### Exercises 
- Temperature Sensor [[lab 5]](Labs/lab5-lcd-temperature)
- Light Sensor [[lab 6]](Labs/lab6-other-sensors/light-sensor)
- Joystick Sensor [[lab 7]](Labs/lab6-other-sensors/joystick)
- PWM Led [[lab 8]](Labs/lab6-other-sensors/pwm-led)
- PWM Buzzer [[lab 9]](Labs/lab6-other-sensors/pwm-buzzer)
- Microphone [[lab 10]](Labs/lab6-other-sensors/microphone)
- Accelerometer [[lab 11]](Labs/lab7-accelerometer)

### MSP Graphics Library 
- [MSP432 Graphics Library Reference](MSP432-Docs/DriverLib/MSP_Graphics_Library-3_21_00_00.pdf)
- [Grlib Linking Path Configuration](Labs/lab5-lcd-temperature/grlib.txt)
  
## Part 5: Other Topics
- Embedded Software Testing [[Slides]](Slides/Lecture-18.pdf)
- Invited Lecture: Embedded Systems on FPGA [[Slides]](Slides/Embedded-Systems-on-FPGA.pdf)
- The Internet of Things [[Slides]](Slides/Lecture-xx.pdf)
- Introduction to Realtime Concepts and RTOS [[Slides]](Slides/Lecture-20.pdf)
- Efficient Computing [[Slides]](Slides/Lecture-19.pdf)

### Exercises 
- FreeRTOS Lab [[lab 12]](Labs/lab9-real-time)
- FreeRTOS Manual [[FreeRTOS Manual]](Labs/lab9-real-time/Mastering_the_FreeRTOS_Real_Time_Kernel-A_Hands-On_Tutorial_Guide.pdf)

## IoT Project Info and Grading
- Information on the Course Projects [[Slides]](Slides/Project-Info.pdf)

## From MSP432 to ESP32
- ESP32 Basics [[Slides]](Slides/MSP432-ESP32.pdf)
- ESP32 Starter Repository [[Github Link]](https://github.com/janlueken1/ebsys_esp32/tree/main)
  
## Tools & Links & Documents 
#### Software Development Environment
- Install Texas Instruments [Code Composer Studio version 12.8.1 (TI CCS)](https://www.ti.com/tool/download/CCSTUDIO/12.8.1)
- Select MSP432P401R as the target platform when creating projects.
#### Technical Documentation
<img src="MSP432-Docs/MSP-EXP432P401R.png" width="200" />

- [MSP432P401R Launchpad Manual](MSP432-Docs/slau597f.pdf)
- [MSP432P401R Datasheet](MSP432-Docs/msp432p401r.pdf)
- [MSP432 Technical Reference Manual](MSP432-Docs/slau356i.pdf)
