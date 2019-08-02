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

     It will ask you for select some options as well as well apple developer account details. 

     After this, it will create `fastlane directory` which contain the `Fastfile` and `Appfile` 

7. Next step to managing the code signing of the project. 

     Before that, you need to create one Git, Github or Bitbucket  private repo 

8.  We are using the `fastlane match` to manage the code signing part so everyone in a team can share and use this.  So execute 

      `$fastlane match init`

      It will ask for the git url so provide the url of the repository that you have created. This will create a Matchfile in your code. 

      You need to provide app identifier and apple develop-er username while executing this command. 

      `app_identifier "bundle.company.app"`

      `username "user@company.com"`

      (Either you can set it manually inside the MAtchfile)

9. Execute the next command which will create a certificate and provisioning profile for you.

     ` $ fastlane match appstore`

      And will push those certificates to git repository which we have set in Matchfile


10. Now you can program your lane inside Fastfile and excute that lane. 
     EX: I want to set beta release lane for my app. 

   `

     default_platform(:ios)
       platform :ios do
        desc "Push a new beta build to TestFlight"
        lane :beta do
             match(
                type: "appstore",
                # Use your own repository!
               git_url: "git@gitlab.com:fastlane.git"
                )
            increment_build_number(xcodeproj: "PROJECTNAME.xcodeproj")
            build_app(workspace: "PROJECTNAME.xcworkspace", scheme: "PROJECTNAME")
         upload_to_testflight
      end
    end`
          

You can set the different lane for release, snapshot and test.

10. Once you set the lane, Uncheck the automatically manage signing from Xcode Project target and select the newly created provisioning profile for _Signing(Debug)_ and _Signing(Release)_

       After that build the project and if there are any errors resolve it first. Also, create the app on iTunes connect if you have not created 

11. Now you are set to execute the lane by executing the following command

 `$ fastlane ios beta`

  This will create the archive build and will push it to your iTunes app. 

Reference: 

https://medium.com/@danielvivek2006/setup-fastlane-match-for-ios-6260758a9a4e
https://medium.com/react-native-training/fastlane-for-react-native-ios-android-app-devops-8ca85bee614e



 
   

 
