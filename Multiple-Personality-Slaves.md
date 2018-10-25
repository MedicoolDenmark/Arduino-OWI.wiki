# Overview

This page documents the developments relating to Multiple Personality Slaves, i.e. the ability for a single 1-wire slave device, implemented using this library, to respond to ROM Commands addressing multiple 64-bit ROM Codes, potentially having multiple Family Codes (personalities).

This could be useful, when emulating multiple standard 1-wire slave devices on a single MCU. A [[Multiple Personality Slaves]] implementation could simultaneously, to the 1-Wire bus Master, appear as one (or more) of the following devices:
* DS2408 8-Channel Addressable Switch
* DS2413 Dual Channel Addressable Switch
* DS2450 Quad A/D Converter (NLA)
* DS18B20 Temperature Sensor (using an MCU-built-in, analog or digital temperature sensor)

Emulating multiple existing devices, rather than defining a new Family Code has the following advantages:
* No requirement to write new drivers/handlers for a new 1-Wire API, as existing drivers would work, without modification, with an emulated slave implementation
* Existing installations may replace or expand existing slaves using emulated slaves, without needing to change configuration
* Comprehensive 1-Wire API documentation is widely available for existing devices
* Slave devices that have been discontinued by the manufacturer, such as the [DS2450 Quad A/D Converter](https://www.maximintegrated.com/en/products/analog/data-converters/analog-to-digital-converters/DS2450.html), would again become available for existing as well as new 1-Wire installations
