1. Clone the code
2. Go to [Firebase](https://console.firebase.google.com/) select\create your project, get a google-services.json file and put it inside the app folder. [Guide](https://support.google.com/firebase/answer/7015592?authuser=0) to generating google-services.json file
3. openweathermap Appid - create a file named keys.xml in \res\values folder. add the following to the file:

`<?xml version="1.0" encoding="utf-8"?>
 <resources>
   <string name="OPENWEATHERMAPAPPID">YOUR_ID</string>
 </resources>`

Where YOUR_ID is the app id obtained [here](http://www.openweathermap.com/appid#get)
**Make sure not to push the file to GIT**

4. Build variants:
   The application now has 3 Build variants (dev, stage, release). 
   Each build variant is configured with a different application id: in.avimarine.boatangels.dev, in.avimarine.boatangels.stage & in.avimarine.boatangels
   Because of that when using firebase, one needs to add three different applications to the same project (or use 3 different projects in firebase) and put the appropriate google-services.json in the proper directory.
   Make sure to use the correct application id for each variant: in.avimarine.boatangels.dev or in.avimarine.boatangels.stage or in.avimarine.boatangels

   for instance the dev google-services.json goes into \app\src\dev\ folder etc.
   This allows to have different DB for different flavor of the app.
5. to choose the required flavor:

[[images/flavours.png]]

6.Doorbell API_KEY-  add to a keys.xml file in \res\values this lines:

`<?xml version="1.0" encoding="utf-8"?>
 <resources>
   <string name="DOORBELL">YOUR_ID</string>
 </resources>`


