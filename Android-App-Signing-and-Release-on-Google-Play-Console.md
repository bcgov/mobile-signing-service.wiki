## New App
> please note that starting from August 2021, all new apps should be in `.aab` format instead of `.apk`. Considering that Google is providing a solid signing service for releases, there is no need for us to manage keys and to keep the signing and upload key identical. So we decided to hand over the upload key to app teams to manage. Should there be any team changes or compromised secret, app team should rotate the upload key asap!

## Setup Google Play for New App Release

Console Admin's responsibility:
- create a new app in Google Play Console
- gather Google account for app product owner(s) (at least one of them should be a gov employee)
- assign product owner(s) to be the `App release manager` for the app

App team's responsibility:
- App release manager should create the upload key, keep the `keystore and key` somewhere safe and share with a backup person
- Sign the app package with the upload key (for teams using react native, see steps here: https://docs.developer.gov.bc.ca/s/c4mifrtl1fal3c5rdpng/mobile-development)
- create a new internal release, upload app and verify info correctly filled
- once this is done, signing information (both upload and signing key) will be available on the `App Integrity` page


## Existing App
> we will start the process of migrating existing app teams from .apk to .aab, and encourage teams to leverage Google Signing Service. For now, most teams are still with MSS at https://mss.developer.gov.bc.ca/. Follow the instruction to continue signing your `.apk` package.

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
