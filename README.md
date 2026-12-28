# 👋 Ladies and Gentlemen! I'm Pham, L.K Nam

#!> Embedded Firmware Engineer specializing in multi-processor embedded systems, high-speed camera interfaces, and medical imaging technologies. Hands-on experience in embedded C development, firmware debugging, system integration, and validation across microcontrollers, USB interfaces, image sensors, and host applications.

#!> Experienced with PIC32 microcontrollers, MPLAB X IDE, XC32, Cypress EZ-USB platforms, and embedded architectures involving ThreadX and custom RTOS environments. Technical work includes firmware toolchain migration, interrupt and DMA architecture analysis, SPI communications, linker and memory configuration, and debugging synchronization and data-integrity issues.

#!> Strong background in high-speed imaging pipelines, including CMOS sensor configuration, MIPI CSI-2, RAW data formats, USB 3.0 streaming, and C# host-to-device communication. Skilled in analyzing sensor register configurations, frame timing, bandwidth limitations, and cross-processor interactions to diagnose complex system-level problems.

#!> Complementing firmware engineering with extensive hands-on experience in medical imaging system integration, optical calibration, image-quality validation, and production troubleshooting. Contributed to the configuration, calibration, and validation of 600+ retinal imaging systems in an ISO 13485–regulated environment, providing practical insight into system reliability, manufacturing readiness, and hardware–software interactions.

#!> Passionate about developing reliable embedded firmware and applying system-level engineering principles to complex imaging and medical-device applications.

## 🛠️ Skills & Tools

- **Embedded Firmware Development** (Microchip PIC32, Infineon FX3/CX3, CMOS sensor, Interrupt/DMA Architecture)
- **System-Level Debugging & Cross-Layer Analysis**
- **High-Speed Interfaces (MIPI CSI-2, USB 3.0, DMA, SPI)**
- **Embedded Systems Integration (Sensor → Interface → Controller → Host)**
- **Programming Languages:** C, C++, c#, Java  , Assembly (on 8051 series)
- **Embedded Platforms:** PIC32, FX3/CX3, Arduino, Archer C7, 8051, TMP87CH38, TDA9351  
- **Operating Systems:** ThreadX, FreeRTOS , OpenWRT, Ubuntu , Windows , bare-metal
- **Circuit Design:** Schematic , Electronic drawing , Circuit Analysis , Troubleshooting , Assembly , Soldering , Testing
- **Drivers & Peripherals:** DMA, SPI, USB3, U-Boot , TFTP , RS232 , UART, GPIO, I²C, Timers, Interrupts  
- **Debugging & Tools:** GDB, JTAG, MPLAB X, GCC, Git , SquashFS , binwalk
- **Others:** Retina Photography , Specification Verification Report, Product Validation Report , Memory allocators (O1Heap), synchronization (mutexes, semaphores), software timers , Servo motor control, sensors drivers  

## 📂 Featured Projects

🔹**Custom Multi-Controller Embedded Communication and Control Platform for High-Speed Imaging Systems** 
    #!> Designed and implemented a custom LK binary messaging protocol featuring CRC-32 validation, node addressing, request identifiers and command/response processing.

    #!> Developed custom firmware functionality for USB bulk communication, command dispatching, SPI master control and bidirectional GPIO handshaking.

    #!> Implemented firmware modules for SPI3 peripheral verification, Change Notice interrupt monitoring, hardware abstraction and table-driven command dispatch using C function pointers.

    #!> Established and verified inter-controller communication through incremental hardware bring-up, UART diagnostics, GPIO state machines and regression testing.

    #!> Integrated a C# WPF host application for device discovery, command transmission, response validation and firmware diagnostics.

🔹**Embedded Imaging Systems — Firmware Analysis, Migration & Application Development**  
#!> Contributed across an imaging platform’s hardware, firmware, and host-software boundaries—from CMOS sensor register configuration and USB bridge firmware analysis to main control microcontroller firmware migration and desktop application development.

   #!> Key contributions:

      >>> Analyzed CMOS sensor configuration and timing parameters to investigate acquisition behavior and frame-rate discrepancies.

      >>> Examined USB bridge firmware and high-speed image transport to assess data flow and bandwidth constraints.

      >>> Worked on firmware migration for the main control microcontroller, tracing existing functionality and subsystem dependencies.

      >>> Developed C#/.NET WPF functionality for hardware interaction, live-image streaming, and engineering diagnostics.

      >>> Implemented and successfully hardware-tested multithreaded acquisition and image processing, supported by image-integrity diagnostics.

      >>> Correlated register settings, firmware behavior, hardware timing, and application observations to investigate issues across subsystem boundaries.

   #!> Technical skills: Embedded C, microcontroller firmware, register-level analysis, USB, MIPI CSI-2, C#, .NET/WPF, multithreading, and hardware/software integration.

🔹**Widefield Retinal Scanner Deployment (1000+ Units)**  
Assembled, configured, verified and validated over 1000 retinal scanners from 200+ individual components, following 50+ Work Instructions aligned with IEC 60601-1 and FDA regulatory.  
Deployed Windows IoT–based software and custom medical applications across 300+ devices using the AOMEI Backupper tool, ensuring system consistency and operational integrity.

🔹 **FreeRTOS labs on PIC32MZ EF board [https://github.com/viettronics868/FreeRTOSonPic32.git]**  
Utilize MPLAB X IDE v6.25 and Compiler Toolchain XC32 to create the labs to help developers to get used to with FreeRTOS Kernel on Curiosity 2.0 PIC32 MZ EF development board.  
- Implementation of UART communication using DMA and FreeRTOS synchronization mechanisms.  
- Protected shared DMA buffers with mutexes  
- Used binary semaphores for ISR-to-task signaling
- Demonstrated efficient real-time communication
- Illustrated Priority Inversion and Priority Inheritance  

🔹 **Robot and C/C++ Development & Embedded Systems[https://github.com/viettronics868/firefighterRobot.git]**  

Build an Arduino-based robot equipped with flame/ultrasonic sensor, Servo/DC motors.

Completed 31+ C programming exercises (Exercism) [https://github.com/viettronics868/C_language.git]

Implement memory allocators, explored device drivers
- Demonstrated differences between static, heap, and stack allocations  
- Useful for teaching and debugging embedded memory layout  

🔹 **TP-Link Archer C7 v3 Embedded Linux Customization[https://github.com/viettronics868/stock_archerc7v3.git]**  
Developed custom firmware projects:
- Accessed U-Boot,
- Configured TFTP booting,
- Dumped kernel/rootfs partitions,
- Analyzed SquashFS with Binwalk, and repacked firmware using mksquashfs. 
- Experimented with cross-compilation and rootfs customization  


🔹 **Television R&D and Mass Production**  
Designed and developed TV hardware/software (TMP87CH38, TDA9351 chipsets). 

Automated production alignment processes with 8051-based embedded C  

## 📈 Learning Journey

I’m continuously expanding my expertise in Embedded Linux and real-time systems.  

Some recent learning projects include:  
- Practicing FreeRTOS on updating motor's angles and implementing MIPI CSI 2.0  
- Exploring device driver development under Linux (GPIO, UART)  
- Building and flashing custom Linux images for embedded hardware  


## 📫 Connect with Me

- 🔗 (https://www.linkedin.com/in/nam-pham-embedded-linux) 
- 📧 [Email]phamlekhoanam@live.com  

✨ *I’m always open to collaboration on Embedded Linux, device drivers, or real-time system projects.* ✨
