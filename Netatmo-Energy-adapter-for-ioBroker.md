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

## Supported API requests
The adapter supports all existing API requests from the netatmo energy API. Some of them will be called automatically during the adapter process. Some of them are only supported to execute it manually. If you use the request manually you can define optional parameters. These are placed in the request folder of each available API request.
 
### Get API Requests
* homesdata
  * Get the whole structure of your Netatmo energy environment and create the objects in the root directory of the adapter. The request will be executed by using the parameter NAPlug. 

* homestatus
  * Get the status and the technical informations of your valves assigned in your rooms. These informations will be placed in the assigned room during this process.

* getroommeasure
  * Retrieve data history of a room. The response of this request will be stored in the "response" field.

* getmeasure
  * Retrieve boiler historical data. The response of this request will be stored in the "response" field.

### Set API Requests
* setroomthermpoint
  * Sets the temperature of the desired room. This request will be executed automatically (depending on adapter settings), or it will be executed by using the "trigger" option (see below).

* setthermmode
  * setthermmode_schedule
    * Set the mode of your Netatmo Energy to schedule (default mode in netatmo cloud).  
  * setthermmode_hq
    * Set the mode of your Netatmo Energy to hq (freeze mode)
  * setthermmode_away
    * Set the mode of your Netatmo Energy to away (away from home)

* switchhomeschedule
  * Set the schedule mode of all available schedule types. All possible combinations of the API request an its parameters are listed in channel switchhomeschedule as separate API requests. The possible setting are depending of your netatmo cloud settings.

* synchomeschedule
  * Set the thermostat schedule of a home. To edit a particular schedule, you need to enter the schedule_id, if you don't specify one, the modification will be applied to the current schedule. Please specify the necessary parameters and send the request using synchomeschedule.

If a API request need Parameters you can find these in the channel "parameters" in the corresponding API request channel.

### Trigger
* applychanges
  * Transfer all manual changes of your valves to Netatmo Energy
    * Therefore you have to set the "SetTemp" datapoint and in the adapter configuration you have to disable the option "apply temperature immediately"
* refresh_structure
  * Create request homesdata and homestatus in sequence to refresh he whole netatmo homes structure

### Status
* running
  * Here you can see if a API Requests is running at the moment. You can use this information to trigger foreign processes.

### Request structure
<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/EnergyAPP_measure.png" alt="settingsLogin" width="80%"/><img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/EnergyAPP.png" alt="settingsLogin" width="80%"/>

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