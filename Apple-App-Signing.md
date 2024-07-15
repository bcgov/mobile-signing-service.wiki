# ARCHIVED JULY 2024, REFER TO [Mobile Developer Guild](https://developer.gov.bc.ca/docs/default/component/mobile-developer-guide/) instead.

## Onboarding a New iOS App onto Apple

### App team's responsibility:

#### Here are what we need from Application team

Provide the follow information about the application:
  - App name and description
  - Apple Account emails of Product Owner and Developers (or any team member that needs access to Apple console for this app)
  - Check if only production app is needed, or a QA/testing app profile is required as well
  - App bundle ID, should be in the form of `ca.bc.gov.<app_name>`
  - Any specific need for Apple services, such as push notification, associated domain, etc.

#### What teams will get from us:

We will handover the `signing key combo` to Product Owner and Technical Lead (application admin) in order to self-sign the app
  - the combo includes:
    - application provisioning profile (the `.mobileprovision` file)
    - application distribution certificate in keychain format (the `.p2` file)
    - the password to import the `.p2` keychain item (shared with you individually through direct message, see following section on how to setup your local xcode for signing!)
  - The cert will expire every year, or renewed when needed
  - It is required for *at least one BCGov employee* in the application team to manage this key and share the signing knowledge
  - App team should keep the cert and key somewhere safe and share with a backup person if needed
  - ***When a team or team member is no longer part of the project, please notify the [Developer Experience Team](mailto:Developer.Experience@gov.bc.ca) or in the [#devops-mobile-development channel on Rocketchat](https://chat.developer.gov.bc.ca/channel/devops-mobile-development) for off-boarding!*** The old certificate will be revoked and a new one will be sent to app teams for security purpose.

#### For teams - Steps to setup your xcode for local application signing

We assume that you have MacOS machine, that has Xcode and keychain installed:)

- make sure your Xcode is not outdated!
- import the keychain item using the password given, check in keychain certificates that there should be only one copy of it and it's valid! If not, delete the duplicated ones and re-import 
- install the provisioning profile by double clicking on it, no message will pop up if it's installed successfully. You can check that by looking into directory at `~/Library/MobileDevice/Provisioning\ Profiles`
- go to xcode app signing settings `Signing and Capabilities`:
  - Uncheck the box of `Automatically manage signing`
  - if this is for release only, uncheck 'All' and pick 'Release' instead to skip the need for a development certificate
  - pick the correct provisioning profile for app and use the correct certificate
  - if not found, repeat step 2 and 3 to make sure there is no duplication or missing component!
  - if things are configured correctly, you should see the team name now have the BCGov team ID there (the team name might be unknown but that's fine!) To check for team ID, you can open up the provisioning profile and find it there
  - if the team still doesn't show up, try to update CODE_SIGN_IDENTITY and PROVISIONING_PROFILE_SPECIFIER in `project.pbxproj` to the values that the new cert have (note that this information changes with a new cert)
  - now you are all set to start signing the app for distribution release!


### Developer Experience Team's responsibility:
- decide on the organization to create the app under, this depends on if it's a public app or enterprise app (distribution via airWatch MDMS)
- Create App ID:
  - go to `Certificates, Identifiers & Profiles`
  - add a new Identifiers with type `App IDs`
  - fill in the info provided by the team
- Create an app provisioning profile:
  - at the same page, add a new `Profiles`
  - for public app, select `App Store` for production distribution, `development` for QA/testing usage, `In House` for enterprise distribution
  - pick the correct App Bundle ID and certificate (this should be of type `iOS Distribution` and make sure it's the correct one by the expiration date)
  - once generated, download the profile and zip up with certificate to send to app team
  - ***NOTE:*** if the app needs specification for any services used, this should be done by the developer on their Xcode configs and uploaded as part of the app package
- Create app on App Store (this is only for public app, NOT for enterprise BCGov MDMS/Intune apps):
  - go to `App Store Connect` and create a new app with the correct bundle ID
  - assign the team with corresponding access to the app
- Generate the signing key combo for app:
  - Create signing key combo:
    - there is a distribute certificate per organization, teams will get the `certificate + key` as an Apple Keychain item (in p12 format). Developer/release manager will to be able to sign the app after importing the certificate keychain locally
    - if you are onboarding the team, you should have the cert with the keychain password
    - send the cert to app team, and send the keychain password via another way (MFA :))
    - also pay attention to any Apple Worldwide Developer Relations Intermediate Certificate Expiration, better to provide the updated cert to teams as well
    - (we are periodically rotating this cert to keep it fresh)
  - Package and distribute the signing key combo:
    - put the certificate keychain item (.p12) and mobile provisioning profile
    - zip it up then send the zip to the app team product owner and technical lead
    - include a link to this document as a How-To guide
    - ask them to reach out to through MSTeams or RocketChat direct message to get the password needed to import the certificate keychain item
- Developer team access:
  - product owner should be an `App Manager + Sales + Customer Support` for specific apps, and **WITHOUT access to manage certificates or reports**
  - team members should be `Developer` so as to make the BCGov Apple Team available on xCode when building and signing app 
And there you go, should be all set!

# Updating certificate and profiles periodically:

## Updating iOS provisioning profile
**Note** that we are working on setting this up automatically leveraging Xcode's feature to grab the new profile when signing apps. But there are some issue at the moment. So for now, there are the steps:

- look up for existing ones on Apple console, either update it or delete and generate a new one
- for MSS:
  - download the profile and copy over to agent
  - list existing profiles (usually found here `~/Library/MobileDevice/Provisioning\ Profiles`)
  - double click on the profile to install it
  - check on the file name of the newly installed profile, it would be the UUID
  - pass the new UUID to the app team so they can update the options.plist
- for self-sign:
  - download the profile and send to app team

## Updating distribution certificate
- go to the cert page for the correct org
- revoke the cert that you are about to update
- to create a new cert you can refer to this posting: https://github.com/bcgov/mobile-signing-service/wiki/Apple-App-Signing#updating-distribution-certificate or the following steps:
- create CSR (there is also instruction from Apple page):
  - open keychain -> Certificate Assistant -> Request a Certificate from a Certificate Authority
  - enter your email, cert name (should be meaningful) and save it to disk
  - a `CertificateSigningRequest.certSigningRequest` file will be generate
- upload the CSR for iOS distribution, then download the cert when it's generated
- install it and find it on keychain
- to export it:
  - select both cert and key, right click to export
  - provide a keychain password (keep this)
- then update all provisioning profiles that are bound to this cert
- when app teams see the old cert is expired/invalid, send out ***the new certificate plus application provisioning profiles***