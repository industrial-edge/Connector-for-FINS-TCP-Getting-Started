# Usage

- [Usage](#usage)
  - [Read metadata](#read-metadata)
  - [Read data](#read-data)
  - [Use IIH Essentials](#use-IIH-Essentials)
 
Via the Flow Creator, we can write and read the Fins TCP data.

The used flow can be downloaded [here](/src/flow.json) and imported into the Flow Creator, that is running on the same IED as the Fins TCP Connector.

## Read metadata

To print out the Fins TCP Connector metadata, follow these steps:

- create a mqtt in node
- set the server to 'ie-databus' with port 1883 and corresponding user name/password ('edge'/'edge')
- set the topic to `ie/m/j/simatic/v1/finstcp1/dp`
- create a debug node and connecto to the mqtt in node
- deploy the flow and watch the debug window

![metadata_flow](/docs/graphics/Metaflowtopic.png)

![metadataflowcreator](/docs/graphics/debugmetadatamessage.png)

Now you can see the configured datapoint according to the Fins TCP settings:


- ***Counter_INT*** with unique id **1**
- ***Var_BOOL*** with unique id **2**

## Read data

To print out the transfered Fins TCP Connector data, follow these steps:

- create a mqtt in node
- set the server to "ie-databus" with port 1883 and corresponding user name/password ('edge'/'edge')
- set the topic to `ie/d/j/simatic/v1/finstcp1/dp/r/#`
- create a debug node and connecto to the mqtt in node
- deploy the flow
- as soon as the value for a configured tag changes, you can see it in the debug window

![read_data_flow](/docs/graphics/Readtopicflowcreator.png)

Since the read payload only contains the tag ID and not the tag name, you need to assign the tag ID according to the metadata. Here the parameter ***Data_INT*** (tag ID **1**) is incremented automatically by the PLC, so we can read each single value:


![read_data_flow](/docs/graphics/debugreadmessage.png)

## Use IIH Essentials

The app IIH Essentials collects the data out of different connectors and stores it for a defined time period. This is a prerequisite for other apps like Performance Insight.

To activate the data transfer from the Fins TCP Connector, proceed as following:

- open the IED web interface
- open the app IIH Essentials
- select the settings button and enter the user name and the password for the Databus user 'edge' and 'edge'

![DatabusEIP](/docs/graphics/iihessentialsdatabus.png)

- go to tab 'Connectors' and select 'Fins TCP Connector'
- activate the adapter and save

![Activateadapter](/docs/graphics/IIhessentialsconnectorconfig.png)

- go to tab 'Manage data' and add the asset 'Fins'
  
![Activateadapter](/docs/graphics/AddassetFinstcp.png)

- You have to click on "Select sll" and then "Create"
- Add the Attributes that were configured within the FINS TCP Connector

![Activateadapter](/docs/graphics/Selectallandcreate.png)

- data is now collected by the IIH Essentials and can be used by further apps

