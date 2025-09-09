# Configuration

- [Configuration](#configuration)
  - [Overview](#overview)
  - [Install FINS TCP Connector](#install-fins-tcp-connector)
  - [Configure Databus](#configure-Databus)
  - [Configure FINS TCP via Common Configurator](#configure-fins-tcp-via-Common-Configurator)

## Overview

When working with connectors on Industrial Edge, the **Databus** app is required to exchange the data via MQTT. The configuration of the connectors is done via the **Common Configurator** app. Therefore also the **IIH Registry Service** app is necessary, to find installed connectors on an Industrial Edge Device.

Make sure the following apps are installed and running on the Industrial Edge Device (IED):
- Databus
- Common Configurator
- IIH Registry Service

IIH Registry Service app is not needed if your device has IED-OS V3.0 or IEVD V1.22
  

## Install Fins TCP Connector

The FINS IP Connector app must be available in your IEM catalog. Proceed the following steps to install the app on your IED:

- open the catalog in the IEM
- select the FINS TCP Connector
- click 'Install'
- in the tab 'Configurations' click 'Next'
- in the tab 'Devices' choose your IED
- click 'Install Now'
- click 'Install' to allow the installation

![app](/docs/graphics/FinsTCPcatalog.PNG)

## Configure Databus

The system app Databus is essential to exchange data between a PLC and the IED. The FINS TCP Connector sends the transfered data to the Databus on the IED. From there the data can be used for further processing.

You need to create a user and one or more topics in the Databus configuration, which cover the FINS TCP data:

- ***ie/m/j/simatic/v1/finstcp1/dp*** for Fins TCP metadata
- ***ie/d/j/simatic/v1/finstcp1/dp/#*** for Fins TCP data

You can apply wild card character # to match characters within a topic. All the topics under selected wildcard entry will be listed for monitoring. For example, ie/# searches for all topics starting with ie. In topic ie/Tag/+/Tag1, topics starting with ie/Tag will be displayed. Once the topics with wild card entries are monitored, the configurator displays the results of traffic data with respective indicators.

NOTICE

Therefore follow these steps:

- open the Industrial Edge Management (IEM)
- go to 'Data Connections' > Databus
- select the corresponding IED
- create the topic `ie/#`and a dedicated user with username and password ('edge'/'edge'), set permissions to 'Publish and Subscribe'
- deploy the configuration and wait for the job to be finished successfully

![databus](/docs/graphics/Databusconfig.PNG)


## Configure Fins TCP via Common Configurator

With the Common Configurator, you can configure several connectors and publish the data to the Databus. Therefore, you must enter the Databus credentials within the Common Configurator:

- open the IED web interface
- open the app Common Configurator
- go to the tab 'Settings' and select the menu 'Databus credentials'
- in the Common Configurator settings enter the databus service name: 'ie-databus:1883'
- in the Common Configurator settings under the tab 'Data Publisher settings' enter the databus user name and password ('edge'/'edge')
- in the Common Configurator settings under the tab 'Data Subscriber settings' enter the databus user name and password ('edge'/'edge')
- Save the settings

 ![IIH_Settings](/docs/graphics/Databusconfigcc.PNG)

As soon as the Fins TCP Connector is installed and started on the same IED as the Common Configurator, the connector is visible within the configurator. In this example we want to configure an FINS/TCP connection to a omron CJ2H PLC. To configure the Fins TCP Connector, proceed as following:

- go to the tab 'Get data' and select tab 'Connector Configuration'
- select the Fins TCP Connector

  ![Cchome](/docs/graphics/Connectoroverview.PNG) 

- switch to tab 'Tags'
- choose 'Add data source'
  
 ![Ccdatasources](/docs/graphics/ConnectorAdd.PNG)

- configure the PLC accordingly and save
  
  ****FINS Source node**** - This is the last octet of your IP address. For example, if your bind address is '192.168.1.10', the source node would be '10'.
  ****FINS Destination node**** - The node number assigned to your FINS device.
  
 ![Source](/docs/graphics/PLCconfigcommonconfigurator.png) 

- under tab 'Tag' of the newly created PLC, choose 'Add tag'


 ![Source](/docs/graphics/Addtag.png)

  
- configure a tag as needed and save

 ![Tags](/docs/graphics/TAGADDED.png)

- Add these two tags that mentioned bellow and select the newly created Datasource 'CJ2H'

  - Data_INT
  - Data_BOOL

- For writing the tag values onto the MQTT databus you need to activate and confirm the 'Publish on the databus' option for each tag. And click Deploy

 ![Deploydatabus](/docs/graphics/Deploypage.png)

- back on the overview page 'Available connectors', the status of the Fins TCP Connector should be shown as **connected**

 ![IIHoverview](/docs/graphics/Commonconfiguratorhomepage.png)

Now data can be transferred via the Fins TCP connection. Please find more information in the  [Usage](/docs/Usage.md) documentation.

