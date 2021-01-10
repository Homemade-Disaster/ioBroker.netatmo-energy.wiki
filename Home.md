# netatmo-energy

![Logo](https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/admin/netatmo-energy.png)

Get and set data using Netatmo-Energy API. This adapter uses the fetch command to execute http requests to Netatmo Energy API. The official documentation of this API: https://dev.netatmo.com/apidocumentation/energy.

## Reqirements
* admin => 3 
* nodejs >= 10
* Netatmo-Account
* Netatmo hardware
  * Smart thermostat
  * Radiator valves

## Installation
Change directory on your system to /opt/iobroker ind install the adapter using npm
  * cd /opt/iobroker
  * npm install iobroker.netatmo-energy --production

## Adapter functionality

### General function
If you start the adapter it will be generating the actual "homes"-environment of your Netatmo Energy APP.
It will automatically built up the whole homes-structure, and also the actual status of your valves.
Depending on the adapter settings it will refresh theses data after sending an API setthermmode request or an API setroomthermpoint request.

### Notifications
If you have activated a notification service in the adapter configuration you get specific messages using a notification service.
Following services are available.

<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/notification_types_en.png" alt="settingsAPI" width="50%"/>

Please insert the necessary informations to connect to the service you choose.

<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/notification_en.png" alt="settingsAPI" width="70%"/>

## Adapter functionality

### General function
If you start the adapter it will be generating the actual "homes"-environment of your Netatmo Energy APP.
It will automatically built up the whole homes-structure, and also the actual status of your valves.
Depending on the adapter settings it will refresh theses data after sending an API setthermmode request or an API setroomthermpoint request.

### Notifications
If you have activated a notification service in the adapter configuration you get specific messages using a notification service.
Following services are available.

<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/notification_types_en.png" alt="settingsAPI" width="50%"/>

Please insert the necessary informations to connect to the service you choose.

<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/notification_en.png" alt="settingsAPI" width="70%"/>
