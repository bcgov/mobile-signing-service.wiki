Here are some comment issues and how to fix them:

### Connection issue with signing agent:
1. ssh to machine as admin account
2. `sudo reboot` machine


### Fix Apple account login issue:
1. Remove the account via Xcode’s preferences
1. Quit Xcode
1. In terminal, set the preference to not use the keychain service: `defaults write com.apple.dt.Xcode DVTDeveloperAccountUseKeychainService_2 -bool NO`
1. Re-open Xcode and re-add the account
1. ssh in as admin and sudo reboot
1. unlock keychain if needed
