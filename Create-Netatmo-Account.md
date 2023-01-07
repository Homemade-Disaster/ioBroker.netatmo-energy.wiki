# Create Netatmo account

* Create your own account at https://auth.netatmo.com/de-de/access/signup
  * Login in site https://dev.netatmo.com/apidocumentation/energy
  * Create your own APP by clicking your account (top left), and press button "Create"
  * Fill out the form with your data
After you save the form, you will get the necessary connection information except your home-id. 
The home-id can be shown by creating a sample API request (homesdata) at the API homepage from Netatmo (https://dev.netatmo.com/apidocumentation/energy). On this homepage, execute the sample request homesdata.

## Execute sample request 
* Select "GET homesdata" 
  * Choose "Try it out" 
  * Press button "EXECUTE / HOMESDATA"
`you will get a response including your home id which is necessary for the adapter configuration`
