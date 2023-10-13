Open the adapter configuration screen 
### Login information
* home-id (got from example homesdata request - see "Execute sample request")
* Insert the necessary data from your Netatmo-Energy-APP
  * client-id 
  * client-secret-id
  * authenticate your Netatmo APP using "Authenticate with Netatmo".
* activate the notifications as an optional feature
* activate the sensor actions as an optional feature

[![Translation status](https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/settings_login_en.png)]
<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/settings_login_en.png" alt="settingsLogin" width="70%"/>
<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/settings_login_en.png" alt="settingsLogin" width="70%"/>

### API Settings
Choose optional features if you need.
* apply temperature immediately
  * send API request after changing "SetTemp" object in the room-structure
* read API states immediately
  * send API homesdata and API homestatus request after sending changes to the API
* Refresh states every x seconds
  * permanent refresh of the API data in seconds 
    * 0 = deactivate the permanent refresh

<img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/settings_api_en.png" alt="settingsAPI" width="70%"/>
 
### Notifications
As an option, you can activate the notification assistant. Therefore, you have to activate the option "Enable / disable notifications" in the "Logon information" menu and do the setup for the notification service in the menu "notifications". You can get information, warnings and errors.

<img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/notification_en.png" alt="notifications" width="70%"/>

The following services are available.
* Telegram
* E-mail
* Pushover
* WhatsApp
* Signal
<img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/notification_types_en.png" alt="notification_types" width="30%"/>

Insert the necessary contact information for the chosen notification service.
For each service, you can set up the following options:

* Notification style
  * Short notifications
    - get only short information's out of the adapter
  * Long notifications
    - get short information's and also additional information's (if available) out of the adapter
* message type
  * you can choose each combination of:
    * information's
    * warnings
    * errors
  * or you can disable the notifications by choosing "no notifications" 

It is possible to test the connection to the notification service by pressing the button "SEND TEST NOTIFICATION". You have to save all notification configurations before you can use this function.

### Messages
You can send messages depending on status changes of specific states. The messages can be defined by yourself.
<img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/messages_en.png" alt="messges" width="70%"/>

### Sensor actions
In the table, you can react to the "window_open" attribute per room. The status of the respective window sensors can trigger an action when changing, which is to be entered here. It is possible to select all sensors, which are boolean. This means that external sensors can also be integrated.

The following actions can be triggered:

- Set temperature
- Set Home-Mode
- Set heating mode
  - Frost guardian
  - Away from home
  - Normal
- Activate heating plan
  - you can take each existing heating plan from your Netatmo-Energy App

The temperature of a valve can thus be set when opening or closing a window/door. By entering a delay time (in seconds), the stored action is executed with a delay. If the triggering sensor is changed again within the delay time, the pending actions are not carried out.

<img src="https://github.com/Homemade-Disaster/ioBroker.netatmo-energy/raw/master/docs/img/sensors_en.png" alt="sensors" width="70%"/>