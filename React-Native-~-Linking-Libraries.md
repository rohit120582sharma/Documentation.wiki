## Introduction
All the libraries we ship with React Native live on the Libraries folder in the root of the repository. Some of them are pure JavaScript, and you only need to require it. Other libraries also rely on some native code, in that case you'll have to add these files to your app, otherwise the app will throw an error as soon as you try to use the library.


#### Libraries
* [React-Native-Device-Info](https://www.npmjs.com/package/react-native-device-info) library for device information
* [React-Native-Cookies](https://www.npmjs.com/package/react-native-cookies) library for managing Cookie
* [React-Native-Navigation](https://www.npmjs.com/package/react-native-navigation) library for mobile navigation
* [React-Native-Vector-Icons](https://www.npmjs.com/package/react-native-vector-icons) library for vector icons
* [React-Native-Linear-Gradient](https://www.npmjs.com/package/react-native-linear-gradient) library for gradient background
* [React-Native-Splash-Screen](https://www.npmjs.com/package/react-native-splash-screen) library to hide and show the splash screen programatically
* [React-Native-Languages](https://www.npmjs.com/package/react-native-languages) library to translate your app
* [React-Native-Code-Push](https://www.npmjs.com/package/react-native-code-push) library to add dynamic update experience
* [React-Native-Firebase](https://www.npmjs.com/package/react-native-firebase) library to connect to Firebase cloud for Analytics, Crashlytics etc.

***
<br />







## Automatic linking
#### Install a library with native dependencies:

```Console
npm install <library-with-native-dependencies> --save
```

#### Link your native dependencies:

```Console
react-native link <library-with-native-dependencies>
```

Done! Library with native dependencies should be successfully linked to your iOS/Android project.

***
<br />







## Manual linking for iOS
If the library has native code, there must be a `.xcodeproj` file inside it's folder. Drag this file to your project on Xcode (usually under the `Libraries` group on Xcode);

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN_Xcode_Library.png" />
</div>
<br />

Click on your main project file (the one that represents the `.xcodeproj`) select `Build Phases` and drag the static library from the`Products` folder inside the`Library` you are importing to `Link Binary With Libraries`

<div align="center">
<img src="https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/RN_Xcode_Library_1.png" />
</div>
<br />

If you do need to call it from native, then we need to know the library's headers. To achieve that you have to go to your project's file, select `Build Settings` and search for `Header Search Paths`. There you should include the path to your library. (This documentation used to recommend using `recursive`, but this is no longer recommended, as it can cause subtle build failures, especially with CocoaPods.)

