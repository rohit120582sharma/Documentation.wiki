[**Create React Native App**](https://github.com/react-community/create-react-native-app) is the easiest way to start building a new React Native application. It allows you to start a project without installing or configuring any tools to build native code

### References
* [https://alligator.io/react/roadmap-react-native-developer/](https://alligator.io/react/roadmap-react-native-developer/)
* [https://facebook.github.io/react-native/docs/getting-started.html](https://facebook.github.io/react-native/docs/getting-started.html)
* [https://swiftwithjustin.co/2018/06/24/a-swift-developers-react-native-experience/](https://swiftwithjustin.co/2018/06/24/a-swift-developers-react-native-experience/)

***
<br />







# Getting Start:
## Install Required Software
#### Install Xcode
> Install Xcode IDE is via the [Mac App Store](https://itunes.apple.com/us/app/xcode/id497799835?mt=12). You would require a `Apple Developer` account for this. If you don't have an account, first [create an account](https://appleid.apple.com/account).
>
> Installing Xcode will also install the iOS Simulator and all the necessary tools to build your iOS app.
>
> If you have already installed Xcode on your system, make sure it is version 8 or higher.

#### Command Line Tools
> You will also need to install the Xcode Command Line Tools. Open Xcode, then choose "Preferences..." from the Xcode menu. Go to the Locations panel and install the tools by selecting the most recent version in the **Command Line Tools** dropdown.

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN_XcodeCommandLineTools.png" />
</div>

#### Install Homebrew, Node, and Watchman
> First install Homebrew. You can skip below command if brew is already installed on your machine
> ```
> /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
> ```

> Then install Node.js which is a JavaScript runtime, to build your JavaScript code. Node comes with `npm`, which lets you install the other dependencies and tools. Make sure Node version is **8.3 or newer**.
> ```
> brew install node
> ```

> Then Watchman which is a file watcher from Facebook. This is used by React Native to figure out when your code changes and rebuild accordingly. It’s like having Xcode do a build each time you save your file.
> ```
> brew install watchman
> ```

#### Install Global Packages
> ```
> sudo npm install -g create-react-native-app
> sudo npm install -g react-native-cli
> ```



<br />

## Build Your App
#### Creating an App
> This will create a directory called my-app inside the current working directory. Inside my-app, this will generate the initial project structure and install all of its dependencies.
> ```
> create-react-native-app my-app
> cd my-app
> ```

#### Run your app via Expo
> This will start a development server for you.
> ```
> npm start
> ```
> Runs your app in development mode with an interactive prompt. To run it without a prompt, use the `--no-interactive` flag.
>
> Open it in the [Expo app](https://expo.io/) on your phone to view it. It will reload if you save edits to your files, and you will see build errors and logs in the terminal.

#### Eject
> If you need to build IPAs and APKs for publishing to the App Store and/or Play Store, you can either eject and build them yourself using Xcode and Android Studio.
> ```
> npm run eject
> ```

#### Build and run your app on iOS Simulator
> The command will automatically run your app on the iOS Simulator by default.
> ```
> npm run ios
> ```

<br />


