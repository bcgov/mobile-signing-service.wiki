## New App
> please note that starting from August 2021, all new apps should be in `.aab` format instead of `.apk`. Considering that Google is providing a solid signing service for releases, there is no need for us to manage keys and to keep the signing and upload key identical. So we decided to hand over the upload key to app teams to manage. Should there be any team changes or compromised secret, app team should rotate the upload key asap!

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
- Sign the app package with the upload key (for teams using react native, see steps here: https://docs.developer.gov.bc.ca/s/c4mifrtl1fal3c5rdpng/mobile-development)
- create a new internal release, upload app and verify info correctly filled
- once this is done, signing information (both upload and signing key) will be available on the `App Integrity` page


## Existing App
> we will start the process of migrating existing app teams from .apk to .aab, and encourage teams to leverage Google Signing Service. For now, most teams are still with MSS at https://mss.developer.gov.bc.ca/. Follow the instruction to continue signing your `.apk` package.
