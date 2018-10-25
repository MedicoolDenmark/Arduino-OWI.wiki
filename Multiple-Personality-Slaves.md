# Overview

This page documents the developments relating to Multiple Personality Slaves, i.e. the ability for a single physical 1-wire slave device, implemented using this library, to impersonate multiple (virtual) 1-Wire slave devices, each with its own unique 64-bit ROM Code, either having a common or different Family Codes (functionalities/personalities).

The main challenge expected in achieving the goal of being able to simultaneously support multiple (target: 8) virtual slave devices, is expected to being able to provide timely responses to ROM_SEARCH commands, within the narrow bit timeslot allocated by the 1-wire specification.

The support of multiple virtual slave node on a single physical slave node can be useful when emulating standard 1-wire slave devices on a single MCU. A [[Multiple Personality Slaves]] implementation could simultaneously, to the 1-Wire bus Master, appear as one or more [1-Wire slave devices](https://para.maximintegrated.com/en/index.mvp?tree=1wire) from this list:
* [DS2408 8-Channel Addressable Switch](https://www.maximintegrated.com/en/products/digital/memory-products/DS2408.html)
* [DS2413 Dual Channel Addressable Switch](https://www.maximintegrated.com/en/products/interface/controllers-expanders/DS2413.html)
* [DS28E05 EEPROM (112 bytes)](https://www.maximintegrated.com/en/products/digital/memory-products/DS28E05.html)
* [DS2450 Quad A/D Converter (NLA)](https://www.maximintegrated.com/en/products/analog/data-converters/analog-to-digital-converters/DS2450.html)
* [DS18B20 Programmable Resolution
1-Wire Digital Thermometer](https://www.maximintegrated.com/en/products/sensors/DS18B20.html) (using an MCU-built-in, analog or digital temperature sensor)

Emulating existing devices, rather than defining a new Family Code for the Slave implementation has the following advantages:
* No requirement to write new drivers/handlers for a new 1-Wire API, as existing drivers would work, without modification, with an emulated slave implementation
* Existing installations may replace or expand existing slaves using emulated slaves, without needing to change configuration
* Comprehensive [1-Wire API documentation](https://www.maximintegrated.com/en/app-notes/index.mvp/id/1100) is widely available for existing devices
* Slave devices that have been discontinued by the manufacturer, such as the [DS2450 Quad A/D Converter](https://www.maximintegrated.com/en/products/analog/data-converters/analog-to-digital-converters/DS2450.html), would again become available for existing as well as new 1-Wire installations

# References
* [Complete 1-wire command codes](http://owfs.sourceforge.net/commands.html)
* [Slaves by Family Code](http://owfs.org/index.php?page=family-code-list)
* [1-Wire product list, Maxim](https://para.maximintegrated.com/en/index.mvp?tree=1wire)
* [1-Wire product list, Texas Instruments](http://www.ti.com/sitesearch/docs/universalsearch.tsp?searchTerm=1-wire#linkId=2)
* [1-Wire product list, Digikey (700+ products)](https://www.digikey.com/products/en?keywords=1-wire&pkeyword=1-wire&v=)

