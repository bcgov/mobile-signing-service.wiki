# ARCHIVED JULY 2024, REFER TO [Mobile Developer Guild](https://developer.gov.bc.ca/docs/default/component/mobile-developer-guide/) instead.

Here are some comment issues and how to fix them:

### Connection issue with signing agent:
1. ssh to machine as admin account
1. `sudo reboot` machine


### Fix Apple account login issue:
1. Remove the account via Xcode’s preferences
1. Quit Xcode
1. In terminal, set the preference to not use the keychain service: `defaults write com.apple.dt.Xcode DVTDeveloperAccountUseKeychainService_2 -bool NO`
1. Re-open Xcode and re-add the account
1. ssh in as admin and sudo reboot
1. unlock keychain if needed
> May also need to run a manual build via SSH to trigger the password unlock workflow in the UI. `xcodebuild           -allowProvisioningUpdates           -exportArchive           -archivePath "<path_to_app>.xcarchive"           -exportPath "<export_path_to_app>"            -exportOptionsPlist "<path_to_plist>/options.plist"`

### iOS provisioning profile issue:
1. go to the profile path and delete all of the existing ones (UUID will stay the same for the same profile)
1. open xcode -> preference -> accounts -> select the correct organization -> download all profiles
1. verify profiles are installed at the path all good
1. run `xcodebuild           -allowProvisioningUpdates           -exportArchive           -archivePath "<path_to_app>.xcarchive"           -exportPath "signed/app"            -exportOptionsPlist "<path_to_plist>/options.plist"` to verify app signing works
1. if getting `Team "xxx" does not have permission to create "iOS App Store" provisioning profiles.`, click open the app at `<path_to_app>.xcarchive` and manually distribute the app (use enterprise distribution for testing)

### Manually sign an iOS package:
- download the xarchive file onto signing agent
- show it in finder, right click to show package content, then check the option.plist file exists
- double click on the xarchive to open with Xcode
- make sure it's the right app, and then click on distribute app
- verify the generate ipa works

### Debug Android Signing Issue:
Configuring local environment for debugging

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


### Configure DNS:
1. ssh to machine as admin account
1. `sudo networksetup -setdnsservers Ethernet 142.34.132.200 142.34.132.202`


### Temporary Issue:

Currently the agent does not seem to be able to access the keychain with the Apple credentials for updating the provisioning profile. As a work-around the agent is manually being started:

1. Stop the launch daemon:
`sudo launchctl unload /Library/LaunchDaemons/ca.bc.gov.developer.signing-agent.plist`
2. Manually run the agent:
`npm run build && npm start`

The automatic start of the agent can be resumed with:
`sudo launchctl load -w /Library/LaunchDaemons/ca.bc.gov.developer.signing-agent.plist`

Once implemented it will start on reboot. This file ^ exits in the repo for viewing as needed.