# ARCHIVED JULY 2024, REFER TO [Mobile Developer Guild](https://developer.gov.bc.ca/docs/default/component/mobile-developer-guide/) instead.

Apple's distribution methods are:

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
  * Can have up to 10,000 external beta testers and 100 internal testers
  * The app expires after 90 days

For more information, please see [Apple's distribution documentation](https://developer.apple.com/help/app-store-connect/manage-your-apps-availability/set-distribution-methods) and the video [App Distribution – From Ad-hoc to Enterprise](https://developer.apple.com/videos/play/wwdc2019/304/)