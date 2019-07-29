# React-native Fastlane Integrations: 
## Steps to integrate fastlane 

1. Install Fastlane

     ` $ gem install fastlane
 `
> Sometimes you might need to run this command as administrator (super) user. (`$ sudo gem install fastlane
`)
## For iOS 
2. Set all app icons 
 
3. Add the following key to Info.plist.

   ` <key>ITSAppUsesNonExemptEncryption</key>`

	`<false/>`
4. Make sure your app bundle identifier is set properly as well as check for the version number and build code.

5. Set your release code signing certificate to iOS Distribution. 

    ` Build Settings-> Code Signing -> Release -> Select iOS Distribution.`

6. Init the fastlane config file inside the ios directory. 

   `cd ios`

   `fastlane init`

7. 

 
