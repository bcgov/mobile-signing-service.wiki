## Creating new app on Google Play Console
TBD

## Setting up signing service
TBD

### Configuring local environment for debugging

Requirements:
- install Java Runtime
- install Android SDK
- unlock `cicd` keychain and make sure you can find them with:
```
security find-generic-password -w -s keyAlias -a <key_account>
security find-generic-password -w -s keyPassword -a <key_account>
security find-generic-password -w -s keyStorePath -a <key_account>
```
  > note: 
  > 1. if cicd keychain does not have the apk keys, install them first
  > 1. if the apk-jks does not exist in the specific path, make sure to import them first
- test signing with an old apk
- test signing with a new apk (to verify new key generation works too)
