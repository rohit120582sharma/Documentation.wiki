# General
## NPM locking error
If you encounter an error such as npm WARN locking Error: EACCES while using the React Native CLI, try running the following:

```cmd
sudo chown -R $USER ~/.npm
sudo chown -R $USER /usr/local/lib/node_modules
```

<br />



## EACCES: permission denied
#### Error
```cmd
npm ERR! Error: EACCES: permission denied, access '/usr/local/lib/node_modules'
```

#### Solution
It is permission denied error (in iOS/Mac). Use sudo (superhero) prefix for permission.

<br />



## Error code ENOTFOUND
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

#### Solution
> Do clear/comment the below code from C:Users<user-name>\.npmrc file
> 
> ```
> proxy=http://proxy.corp.globant.com:3128/
> https-proxy=http://proxy.corp.globant.com:3128
> ```

<br />



## Port already in use
The React Native packager runs on port 8081. If another process is already using that port, you can either terminate that process, or change the port that the packager uses.

#### Terminating a process on port 8081
> Run the following command to find the `id` for the process that is listening on port 8081:
>
> ```cmd
> $ sudo lsof -i :8081
> ```
>
> Then run the following to terminate the process:
>
> ```cmd
> $ kill -9 <PID>
> ```

#### Using a port other than 8081
> You can configure the packager to use a port other than 8081 by using the port parameter:
>
> ```cmd
> $ react-native start --port=8088
> ```

You will also need to update your applications to load the JavaScript bundle from the new port.

<br />



## Cannot find module 'npmlog'
If you get an error like Cannot find module 'npmlog', try installing npm directly:

```cmd
curl -0 -L https://npmjs.org/install.sh | sudo sh
```

***
<br />
<br />
<br />







# Common build issues
## Unable to resolve module './node_modules/react-native/packager/...'

#### Fix this issue by creating `rn-cli.config.js` file in root directory:

```JavaScript
const Path = require('path');

module.exports = {
    getProjectRoots: () => [
      __dirname,
      Path.join(__dirname, "./src")
    ]
};
```

#### Install below modules and create `.babelrc` file in the root directory:

```Console
npm install --save-dev babel-preset-react-native babel-plugin-module-resolver
```

```JSON
{
    "presets": [
        "react-native",
        "babel-preset-react-native-stage-0/decorator-support"
    ],
    "plugins": [
        "transform-react-jsx-source",
        [
            "module-resolver",
            {
                "cwd": "babelrc",
                "root": ["./src"],
                "extensions": [
                    ".js",
                    ".ios.js",
                    ".android.js"
                ],
                "alias": {
                    "common": "./src/common",
                    "assets": "./src/assets",
                    "modules": "./src/modules",
                    "nav": "./src/nav",
                    "api.config": "./src/api.config"
                }
            }
        ]
    ]
}
```

#### Kill all running instances of the packager terminal window and reset the packager cache by restarting it with. Call each command in order:

```Console
react-native start -- --reset-cache
watchman watch-del-all
rm -rf /tmp/metro-bundler-cache-*
rm -rf /tmp/haste-map-react-native-packager-*
```

#### Still having issue, run `npm install module` in project directory

***
<br />
<br />
<br />







# iOS build issues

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

***
<br />
<br />
<br />







# Android build issues

## Android Studio : Configuration
#### Error
Configuration 'compile' is obsolete and has been replaced with 'implementation'. It will be removed at the end of 2018

I got this error after an update of Android Gradle plugin and Android Studio.

#### Solution
* Go to the build.gradle(module app)
* In the dependencies
* Now you have to ONLY replace the compile with implementation and testCompile with testImplementation

Reference [link](https://stackoverflow.com/questions/49567172/i-am-getting-error-configuration-compile-is-obsolete-and-has-been-replaced-wi/50620578#50620578) for details.

<br />



## Missing third party library linking
```cmd
react-native link react-native-navigation
react-native link react-native-vector-icons
react-native link react-native-splash-screen
react-native link react-native-device-info
react-native link react-native-linear-gradient
react-native link react-native-cookies
react-native unlink react-native-global-props
```

<br />



## Can't find symbol: NavigationReactPackage
* Resolved this issue by changing the import in `MainApplication.java`
* Previous: `import com.reactnativenavigation.NavigationReactPackage;`
* New: `import com.reactnativenavigation.bridge.NavigationReactPackage`

<br />



## Could not find com.android.tools.build:gradle:3.0.1
Reference [link](https://developer.android.com/studio/releases/gradle-plugin) for more details.

<br />



## 'adb not found' error
You might get the error “adb not found” when trying to run the app on an Android simulator or
device.

adb stands for [Android Debug Bridge](https://developer.android.com/studio/command-line/adb.html) and you may need to manually add it to your system PATH variable to ensure that you
can run the command from anywhere on your system.

#### Mac/ Linux
Please check the following thread to find detailed instructions on how to add adb as a globally
available command: [https://stackoverflow.com/questions/10303639/adb-command-not-found](https://stackoverflow.com/questions/10303639/adb-command-not-found)

