# Usage

- [Usage](#usage)
  - [Read metadata](#read-metadata)
  - [Read data](#read-data)
  - [Write data](#write-data)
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

![metadata_flow](/docs/graphics/Metadata_Flow.png)

![metadataflowcreator](/docs/graphics/metadataflowcreator.PNG)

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

![read_data_flow](/docs/graphics/Read_Data_Flow.png)


## Write data

To write some data on the Fins TCP tag, you must fetch the tag ID from metadata payload based on the tag name. Here we want to write to the parameter ***Var_REAL*** (tag ID **3**). Please follow these steps:

- create an inject node with this JSON payload: `{ "vals": [ { "id": "3", "val": "111" } ] }`
- create a mqtt out node
- set the server to 'ie-databus' with port 1883 and corresponding user name/password ('edge'/'edge')
- set the topic to `ie/d/j/simatic/v1/finstcp1/dp/w`
- connect the inject node to the mqtt out node
- deploy the flow
- click the inject button, to write the value

![writedata](/docs/graphics/writedata.PNG)

![payload](/docs/graphics/Payloadmsg.png)

## Use IIH Essentials

The app IIH Essentials collects the data out of different connectors and stores it for a defined time period. This is a prerequisite for other apps like Performance Insight.

To activate the data transfer from the Fins TCP Connector, proceed as following:

- open the IED web interface
- open the app IIH Essentials
- select the settings button and enter the user name and the password for the Databus user 'edge' and 'edge'

![DatabusEIP](/docs/graphics/DatabusEIP.PNG)

- go to tab 'Connectors' and select 'Fins TCP Connector'
  
![EIPIIH](/docs/graphics/EIPIIH.PNG)

- activate the adapter and save

![Activateadapter](/docs/graphics/Activateadapter.PNG)

- go to tab 'Assets & Connectivity' and add the variables, that were configured within the Fins TCP Connector

![Assetsandstructure](/docs/graphics/Assetsandstructure.PNG)

![IIHesentialsoverview](/docs/graphics/IIHesentialsoverview.PNG)


- data is now collected by the IIH Essentials and can be used by further apps

