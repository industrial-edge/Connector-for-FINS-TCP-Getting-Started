# FINS TCP application example

This example provides a getting started guide, which shows how to use the Industrial edge app FINS TCP Connector.

- [FINS TCP application example](#fins-tcp-application-example)
  - [Description](#description)
    - [Overview](#overview)
    - [General task](#general-task)
  - [Requirements](#requirements)
    - [Prerequisites](#prerequisites)
    - [Used components](#used-components)
    - [PLC project](#plc-project)
  - [Configuration](#configuration)
  - [Usage](#usage)
  - [Documentation](#documentation)
  - [Contribution](#contribution)
  - [Licence and Legal Information](#licence-and-legal-information)
## Description

### Overview

This tutorial shows how to use the Industrial Edge applications FINS TCP Connector to establish a connection between an Industrial Edge Device (IED) and a 3rd party PLC that supports **FINS/TCP**. These PLC variants are supported:

* OMRON CP1L
* OMRON CJ2M
* OMRON CJ2H
* OMRON CS1G

The FINS TCP Connector is an application that runs on the individual IED. Connections can be configured using the Common Configurator for Industrial Edge. The connector transfers the value series of selected data points from a PLC to the Databus. From there the data can be used within other Edge apps, e.g. the Flow Creator.

### General task

Here we configure a connection to a OMRON CJ2H PLC using the FINS TCP Connector. The data is published on the Databus. By using the application Flow Creator, we fetch the metadata of the FINS TCP Connector, write some data on the configured tags and read out the new data.


![Overview](/docs/graphics/ArchitecturFinsTCP.png)

## Requirements

### Prerequisites

- Access to an Industrial Edge Management (IEM) with onboarded Industrial Edge Device (IED)
- IEM: Installed system configurator for Databus
- IED: Installed system app Databus
- IED: Installed app Fins TCP Connector
- IED: Installed app Common Configurator
- IED: Installed app Registry Service
- IED: Installed app Common Import Converter
- IED: Installed app IIH Semantics
- IED: Installed app Flow Creator
- IED: Installed app IIH Essentials (optional)
- IED is connected to the OMRON CJ2H PLC
- CX Programmer loaded on PLC
- Google Chrome (Version ≥ 72)

### Used components

- Industrial Edge Management (IEMV) V2.4.0-11
- Industrial Edge Device (OS) V2.3.0-13
  - Databus V3.0.1
  - Common Configurator V2.0.1
  - Registry Service V1.11.0-2
  - FINS TCP Connector V1.0.0-0
  - Flow Creator V1.17.1-1
  - IIH Essentials V2.0.1
- PLC: Omron CJ2H
- CX Programmer

IIH Registry service app is not needed if your device has IED-OS 3.0 or IEVD 1.22.
### PLC project

The used PLC project *Test.ACD* can be found in the [src folder](/src/).

## Configuration

You can find further information about the following steps in the [Configuration](/docs/Installation.md) documentation:

- [Overview](/docs/Installation.md#overview)
- [Install Fins TCP Connector](/docs/Installation.md#install-fins-tcp-connector)
- [Configure Databus](/docs/Installation.md#configure-databus)
- [Configure Fins TCP via Common Configurator](/docs/Installation.md#configure-Fins-tcp-via-common-configurator)

## Usage

As soon as the FINS TCP Connector is configured, data can be transfered.

You can find further information about how to handle the data via the Flow Creator in the [Usage](/docs/Usage.md) documentation:

* [Read metadata](/docs/Usage.md#read-metadata)
* [Write data](/docs/Usage.md#write-data)
* [Read data](/docs/Usage.md#read-data)
* [Use IIH essentials](/docs/Usage.md#use-IIH-essentials)


## Documentation

You can find further documentation and help in the following links

- [Industrial Edge Hub](https://iehub.eu1.edge.siemens.cloud/#/documentation)
- [Industrial Edge Forum](https://www.siemens.com/industrial-edge-forum)
- [Industrial Edge landing page](https://new.siemens.com/global/en/products/automation/topic-areas/industrial-edge/simatic-edge.html)
- [Industrial Edge GitHub page](https://github.com/industrial-edge)


## Contribution

Thank you for your interest in contributing. Anybody is free to report bugs, unclear documentation, and other problems regarding this repository in the Issues section.
Additionally everybody is free to propose any changes to this repository using Pull Requests.

If you haven't previously signed the [Siemens Contributor License Agreement](https://cla-assistant.io/industrial-edge/) (CLA), the system will automatically prompt you to do so when you submit your Pull Request. This can be conveniently done through the CLA Assistant's online platform. Once the CLA is signed, your Pull Request will automatically be cleared and made ready for merging if all other test stages succeed.

## License and Legal Information

Please read the [Legal information](LICENSE.txt).

