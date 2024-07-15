# ARCHIVED JULY 2024, REFER TO [Mobile Developer Guild](https://developer.gov.bc.ca/docs/default/component/mobile-developer-guide/) instead.

## Prerequisite
In order to be able to manage app upload key, you need to be setup for Google to manage the app signing key. 

To check, from the Google Play Console navigate to Setup -> App Integrity

![](https://github.com/bcgov/mobile-signing-service/blob/master/wiki-page-assets/react-native-1.1.png)

You should then see something like this under Play App Signing.

![](https://github.com/bcgov/mobile-signing-service/blob/master/wiki-page-assets/react-native-1.2.png)

## Generate Upload Key

Generate an upload key by running the command:
`keytool -genkeypair -v -storetype PKCS12 -keystore your-upload-key-name.keystore -alias your-upload-key-alias -keyalg RSA -keysize 2048 -validity 10000`

Replace your-upload-key-name and your-upload-key-alias with your preferred upload key name.

Command above will generate a key that is valid for 10000 days, adjust as needed. 

You will need to remember the name to the key alias. 

Output will look similar to:

![](https://github.com/bcgov/mobile-signing-service/blob/master/wiki-page-assets/react-native-2.1.png)

Alternatively, you can [generate an upload from Android Studio](https://developer.android.com/studio/publish/app-signing#generate-key).

## Modify Gradle Files and Sign Release

Now that we got the upload key generated we need to modify the gradle files to have a release config for production builds. The configuration below relies on a .env file that stores:

* KEYSTORE={fileNameFromAbove}.keystore
* KEY_ALIAS={alias-from-above}
* STORE_PASSWORD={password-from-above}
* KEY_PASSWORD={password-from-above}

> MAKE SURE NOT TO COMMIT THE .ENV FILE

On the file build.gradle add a **release** config under signing config:

```javascript
signingConfigs {
        debug {
            storeFile file('debug.keystore')
            storePassword 'android'
            keyAlias 'androiddebugkey'
            keyPassword 'android'
        }
        release {
            // We can leave these in environment variables
            storeFile file("$System.env.KEYSTORE")
            keyAlias "$System.env.KEY_ALIAS"
            storePassword "$System.env.STORE_PASSWORD"
            keyPassword "$System.env.KEY_PASSWORD"
        }
    }
```

Additionally, we need to tell Gradle to use our new config for release builds:

```js
    buildTypes {
        debug {
            signingConfig signingConfigs.debug
        }
        release {
            // Using release from above
            signingConfig signingConfigs.release
        }
    }
```

Alternatively, you can [sign your release from Android Studio](https://developer.android.com/studio/publish/app-signing#sign_release).

## Build and Upload

Now that we got Gradle setup, we can run from the Android folder:

`./gradlew bundleRelease assembleRelease`

If everything goes well, you will see something like:

![](https://github.com/bcgov/mobile-signing-service/blob/master/wiki-page-assets/react-native-4.1.png)

You will then find a .aab build under app/build/outputs/bundle/release

Navigate to the Google Play Console, and select the app for which you just build a release. Then select Internal Testing -> Edit Release -> Drag and drop the .aab bundle.

![](https://github.com/bcgov/mobile-signing-service/blob/master/wiki-page-assets/react-native-4.2.png)

Google will then give you more info on your app and will present any warning or errors you need to address. Once all that is done, and you start internal testing you will be able to see them under Releases. 

![](https://github.com/bcgov/mobile-signing-service/blob/master/wiki-page-assets/react-native-4.3.png)

For any future releases, you will just need to update the build number, rebuild using Gradle, and upload to Google.