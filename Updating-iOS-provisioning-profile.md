Steps for `provisioning profile` updates:
- look up for existing ones on Apple account, either update it or delete and generate a new one
- download the profile and copy over to agent
- list existing profiles (usually found here `~/Library/MobileDevice/Provisioning\ Profiles`)
- double click on the profile to install it
- check on the file name of the newly installed profile, it would be the UUID
- pass the new UUID to the app team so they can update the options.plist
