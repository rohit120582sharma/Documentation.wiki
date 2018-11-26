<br />

[![Watch the video](https://raw.githubusercontent.com/rohit120582sharma/Documentation/master/images/ss_android_signed_apk_and_deployment_1.png)](https://github.com/rohit120582sharma/Documentation/blob/master/videos/android_signed_apk_and_deployment.mp4?raw=true)

***
<br />







# Manage Signing
### Notes
* Remember to keep your keystore file private and never commit it to version control. So add `my-release-key.keystore` file to `.gitignore` file.

* Make sure `gradle.properties` does not include `org.gradle.configureondemand=true` as that will make the release build skip bundling JS and assets into the APK.

* Refer [https://facebook.github.io/react-native/docs/signed-apk-android.html](https://facebook.github.io/react-native/docs/signed-apk-android.html) for more details

<br />



### Generating a signing key
Android requires that all apps be digitally signed with a certificate before they can be installed, so to distribute your Android application via Google Play store, you'll need to generate a signed release APK.

You can generate a private signing key using `keytool`. On Mac `keytool` must be run from project root directory.

```
$ keytool -genkey -v -keystore my-release-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
```

This command prompts you for passwords for the keystore and key and for the Distinguished Name fields for your key. It then generates the keystore as a file called `my-release-key.keystore`.

<br />



### Setting up gradle variables
Place the `my-release-key.keystore` file under the `android/secure` directory in your project folder.

Edit the file `android/gradle.properties`, and add the following (replace ***** with the correct keystore password, alias and key password)

```Java
MYAPP_RELEASE_STORE_FILE=../secure/my-release-key.keystore
MYAPP_RELEASE_KEY_ALIAS=my-key-alias
MYAPP_RELEASE_STORE_PASSWORD=*****
MYAPP_RELEASE_KEY_PASSWORD=*****
```

<br />



### Adding signing config to your app's gradle config
Edit the file android/app/build.gradle in your project folder, and add the signing config,

```Java
...
android {
	...
	defaultConfig { ... }
	signingConfigs {
		release {
			if (project.hasProperty('MYAPP_RELEASE_STORE_FILE')) {
				storeFile file(MYAPP_RELEASE_STORE_FILE)
				storePassword MYAPP_RELEASE_STORE_PASSWORD
				keyAlias MYAPP_RELEASE_KEY_ALIAS
				keyPassword MYAPP_RELEASE_KEY_PASSWORD
			}
		}
	}
	buildTypes {
		release {
			...
			signingConfig signingConfigs.release
		}
	}
}
...
```

<br />



### Generating the release APK
Simply run the following in a terminal:

```
$ cd android
$ ./gradlew clean
$ ./gradlew assembleRelease
```

Gradle's assembleRelease will bundle all the JavaScript needed to run your app into the APK. If you need to change the way the JavaScript bundle and/or drawable resources are bundled, have a look at `android/app/build.gradle` to see how you can update it to reflect these changes.

The generated APK can be found under `android/app/build/outputs/apk/app-release.apk`, and is ready to be distributed.

<br />



### Testing the release build of your app
Before uploading the release build to the Play Store, make sure you test it thoroughly. First uninstall any previous version of the app you already have installed. Install it on the device using:

```
$ react-native run-android --variant=release
```

Note that `--variant=release` is only available if you've set up signing as described above.

***
<br />







# Troubleshooting
**You may run into issues with `Couldn’t follow symbolic link`**

Remove `node_modules` and reinstall will eliminate some node packages that causes the problem.

<br />

**You may also run into `uncompiled PNG file passed as argument. Must be compiled first into a .flat file.. error: failed parsing overlays`.**

Add `android.enableAapt2=false` to `android/gradle.properties`

<br />

**Release APK fails immediately on launch**

Refer below for sort description and this [link](https://github.com/facebook/react-native/issues/18357) for complete details.

* Within your projects `build.gradle` change the buildScripts dependencies classpath to `com.android.tools.build:gradle:3.1.4`
    > I wasn't able to get v3.2.0 to work, so I had to downgrade to 3.1.4. This might work with lower versions too, but I haven't tested it.

* Placing `android.enableAapt2=false` within the `gradle.properties`



