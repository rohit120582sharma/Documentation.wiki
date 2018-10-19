# Installing dependencies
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
> sudo npm install -g react-native-cli
> ```

***
<br />







# Build Your App
#### Create an App / Setup and existing App
> This will create a directory called AwesomeProject inside the current working directory. Inside AwesomeProject, this will generate the initial project structure and install all of its dependencies.
> ```
> react-native init AwesomeProject
> ```
> 
> ```
> cd <project-name>
> npm install
> ```

#### Linking third-party libraries
> Some library are pure JavaScript, and you only need to require it. Other libraries also rely on some native code, in that case you'll have to add these files to your app.
> ```
> react-native link <library-name>
> ```


#### Run your app
> This will run new app in the iOS Simulator shortly.
> ```
> cd AwesomeProject
> react-native run-ios
> ```
> react-native run-ios is just one way to run your app. You can also run it directly from within Xcode or [Nuclide](https://nuclide.io/).

#### If you get an error when launching your app, please try these commands:
> ```
> npm install --save-dev @babel/core
> npm install --save-dev @babel/runtime
> ```
> Thereafter, try running the app again (=> `react-native run-ios`). If that fails, simply run it again - the first run does some initialization work.

<br />


