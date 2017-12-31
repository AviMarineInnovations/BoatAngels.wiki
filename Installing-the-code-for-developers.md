1. Clone the code
2. Go to [Firebase](https://console.firebase.google.com/) select\create your project, get a google-services.json file and put it inside the app folder. [Guide](https://support.google.com/firebase/answer/7015592?authuser=0) to generating google-services.json file
3. Build variants:
   The application now has 3 Build variants (dev, stage, release). 
   Each build variant is configured with a different application id: in.avimarine.boatangels.dev, in.avimarine.boatangels.stage & in.avimarine.boatangels
   Because of that when using firebase, one needs to add three different applications to the same project (or use 3 different projects in firebase) and put the appropriate google-services.json in the proper directory.
   Make sure to use the correct application id for each variant: in.avimarine.boatangels.dev or in.avimarine.boatangels.stage or in.avimarine.boatangels

   for instance the dev google-services.json goes into \app\src\dev\ folder etc.
   This allows to have different DB for different flavor of the app.
4. to choose the required flavor:

[[images/flavours.png]]


