

## Push notification architecture in React Native
![Push-notification.png](./public/PushNotificationArchitectureReactNative.png)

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
```
npm install @react-native-firebase/app @react-native-firebase/messaging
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

## Spring Boot Backend Setup for Sending Push Notifications
You will use Spring Boot on the backend to send push notifications via Firebase Admin SDK.

Add Firebase Admin SDK to your Spring Boot project
Add the following dependency in your pom.xml:
```
<dependency>
    <groupId>com.google.firebase</groupId>
    <artifactId>firebase-admin</artifactId>
    <version>8.1.0</version> <!-- Check for latest version -->
</dependency>
```

### Initialize Firebase Admin SDK in Spring Boot
Download the Firebase Admin SDK service account key from Firebase Console and place it in your resources folder.

Configure the Firebase SDK in your Spring Boot application:
```
import com.google.auth.oauth2.GoogleCredentials;
import com.google.firebase.FirebaseApp;
import com.google.firebase.FirebaseOptions;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

import java.io.FileInputStream;
import java.io.IOException;

@Configuration
public class FirebaseConfig {

    @Bean
    public FirebaseApp initializeFirebase() throws IOException {
        FileInputStream serviceAccount = new FileInputStream("path/to/serviceAccountKey.json");

        FirebaseOptions options = new FirebaseOptions.Builder()
                .setCredentials(GoogleCredentials.fromStream(serviceAccount))
                .build();

        return FirebaseApp.initializeApp(options);
    }
}
```
### Send Push Notification from Spring Boot
Create a service to send notifications using Firebase Admin SDK:
```
import com.google.firebase.messaging.FirebaseMessaging;
import com.google.firebase.messaging.Message;
import com.google.firebase.messaging.Notification;
import org.springframework.stereotype.Service;

@Service
public class PushNotificationService {

    public void sendPushNotification(String targetToken, String title, String body) {
        Message message = Message.builder()
                .setToken(targetToken)
                .setNotification(Notification.builder()
                        .setTitle(title)
                        .setBody(body)
                        .build())
                .build();

        try {
            String response = FirebaseMessaging.getInstance().send(message);
            System.out.println("Successfully sent message: " + response);
        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

## Test Push Notification
- Ensure your React Native app successfully registers the device with Firebase and gets the FCM token.
- Use that token in the Spring Boot backend to send the push notification.
- Test the push notifications by running both the backend and the React Native app.


## References
1. [React Native Firebase](https://rnfirebase.io/)
2. [Firebase documentation](https://firebase.google.com/docs/cloud-messaging)
3. [React Native Push Notifications npm](https://www.npmjs.com/package/react-native-push-notification)
4. [Firebase Admin SDK documentation](https://firebase.google.com/docs/admin/setup?platform=ios)
5. [Video Ref](https://www.youtube.com/watch?v=xcN5DB-LX3M)
6. [Notifee documentation](https://notifee.app/react-native/docs/integrations/fcm)
7. [For release with a Signed APK](https://stackoverflow.com/questions/34175416/how-to-use-offline-bundle-on-android-for-react-native-project)
