Get rid of extra permissions with setSkipBroker

Logcat shows warnings whenever you use the O365 SDK. You have to add the following permissions to the manifest:

* GET_ACCOUNTS 
* USE_CREDENTIALS 
* MANAGE_ACCOUNTS 

Or use the following code:
`AuthenticationSettings.INSTANCE.setSkipBroker(true);` 
