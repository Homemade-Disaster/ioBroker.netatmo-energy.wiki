# netatmo-energy

![Logo](https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/admin/netatmo-energy.png)

## Reqirements
* admin => 3 
* nodejs >= 10
* Netatmo-Account
* Netatmo hardware
  * Smart thermostat
  * Radiator valves

## Create Netatmo Account
* Create your own account at https://auth.netatmo.com/de-de/access/signup
  * Login in site https://dev.netatmo.com/apidocumentation/energy
  * Create your own APP by clicking your account (top left), and press button "Create"
  * Fill out the form with your data
After you save the form you will get the necessary connection informations except your home-id. The home-id can be shown by creating a sample API request (homesdata) at the API homepage from Netatmo (https://dev.netatmo.com/apidocumentation/energy).
Go to this homepage and:
* Select "GET homesdata" 
  * Choose "Try it out" 
  * Press button "EXECUTE / HOMESDATA"
`you will get a response including your home id which is necessary for the adapter configuration`

## Installation
Change directory on your system to /opt/iobroker ind install the adapter using npm
  * cd /opt/iobroker
  * npm install iobroker.netatmo-energy --production

## Configuration

		- copy it to your adapter config
	- insert your user and password from Netatmo Cloud to your adapter config
	- choose "generell settings options" and "Save and close" the adapter config
		- apply temperature immediately ... send API request after changing "SetTemp" object
		- read API states immediately ... send API homestatus request after changing fields in API
		- Refresh states every x seconds ... permanent refresh of the API data. (0 = no permanent refresh)
  - As an option you can activate the notification assistant. Therefore you have to activate the option "Enable / disable notifications" in the "Logon information" menu and do the setup for the notification service in the menu "notifications". You can get informations, warnings and errors.



## Reqirements & configuration

Account at Netatmo Cloud
- 

  - Copy your own client ID and client secret to the adapter config
	- Go back to the Documentation of Netatmo Energy API https://dev.netatmo.com/apidocumentation/energy
	- Select "GET homesdata" - "Try it out" - "EXECUTE / HOMESDATA"
		- you will get a response including your home id
		- copy it to your adapter config
	- insert your user and password from Netatmo Cloud to your adapter config
	- choose "generell settings options" and "Save and close" the adapter config
		- apply temperature immediately ... send API request after changing "SetTemp" object
		- read API states immediately ... send API homestatus request after changing fields in API
		- Refresh states every x seconds ... permanent refresh of the API data. (0 = no permanent refresh)
  - As an option you can activate the notification assistant. Therefore you have to activate the option "Enable / disable notifications" in the "Logon information" menu and do the setup for the notification service in the menu "notifications". You can get informations, warnings and errors.

<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/settings_login_en.png" alt="settingsLogin" width="70%"/>

<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/settings_api_en.png" alt="settingsAPI" width="70%"/>

## netatmo-energy adapter for ioBroker
Get and set data using Netatmo-Energy API. This adapter uses the fetch command to execute http requests to Netatmo Energy API. The official documentation of this API: https://dev.netatmo.com/apidocumentation/energy.

It also creates a device called "energyAPP" including channels "APIRequests", "trigger".

### API Requests
* homesdata             ... get the whole structure of your Netatmo energy environment (using NAPlug-Parameter as default).You can set specific parameters.
* homestatus            ... get the status and the technical informations of your valves assigned in your rooms. If you want to get informations of a specific device type you can choose specific parameters.
* getroommeasure        ... Retrieve data history of a room. The response of this request will be stored in the response field.
* getmeasure            ... Retrieve boiler historycal data. The response of this request will be stored in the response field.
* setthermmode_schedule ... set the mode of your Netatmo Energy to schedule (default).  
* setthermmode_hq       ... set the mode of your Netatmo Energy to hq (freeze mode)
* setthermmode_away     ... set the mode of your Netatmo Energy to away (from home)
* switchhomeschedule    ... set the schedule mode of all available schedule types. All possible combinations of the API request an its parameters are listed in channel switchhomeschedule as separate API requests.
* synchomeschedule      ... set the thermostat schedule of a home. To edit a particular schedule, you need to enter the schedule_id, if you don't specify one, the modification will be applied to the current schedule. Please specify the necessary parameters and send the request using synchomeschedule.

If a API request need Parameters you can find these in the channel "parameters" in the corresponding API request channel.

### Trigger
* applychanges          ... transfer all manually changes of your valves to Netatmo Energy
* refresh_structure     ... create request homesdata and homestatus in sequenz

### Update requests
* setroomthermpoint     ... depending of the "setting" channel it sets the temperature of each room (immediately or by using the trigger "applychanges")

### Status
* running               ... here you can see if API Requests are running right now

### Request structure
<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/EnergyAPP_measure.png" alt="settingsLogin" width="80%"/><img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/EnergyAPP.png" alt="settingsLogin" width="80%"/>

## Build structure
If you start the adapter it will be generating the actual "homes"-environment of your Netatmo Energy APP.
It will automatically built up the whole homes-structure, and also the actual status of your valves.
Depending an the adapter settings it will refresh theses data after sending an API setthermmode request or an API setroomthermpoint request.

## Notifications
If you have activated a notification service in the adapter configuration you get specific messages using a notification service.
Following services are available.

<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/notification_types_en.png" alt="settingsAPI" width="50%"/>

Please insert the necessary informations to connect to the service you choose.

<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/notification_en.png" alt="settingsAPI" width="70%"/>

## Widget
Widget for VIS to show a complete valve. You have only to define the "SetTemp" - datapoint. The widget will get all other informations dynamically out of the "rooms"-structure.

<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/valve_widget_en.png" alt="settingsAPI" width="250px"/>