Open the adapter configuration screen 
### Login information
* home-id (got from example homesdata request - see "Execute sample request")
* Insert the necessary data from your Netatmo-Energy-APP
  * client-id 
  * client-secret-id
  * username
  * password
* activate the notifications as an optional feature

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

<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/settings_api_en.png" alt="settingsAPI" width="70%"/>
 
### Notifications
As an option you can activate the notification assistant. Therefore you have to activate the option "Enable / disable notifications" in the "Logon information" menu and do the setup for the notification service in the menu "notifications". You can get informations, warnings and errors.

<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/notification_en.png" alt="settingsAPI" width="70%"/>

Following services are available.
* Telegram
* E-mail
* Pushover
* WhatsApp
<img src="https://raw.githubusercontent.com/Homemade-Disaster/ioBroker.netatmo-energy/master/docs/img/notification_types_en.png" alt="settingsAPI" width="30%"/>

Insert the necessary contact information for the chosen notification service.
For each service you can setup following options:

* Notification style
  * Short notifications
    - get only short informations out of the adapter
  * Long notifications
    - get short informations and also additional informations (if available) out of the adapter
* message type
  * you can choose each combination of:
    * informations
    * warnings
    * errors
  * or you can disable the notifications by choosing "no notifications" 
* wait before sending
  * delay time in seconds before sending the notification using the selected notification type



