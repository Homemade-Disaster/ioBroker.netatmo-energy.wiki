## Admin Tab
On the Admin-Tab you can see all thermostats, plugs and valves from your Netatmo Energy instance. 
From there, you can refresh the view and request an API refresh.

![Admin](https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_en.png)

### Cards
* There are three different card types available
  * Thermostat
  
![AdminTherm1](https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_therm_en.png)
![AdminTherm2](https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_therm_2nd_en.png)

  On the second page of the thermostat, you can change the heating plan by open the dropdown menu in the bottom right corner of the card. In the dropdown menu, you can choose a plan out of the existing plans of your Netatmo Energy APP. There is also an option to change the thermostat mode by using the second dropdown menu in the footer of the second page of the thermostat card.

![AdminThermDD1](https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_therm_dropdown_en.png)
![AdminThermDD2](https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_therm_dropdown_thermmode_en.png)

  * Valves
  
  <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_valve_en.png" alt="admintab_valve" width="250px"/> <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_valve_2nd_en.png" alt="admintab_valve_2nd" width="250px"/>

  On the second page of each valve, it is possible to set the home mode, if it is not in mode "schedule".

  * Plug
  
  <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_plug_en.png" alt="admintab_plug" width="250px"/> <img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/admintab_plug_2nd_en.png" alt="admintab_plug_2nd" width="250px"/>

Each card has a second side on which technically properties are displayed. You can open this side by clicking the three dots in the bottom right corner.

### Functions
* Close

![Close](https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/close_message.png)

  This functionality closes the actual displayed message on the admin tab.

* Save changes
![Save](https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/save.png)

  This functionality transfers all changes from the valves to the cloud. The changes can be done by using the slider of each valve. 

* Home mode
![Home](https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/home.png)

  You can switch back to home mode of all rooms.

* API Refresh
![Refresh](https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/refresh_api.png)

  This functionality makes a refresh of all data using the Netatmo Energy API. It creates a homesdata and a homestatus request. 

* Refresh
![Refresh2](https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/refresh_cards.png)

  This functionality refresh all cards in the admin tab. 