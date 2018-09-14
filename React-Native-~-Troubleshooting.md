## NPM locking error
If you encounter an error such as npm WARN locking Error: EACCES while using the React Native CLI, try running the following:

```cmd
sudo chown -R $USER ~/.npm
sudo chown -R $USER /usr/local/lib/node_modules
```
<br />




## Port already in use
The React Native packager runs on port 8081. If another process is already using that port, you can either terminate that process, or change the port that the packager uses.


#### Terminating a process on port 8081
Run the following command to find the id for the process that is listening on port 8081:

```cmd
$ sudo lsof -i :8081
```

Then run the following to terminate the process:

```cmd
$ kill -9 <PID>
```

#### Using a port other than 8081
You can configure the packager to use a port other than 8081 by using the port parameter:

```cmd
$ react-native start --port=8088
```

You will also need to update your applications to load the JavaScript bundle from the new port.

<br />




## Cannot find module 'npmlog'
If you get an error like Cannot find module 'npmlog', try installing npm directly:

```cmd
curl -0 -L https://npmjs.org/install.sh | sudo sh
```
<br />




## EACCES: permission denied

```cmd
npm ERR! Error: EACCES: permission denied, access '/usr/local/lib/node_modules'
```

It is permission denied error (in iOS/Mac). Use sudo (superhero) prefix for permission.

<br />




## Error code ENOTFOUND

```cmd
error code ENOTFOUND
18 error errno ENOTFOUND
19 error network request to https://registry.npmjs.org/create-react-native-app failed, reason: getaddrinfo ENOTFOUND proxy.corp.globant.com proxy.corp.globant.com:3128
20 error network This is a problem related to network connectivity.
20 error network In most cases you are behind a proxy or have bad network settings.
20 error network
20 error network If you are behind a proxy, please make sure that the
20 error network 'proxy' config is set properly.  See: 'npm help config'
```

Do clear/comment the below code from C:\Users<user-name>.npmrc file

```cmd
proxy=http://proxy.corp.globant.com:3128/
https-proxy=http://proxy.corp.globant.com:3128
```
<br />




## Unable to find utility 'instruments'

```cmd
Found Xcode project TestProject.xcodeproj
xcrun: error: unable to find utility "instruments", not a developer   
tool or in PATH

Command failed: xcrun instruments -s
xcrun: error: unable to find utility "instruments", not a developer 
tool or in PATH
```

In Xcode, select Xcode menu, then Preferences, then Locations tab. Select your Xcode version from the dropdown and exit Xcode.

Refer [link](https://stackoverflow.com/questions/39778607/error-running-react-native-app-from-terminal-ios) for more details

<br />




## “adb not found” error
You might get the error “adb not found” when trying to run the app on an Android simulator or
device.

adb stands for [“Android Debug Bridge”](https://developer.android.com/studio/command-line/
adb.html) and you may need to manually add it to your system PATH variable to ensure that you
can run the command from anywhere on your system.

#### Mac/ Linux
Please check the following thread to find detailed instructions on how to add adb as a globally
available command: [https://stackoverflow.com/questions/10303639/adb-command-not-found](https://stackoverflow.com/questions/10303639/adb-command-not-found)