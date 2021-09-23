## Onboarding a New iOS App onto Apple

- discuss with Application team on the new app and collect the following info:
  - App name and description
  - Check if only production app is needed, or a QA/testing app profile is required as well
  - App bundle ID, should be in the form of `ca.bc.gov.<app_name>`
  - Any specific need for Apple services, such as push notification, associated domain, etc.
- Go to Apple Developer Console and login to the admin account
- Create App ID:
  - go to `Certificates, Identifiers & Profiles`
  - add a new Identifiers with type `App IDs`
  - fill in the info provided by the team
- Create an app provisioning profile:
  - at the same page, add a new `Profiles`
  - for public app, select `App Store` for production distribution, `Ad Hoc` for enterprise distribution, `development` for QA/testing usage
  - pick the correct App ID and certificate
  - OPTIONAL: once generated, download the profile and install on signing agent
  - ***NOTE:*** if the app needs specification for any services used, this should be done by he developer on their Xcode configs and uploaded as part of the app package
- Create app on App Store:
  - go to `App Store Connect` and create a new app with the correct bundle ID
  - assign the team with corresponding access to the app
- MSS signing access:
  - have the team login to https://mss.developer.gov.bc.ca/
  - go to SSO and update the user access by assigning to the user group
- Developer team access:
  - production owner should be the `app manager`, who can further manage team access later on
  - team members should be `developer` so as to make the bcgov team available on xcode when build app 
And there you go, should be all set!

## Updating iOS provisioning profile
**Note** that we are working on setting this up automatically leveraging Xcode's feature to grab the new profile when signing apps. But there are some issue at the moment. So for now, there are the steps:

- look up for existing ones on Apple account, either update it or delete and generate a new one
- download the profile and copy over to agent
- list existing profiles (usually found here `~/Library/MobileDevice/Provisioning\ Profiles`)
- double click on the profile to install it
- check on the file name of the newly installed profile, it would be the UUID
- pass the new UUID to the app team so they can update the options.plist