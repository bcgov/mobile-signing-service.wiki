Hello teams!

If you are working on a BCGov mobile app, you've probably used the [Mobile Signing Service](https://mss.developer.gov.bc.ca/) at some point.

**THE NEWS** is that ~we are in the process of retiring this service~ we have retired the service as of August 17th 2022. Instead of using the signing service, you will receive a signing key combo and self-serve the signing process in the future!

Take a look at our [Miro Board](https://miro.com/app/board/o9J_lS6zlUI=/?invite_link_id=120064570090) for illustration of the signing process, please note it should be the `NEW` frames!

## Actions:

Please get ready on some Application and Team info. Once you have the following ready, please reach out to us **ASAP**:

* App name
* App bundle ID (if exists already)
* App product owner
  * A **product owner** will manage (or delegate) the application console access and releases, community with us about any important application changes, onboard and offboard team members
  * We require at leas one BCGov employee to be an application product owner
* List of team member contact information. This should include anyone that needs to access Apple or Google console.
  * Full name
  * Contact information
  * [Apple account](https://developer.apple.com/account) or [Google account](https://play.google.com/console/about/)
* Who will use this app (general public, internal government employees, contractors,...)?
  * The answer to this will dictate the distribution type and certificate type for the iOS app.
  * The distribution methods are:
    * App Store 
      * used to release an app to the general public
      * The user and client are the same person (user is the person who uses the app. The client is the person/entity that purchases the app)
    * In House/Enterprise
      * Proprietary apps built by internal developers for their employees. 
      * Deployed via MDM inTunes
      * Uses the enterprise certificate
      * TestFlight is NOT available for testing the app, as app distribution is outside of Apple
    * Custom App
      * Currently not available in our program. We are working on making this option available
      * Uses the AppStore for distribution, but the App is marked as “private”
      * The Client must be enrolled in the Apple Business Manager program
      * MDM is used to deploy apps
    * Unlisted
      * Distribute a limited audience/private app to managed and un-managed devices
      * Used when want to distribute app to 3rd parties affiliated with client (non employees, franchise employees, business partners and affiliates). These users are not part of the organization’s MDM
    * Ad Hoc
      * Used for testing on a limited number of test devices
    * TestFlight
      * Used for Beta Testing
      * Can have up to 10,000 Beta Testers
      * The app expires after 90 days
    * For more information, please see [Apple's distribution documentation](https://developer.apple.com/help/app-store-connect/manage-your-apps-availability/set-distribution-methods) and the video [App Distribution – From Ad-hoc to Enterprise](https://developer.apple.com/videos/play/wwdc2019/304/)
* Who will own the code, the vendor, or the ministry?
  * If the ministry will own the code, where will the code be stored?
* Please consider having an automated build/test/deploy (CI/CD) framework implemented as part of the project. This makes future releases easier and helps secure the Apple certificates.
* For enterprise apps, please also provide Application Deployment Details:
  * Estimated Distribution Volume: 1-1000, 1000-5000, 5000-10000, and so on
  * Distribution Method: Secure Website vs. MDM Deployment
  * App Security Mechanisms: Secure Authentication vs. VPN / Intranet Network Requirements
  * App Audience: Employees and/or Contract Employees

> typically we expect a team to have the following roles in addition to the Product Owner:
> - `Technical lead / DevOps` that manages the store appearance and description of the app with PO, also this is the person that manages the **application signing keys**
> - `Developers` that developer and upload application packages to Apple or Google
> - `Customer Supports` that reviews user feedbacks (this might be optional, totally depends on the team)
 

### If you are a New Team:
If you are a new team planning to develop and release a BCGov app, please schedule an onboarding meeting with Karl (karl.hardin@gov.bc.ca) and Monica (monica.granbois@gov.bc.ca) from the Developer Experience Team.

### If you are an Existing Team:
If your app is on Google Play or App Store already, please connect with us at [Rocket.Chat](https://chat.developer.gov.bc.ca/channel/devops-mobile-development)!


## Questions and Concerns?
Should you have any questions, feel free to reach out to the Developer Experience Team at [Developer.Experience@gov.bc.ca](mailto:Developer.Experience@gov.bc.ca). Thank you!