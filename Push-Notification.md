# Push Notification Setup

## Setting Up Firebase Cloud Messaging (FCM)

Firebase Cloud Messaging (FCM) is commonly used for push notifications. You will configure FCM in your React Native app.
Steps:
- Go to the Firebase Console.
- Create a new project.
- Add your Android app to the Firebase project.
- Download the google-services.json file and place it in your React Native project at android/app/.
- Add Firebase dependencies in your android/build.gradle and android/app/build.gradle.
### android/build.gradle:
``` 
buildscript {
  dependencies {
    //...
    classpath 'com.google.gms:google-services:4.3.10' // add this
   //...
  }
}
```
### android/app/build.gradle:
```
apply plugin: 'com.google.gms.google-services' // add this at the bottom

dependencies {
    implementation 'com.google.firebase:firebase-messaging:23.0.0' // add Firebase Messaging SDK
}

```

##  Install Firebase SDK for React Native
```npm install @react-native-firebase/app @react-native-firebase/messaging
```

## Set Up React Native FCM Configuration
```
import messaging from '@react-native-firebase/messaging';
import { useEffect } from 'react';
import { Alert } from 'react-native';

const App = () => {

  useEffect(() => {
    // Request permission to receive notifications
    const requestUserPermission = async () => {
      const authStatus = await messaging().requestPermission();
      const enabled =
        authStatus === messaging.AuthorizationStatus.AUTHORIZED ||
        authStatus === messaging.AuthorizationStatus.PROVISIONAL;
      
      if (enabled) {
        console.log('Authorization status:', authStatus);
      }
    };

    requestUserPermission();

    // Listen for messages when the app is in foreground
    const unsubscribe = messaging().onMessage(async remoteMessage => {
      Alert.alert('A new FCM message arrived!', JSON.stringify(remoteMessage));
    });

    return unsubscribe;
  }, []);

  return (
    // Your main app UI
  );
};

export default App;
```