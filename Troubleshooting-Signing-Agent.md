Here are some comment issues and how to fix them:

### Connection issue with signing agent:
1. ssh to machine as admin account
2. `sudo reboot` machine


### Fix Apple account login issue:
1. Remove the account via Xcode’s preferences
2. Quit Xcode
3. In terminal, set the preference to not use the keychain service: `defaults write com.apple.dt.Xcode DVTDeveloperAccountUseKeychainService_2 -bool NO`
4. Re-open Xcode and re-add the account
5. ssh in as admin and sudo reboot
6. unlock keychain if needed

NOTE: May need to run a manual CLI build while SSHed in to trigger the the keychain unlock mechanics mentioned #6 above.
