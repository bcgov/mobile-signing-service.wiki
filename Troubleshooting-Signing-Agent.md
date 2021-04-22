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

### Configure DNS:
1. ssh to machine as admin account
1. `sudo networksetup -setdnsservers Ethernet 142.34.132.200 142.34.132.202`
