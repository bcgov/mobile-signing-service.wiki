## This covers the process of onboarding a new iOS app onto Apple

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
- Create app on App Store:
  - go to `App Store Connect` and create a new app with the correct bundle ID
  - assign the team with corresponding access to the app
- MSS signing access:
  - have the team login to https://mss.developer.gov.bc.ca/
  - go to SSO and update the user access
And there you go, should be all set!