## Admin Tab
On the Admin-Tab you can see all thermostates, plugs and valves from your netatmo energy instance. 
From there you can refresh the view and also request an API refresh.

<img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_en.png" alt="admintab" width="250px"/>

### Cards
* There are three diffrent card types available
  * Thermostat
  
  <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_therm_en.png" alt="admintab_thermostat" width="250px"/> <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_therm_2nd_en.png" alt="admintab_thermostat_2nd" width="250px"/>
  * Valves
  
  <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_valve_en.png" alt="admintab_valve" width="250px"/> <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_valve_2nd_en.png" alt="admintab_valve_2nd" width="250px"/>
  * Plug
  
  <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_plug_en.png" alt="admintab_plug" width="250px"/> <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_plug_2nd_en.png" alt="admintab_plug_2nd" width="250px"/>

Each card has a second side on which tecnically properties are displayed. You can open ths side by klicking the three dots in the bottom right corner.

### Functions
* Refresh
<img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/refresh_cards.png" alt="admintab_refresh_cards" width="25px"/>

This functionallity makes a refresh of all cards. The system takes all stored data in the datapoints of the adapter and refreshes the cards on the admin tab. 

* API Refresh
<img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/refresh_api.png" alt="admintab_refresh_cards" width="25px"/>

This functionallity makes a refresh of all data using the netatmo-energy API. It creates a homesdata and a homestatus request. 