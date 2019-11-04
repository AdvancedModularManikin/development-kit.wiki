![Architecture](https://github.com/AdvancedModularManikin/development-kit/blob/master/diagrams/AMMDK_Architecture.jpg)

# Introduction
The Advanced Modular Manikin Development Kit (AMMDK) was created to help ease development of new hardware that is compatible with the Advanced Modular Manikin (AMM) standard. The AMMDK generally consists of two main components, the Common Compute Board and the Software Library. To access external hardware peripherals such as sensors and actuators, a third, application-specific component is required, the Application Board.

In AMM, modules are required to communicate via the Data Distribution System (DDS) Interoperability Real-Time Publish Subscribe (DDSI-RTPS) protocol. RTPS is a high-level wire protocol which uses UDP/IP as its transport layer. Modules providing any sort of physical interactivity also need low-level control of arbitrary hardware sensors and actuators. Additionally, AMM segment modules – those comprising the physical body of the patient – must be powered via Power over Ethernet (PoE).  The AMMDK is designed to provide tools and resources to help module developers meet these requirements.

# AMMDK Hardware Features
![AMMDK-CCB Block Diagram](https://github.com/AdvancedModularManikin/development-kit/blob/master/diagrams/AMMDK_Block.png)

The AMMDK Common Compute Board (AMMDK-CCB) provides a variety of hardware features designed to meet the needs of even the most complex of AMM Modules. The AMMDK-CCB is able to connect to a wide variety of embedded electronics protocols and peripherals via the on-board NXP Kinetis® K66 microcontroller (MCU), built on the Arm® Cortex®-M4F core. In order to connect with the rest of AMM via RTPS, as well as running sophisticated business logic, the AMMDK-CCB includes an Intrinsyc's Open-Q™ 820Pro μSOM (Micro System on Module) based on the Qualcomm® Snapdragon™ 820E platform, running Embedded Linux. Finally, the AMMDK-CCB is fully IEEE 802.3bt PoE compliant, enabling it to draw up to 75W from PoE, and provide that power to attached peripherals.

## Microcontroller (MCU)
The AMMDK-CCB includes the K66 MCU, which provides connectivity to a plethora of analog and digital communication protocols, as well as instrumentation for deterministic real-time control. The K66 also includes a full Arm Cortex M4 Core running at 180 MHz. The full data sheet for the K66 is available [here](https://www.nxp.com/docs/en/data-sheet/K66P144M180SF5V2.pdf).

The K66F was selected because of it's many features as well as broader community support. The chip is used in several other open-source hardware projects and, thus, there is a lot of open-source software available for it. Most notably, the [Teensy 3.6](https://www.pjrc.com/teensy/) development board uses the same chip and features many compatible open source software libraries provided by it's creator, [Paul Stoffregen](https://github.com/PaulStoffregen).

## Debug MCU
To facilitate development on the K66, the AMMDK-CCB also includes a Kinetis® K20 MCU as an on-chip-debugger for the K66 MCU. The K20 is running OpenOCD, exposing complete control of the K66 execution to the AMMDK Linux environment, or remote machines, via `gdb`.

## Application Board
In order to connect the K66 to arbitrary electronics peripherals, AMM Module developers will have to create a specific Application Board for their hardware, which connects to a set of connectors exposed on the AMMDK-CCB. These connectors expose most of the signals from the K66, along with power header providing a variety of power rails. An Application Board was developed for early Modules built using the AMMDK and its design and documentation are available [here](https://github.com/AdvancedModularManikin/development-kit/blob/master/AMMDK%20Motherboard%20%26%20Application%20Board.xlsx).

## System on Module
The Snapdragon 820E processor provides four 64-bit Cortex-A72-like Qualcomm Kryo cores using Arm’s big.LITTLE architecture, with two cores clocked at 2.342 GHz, and two at 1.593 GHz. It also features a Adreno 530 GPU clocked at 652.8 MHz, and a Qualcomm Hexagon 680 DSP running at 825 MHz. The chip is built using a 14nm process and will be produced through at least 2025.

The Open-Q 820Pro SoM also provides a wide array of builtin technical capabilities that Module developers can leverage. These include wireless capabilities (WiFi, Bluetooth, BLE), location capabilities (GPS, GLONASS, compass), video compression (H.264 & H.265), HDMI display (exposed on AMMDK-CCB), and USB 2.0 & 3.0 (exposed on AMMDK-CCB). These features enable greatly expanded Module capabilities beyond what’s possible using a microcontroller, alone.

The SoM provides the AMMDK with computational power and a Linux environment that enables several complementary features: a complete developer workstation with MCU tool-chain pre-installed, the development environment for the AMM standard-library, and the ability to run the full AMM core reference implementation with performance to spare. Taken together, users only need to connect a keyboard, mouse, & monitor in order to begin developing.

## Power Delivery
As a fully IEEE 802.3bt compliant Type 4 PD (Powered Device), the AMMDK-CCB is capable of drawing up to 100W via PoE, enabling the board to drive a wide variety of sensors and actuators, including robotics, while only requiring a single cable from a compatible PoE router. Additionally, the AMMDK-CCB can be powered via the onboard 12V DC barrel jack, or from a 12V DC power rail generated by an attached Application Board. The design goal is to provide as much flexibility and capability as feasible, all the way down to how the board is powered.


--
# OLD
# AMMDK Software Overview

## AMMDK Linux
The Snapdragon SoM runs embedded Linux, modified to support the AMMDK-CCB hardware, as its OS. Specifically, AMMDK Linux is built on Debian 10 "Buster", which will provide support for the Arm64 architecture.

## AMM Application
Every module needs to communicate as described by the AMM standard. This is most easily accomplished by writing an application that run in the Linux environment, as there are libraries and examples available. The application will usually contain all logic for communication with the rest of the AMM, as well as the higher level behavior and 'business rules' for the module.

For AMMDK modules with relatively simple hardware peripherals and controls, the AMM application can leverage the ['Remote Control' API](https://github.com/AdvancedModularManikin/spi_proto/blob/master/readme.md) in the [[AMMDK Software Library|Software-Library]] and write all of their hardware control code directly in the application, removing the need to write custom code for the Tiny MCU (K66F). 

## AMM Core Software
During module development, it is frequently convenient to have the AMM Core Software readily available for testing. The AMMDK comes with this software pre-installed, and has more than enough computational power to run the complete Core Software stack alongside nearly any module AMM application.

## Tiny MCU Software
The [[AMMDK Software Library|Software-Library]] components running on the Tiny MCU are built on the open source [FreeRTOS](https://www.freertos.org/). The software library abstracts the SPI communication between the Snapdragon SoM and Tiny MCU into two different modalities, a lower-level Datagram API, and a high-level Remote API.

The [Remote API](https://github.com/AdvancedModularManikin/spi_proto/blob/master/readme.md) provides the ability to control many hardware peripherals from the AMM application, as described above. Additionally, AMMDK Software Library provides a lower-level [Datagram API](https://github.com/AdvancedModularManikin/spi_proto/blob/master/datagram.md) to enable robust SPI communication for modules that need more sophisticated access to the Tiny MCU, such as real-time control or connecting directly via a low-level electrical protocol. The Datagram API provides error-checking and reliability guarantees, preventing data loss in all but the most extreme circumstances. The Remote API is built using the Datagram API


# Application Board
The AMMDK-CCB is designed to provide a standard computational and communications platform for module development. However, connecting to hardware peripherals necessitates additional electronics to ensure electrical compatibility between the Tiny MCU and the peripheral. One of the design goals of the AMMDK-CCB is to help simplify the creation of this additional component. Thus, the Application Board needs only to be a simple board with just the necessary electronics for the module (e.g drivers/signal filters/DC/DC converters to generate any specific voltage rails) that will plug into the AMMDK-CCB via an interconnect.

# Hardware Customization
Because the design for the AMMDK-CCB are open source, companies that anticipate high production volumes or with limited physical envelopes may want to modify the design, create a new layout, and produce their own custom version. With both the AMMDK Linux and Software Libraries also released open source, companies will be able to leverage existing code on custom hardware with only minimal effort.