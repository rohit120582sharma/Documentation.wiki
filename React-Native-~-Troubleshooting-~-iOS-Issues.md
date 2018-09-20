## No bundle url present
#### Option 1
* Uninstall the application from simulator
* `cd YOUR_PROJECT`
* Run `npm run ios`

#### Option 2
* Open a terminal window
* `cd YOUR_PROJECT/ios`
* Remove the build folder with `rm -r build`
* `cd YOUR_PROJECT`
* Run `npm run ios` again

<br />



## Unable to find utility 'instruments'
#### Error
```cmd
Found Xcode project TestProject.xcodeproj
xcrun: error: unable to find utility "instruments", not a developer   
tool or in PATH

Command failed: xcrun instruments -s
xcrun: error: unable to find utility "instruments", not a developer 
tool or in PATH
```

#### Solution
In Xcode, select Xcode menu, then Preferences, then Locations tab. Select your Xcode version from the dropdown and exit Xcode.

Reference [link](https://stackoverflow.com/questions/39778607/error-running-react-native-app-from-terminal-ios) for more details.

<br />



## 'rctbundleurlprovider.h' file not found
#### Error
"react-native-global-props appdelegate.m:12:9: 'rctbundleurlprovider.h' file not found"

#### Solution
Unlink react-native-global-props and build.

```cmd
react-native unlink react-native-global-props
```

Reference [link](https://github.com/Ajackster/react-native-global-props/issues/9) for more details.

