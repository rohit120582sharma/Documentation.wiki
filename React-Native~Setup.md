[Create React Native App](https://github.com/react-community/create-react-native-app) is the easiest way to start building a new React Native application. It allows you to start a project without installing or configuring any tools to build native code

### References
* [https://facebook.github.io/react-native/docs/getting-started.html](https://facebook.github.io/react-native/docs/getting-started.html)
* [https://swiftwithjustin.co/2018/06/24/a-swift-developers-react-native-experience/](https://swiftwithjustin.co/2018/06/24/a-swift-developers-react-native-experience/)

#### Mobile features
* [https://onesignal.com/what-are-push-notifications](https://onesignal.com/what-are-push-notifications)
* [https://github.com/rebeccahughes/react-native-device-info](https://github.com/rebeccahughes/react-native-device-info)

#### UI
* [https://github.com/crazycodeboy/react-native-splash-screen](https://github.com/crazycodeboy/react-native-splash-screen)
* [https://react-native-training.github.io/react-native-elements/](https://react-native-training.github.io/react-native-elements/)
* [https://github.com/react-native-community/react-native-modal](https://github.com/react-native-community/react-native-modal)

#### Navigation
* [https://wix.github.io/react-native-navigation](https://wix.github.io/react-native-navigation)

#### Trouble Shooting
* [https://www.bugsnag.com/](https://www.bugsnag.com/)
* [https://facebook.github.io/react-native/docs/troubleshooting](https://facebook.github.io/react-native/docs/troubleshooting)

***
<br />







## Mac Steps:
### Install Xcode
Install Xcode IDE is via the [Mac App Store](https://itunes.apple.com/us/app/xcode/id497799835?mt=12). You would require a `Apple Developer` account for this. If you don't have an account, first [create an account](https://appleid.apple.com/account).

Installing Xcode will also install the iOS Simulator and all the necessary tools to build your iOS app.

If you have already installed Xcode on your system, make sure it is version 8 or higher.


### Command Line Tools
You will also need to install the Xcode Command Line Tools. Open Xcode, then choose "Preferences..." from the Xcode menu. Go to the Locations panel and install the tools by selecting the most recent version in the Command Line Tools dropdown.

<div align="center">
	<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN_XcodeCommandLineTools.png" />
</div>


### Install Homebrew
You can skip below command if brew is already installed on your machine
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```


### Install Node and Watchman
```
brew install node
brew install watchman
```
Node comes with `npm`, which lets you install the other dependencies and tools. Make sure Node version is **8.3 or newer**.


### Install global packages
```
sudo npm install -g create-react-native-app
sudo npm install -g react-native-cli
```


### Creating an App
This will create a directory called my-app inside the current working directory. Inside my-app, this will generate the initial project structure and install all of its dependencies.
```
create-react-native-app my-app
cd my-app
```


### Run your app via Expo
This will start a development server for you.

```
npm start
```
Runs your app in development mode with an interactive prompt. To run it without a prompt, use the `--no-interactive` flag.

Open it in the [Expo app](https://expo.io/) on your phone to view it. It will reload if you save edits to your files, and you will see build errors and logs in the terminal.


### Eject
If you need to build IPAs and APKs for publishing to the App Store and/or Play Store, you can either eject and build them yourself using Xcode and Android Studio.
```
npm run eject
```


### Build and run your app on iOS Simulator
The command will automatically run your app on the iOS Simulator by default.
```
npm run ios
```

***
<br />







## Trouble shooting
### Cannot find module 'npmlog'
```
If you get an error like Cannot find module 'npmlog', try installing npm directly: curl -0 -L https://npmjs.org/install.sh | sudo sh.
```


### EACCES: permission denied
```
npm ERR! Error: EACCES: permission denied, access '/usr/local/lib/node_modules'
```
It is permission denied error (in iOS/Mac). Use `sudo` (superhero) prefix for permission.


### Error code ENOTFOUND
```
error code ENOTFOUND
18 error errno ENOTFOUND
19 error network request to https://registry.npmjs.org/create-react-native-app failed, reason: getaddrinfo ENOTFOUND proxy.corp.globant.com proxy.corp.globant.com:3128
20 error network This is a problem related to network connectivity.
20 error network In most cases you are behind a proxy or have bad network settings.
20 error network
20 error network If you are behind a proxy, please make sure that the
20 error network 'proxy' config is set properly.  See: 'npm help config'
```
+ clear/comment the below code from C:\Users\<user-name>\.npmrc file
```
proxy=http://proxy.corp.globant.com:3128/
https-proxy=http://proxy.corp.globant.com:3128
```


### Unable to find utility 'instruments'
```
Found Xcode project TestProject.xcodeproj
xcrun: error: unable to find utility "instruments", not a developer   
tool or in PATH

Command failed: xcrun instruments -s
xcrun: error: unable to find utility "instruments", not a developer 
tool or in PATH
```
In Xcode, select Xcode menu, then Preferences, then Locations tab. Select your Xcode version from the dropdown and exit Xcode.

Refer [link](https://stackoverflow.com/questions/39778607/error-running-react-native-app-from-terminal-ios) for more details


