# Gitignore
```
node_modules/
coverage/
third-party/
npm-debug.log
package-lock.json


# misc
.vscode/
.nvm
.Trashes
*.log
*.iml
*.jsbundle
*.keystore


# Mobile
*.xcodeproj


# Gradle
!gradle-wrapper.jar


# Xcode
!**/*.xcodeproj
!**/*.pbxproj
!**/*.xcworkspacedata
!**/*.xcsettings
!**/*.xcscheme
*.pbxuser
!default.pbxuser
*.mode1v3
!default.mode1v3
*.mode2v3
!default.mode2v3
*.perspectivev3
!default.perspectivev3
xcuserdata
*.xccheckout
*.moved-aside
DerivedData
*.hmap
*.ipa
*.xcuserstate
project.xcworkspace


# Android
**/*.DS_Store
android/.idea
android/.gradle
android/build
android/local.properties
android/app/*.iml
android/app/my-release-key.keystore
android/app/build


# OS X
ios/build
ios/.DS_Store
```

***
<br />






# Application
I change Android `package` name to reflect our bundle identifier. In my case, I will use `io.beplus.udemy.fastlane`.

* Move `./android/app/src/main/java/com/udemyfastlane` to `./android/app/src/main/java/io/beplus/udemy/fastlane`
* Change **package** `com.udemyfastlane` to `io.beplus.udemy.fastlane` in `MainActivity.java` and `MyApplication.java`
* Change `package="com.udemyfastlane"` attribute in `AndroidManifest.xml` to `io.beplus.udemy.fastlane`
* Change `applicationId com.udemyfastlane` to `applicationId io.beplus.udemy.fastlane` in `app/build.gradle`
* For consistency reasons only, change `package = "com.mysimpleapp"` to `package = "io.beplus.udemy.fastlane"` in `app/BUCK`

Do the same for iOS project in Xcode.
