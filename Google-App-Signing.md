# ARCHIVED JULY 2024, REFER TO [Mobile Developer Guild](https://developer.gov.bc.ca/docs/default/component/mobile-developer-guide/) instead.

## Setup Google Play for New App Release

### Developer Experience Team's responsibility:
- create a new app in Google Play Console
- gather Google account for team members:
  - at least one of them should be a gov employee
  - contractor membership set to expire at March 31 next year
- create the access group for the app before inviting the users in:
  - `Admin`: with full access to manage this app
  - `Release`: with access to Release and Store Presents
  - `Report`: with access to Financial data and User feedback
- assign the users to the corresponding groups

### App team's responsibility:
- App release manager should create the upload key, keep the `keystore and key` somewhere safe and share with a backup person
- Sign the app package with the upload key (for teams using react native, see [steps here](https://github.com/bcgov/mobile-signing-service/wiki/Google-Singing-for-React-Native-Application))
- make sure to use Google Signing Service for release key! (release key is unique and permanent for your application, so use Google's service instead of keeping it locally)
- create a new internal release, upload app and verify info correctly filled
- once this is done, signing information (both upload and signing key) will be available on the `App Integrity` page


> Note: please note that starting from August 2021, all new apps should be in `.aab` format instead of `.apk`.

