Welcome to the niha-iot-android-notification-sdk wiki!

##### Vinay/Shylu: Mobile
###### niha-android-notification-sdk ?
* research on open source server side solution like urban airship
* Urban Airship?
* GCM, Firebase with our own Server
* Custom, push notification messages 
* localization support
* Security?
* Config file (Client secret key and Server Id, etc….)
* Captures the data for analytics
* Proper logging (Enable/disable)
* Java library able to add as a Android gradle dependency 
* config.properties in assets
* Able to register for the notification on start of the app

##### Java library flow
* as a gradle dependdency
* able to download from gradle repo
* Read properties from .Properties file
* Implement Service class- Start service on first time application starts.
* Create Notification object from incoming message payload from the server
* Service should able to establish connection to niha notification Server 
* Support Google Cloud messaging



