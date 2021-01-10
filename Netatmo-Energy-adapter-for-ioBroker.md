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