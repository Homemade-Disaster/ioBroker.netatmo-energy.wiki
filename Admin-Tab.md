## Admin Tab
On the Admin-Tab you can see all thermostats, plugs and valves from your Netatmo Energy instance. 
From there, you can refresh the view and request an API refresh.

<img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_en.png" alt="admintab"/>

### Cards
* There are three different card types available
  * Thermostat
  
  <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_therm_en.png" alt="admintab_thermostat" width="250px"/> <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_therm_2nd_en.png" alt="admintab_thermostat_2nd" width="250px"/>

  On the second page of the thermostat, you can change the heating plan by open the dropdown menu in the bottom right corner of the card. In the dropdown menu, you can choose a plan out of the existing plans of your Netatmo Energy APP. There is also an option to change the thermostat mode by using the second dropdown menu in the footer of the second page of the thermostat card.

  <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_therm_dropdown_en.png" alt="admintab_therm_dropdown" width="250px"/> <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_therm_dropdown_thermmode_en.png" alt="admintab_therm_dropdown_thermmode" width="250px"/>

  * Valves
  
  <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_valve_en.png" alt="admintab_valve" width="250px"/> <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_valve_2nd_en.png" alt="admintab_valve_2nd" width="250px"/>

  On the second page of the valve, it is possible to set the home mode, if the valve is not in mode "schedule".

  * Plug
  
  <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_plug_en.png" alt="admintab_plug" width="250px"/> <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_plug_2nd_en.png" alt="admintab_plug_2nd" width="250px"/>

Each card has a second side on which technically properties are displayed. You can open this side by clicking the three dots in the bottom right corner.

### Functions
* Close
  <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/close_message.png" alt="admintab_close_message" width="25px"/>

  This functionality closes the actual displayed message on the admin tab.

* Save changes
  <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/save.png" alt="admintab_save" width="25px"/>

  This functionality transfers all changes from the valves to the cloud. The changes can be done by using the slider of each valve. 

* Home mode
  <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/home.png" alt="admintab_home" width="25px"/>

  You can switch back to home mode of all rooms.

* API Refresh
  <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/refresh_api.png" alt="admintab_refresh_cards" width="25px"/>

  This functionality makes a refresh of all data using the Netatmo Energy API. It creates a homesdata and a homestatus request. 

* Refresh
  <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/refresh_cards.png" alt="admintab_refresh_cards" width="25px"/>

  This functionality refresh all cards in the admin tab. 